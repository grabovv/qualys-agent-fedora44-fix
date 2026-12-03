# 🛠️ Qualys Cloud Agent on Fedora 44 - Fix curl error 77

> [!CAUTION]
> This workaround restores communication between Qualys Cloud Agent and the Qualys platform when the CA bundle path is empty or incorrect. **Full agent functionality on Fedora 44 has not been verified.** Check the Qualys Cloud Agent Platform Availability Matrix for current support status.[^qualys-pam]

Use this guide if Qualys Cloud Agent stops reporting on Fedora 44 and the logs contain both `CURL_STATUS_CODE 77` and `Certificate file path is empty`.

## 🔍 1. Check the logs

In `qualys-cep.log`, look for `CURL_STATUS_CODE 77`:

```text
2026-11-21 23:24:47.425 +0100 [cep][4780]:[Error]:[139812669507264]:Unknown curl error with CURL_STATUS_CODE 77 while accessing <url>
```

In `qualys-cloud-agent.log`, look for `Certificate file path is empty` and `Unknown curl error with CURL_STATUS_CODE 77`:

```text
2026-11-25 08:23:04.401 +0100 [qualys-cloud-agent][888]:[Information]:[140689086105280]:Certificate file path is empty. Skipping certificate info for HTTP request for <url>
2026-11-25 08:23:19.025 +0100 [qualys-cloud-agent][888]:[Error]:[140689086105280]:Unknown curl error with CURL_STATUS_CODE 77 while accessing <url>
```

### Why this happens on Fedora 44

Fedora 44 removed legacy CA bundle symlinks, including `/etc/pki/tls/cert.pem` and `/etc/pki/tls/certs/ca-bundle.crt`. Applications that rely on those paths can lose TLS connectivity. For applications that require a PEM file, Fedora recommends `/etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem`.[^fedora-ca]

Curl error `77` means libcurl could not read the local CA certificate file.[^curl-77] In this case, the agent logged an empty certificate path, and the `cafile` setting was empty. Setting `cafile` to Fedora’s PEM bundle restored reporting without recreating the system symlinks.

## ✏️ 2. Set the CA bundle path

Check that the bundle is readable and contains a PEM certificate header:

```sh
grep -m1 '^-----BEGIN CERTIFICATE-----$' /etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem
```

If the command prints `-----BEGIN CERTIFICATE-----`, open the agent configuration:

```sh
sudoedit /etc/qualys/cloud-agent/qagent.config
```

Find the existing `Centos` entry. Qualys Cloud Agent appears to use this entry for Fedora 44.

If `cafile` is empty, set it to the path shown below.

```diff
- {"os":"Centos","cafile":""}
+ {"os":"Centos","cafile":"/etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem"}
```

If `cafile` already points to a file, check whether the agent can read that file before changing the setting.

## 🔄 3. Restart the agent

Save the configuration, then run:

```sh
sudo systemctl restart qualys-cloud-agent
```

## ✅ 4. Verify reporting

- **Host:** Check `qualys-cep.log` for successful uploads and no further `CURL_STATUS_CODE 77` errors.
- **Qualys console:** Verify that the asset’s **Last Check-in** is later than the restart time.

[^qualys-pam]: Qualys, [Cloud Agent Platform Availability Matrix](https://success.qualys.com/customersupport/s/cloud-agent-pam).
[^fedora-ca]: Fedora Project, [Dropping of cert.pem file — scope and compatibility impact](https://fedoraproject.org/wiki/Changes/droppingOfCertPemFile#Scope).
[^curl-77]: curl, [libcurl error codes — `CURLE_SSL_CACERT_BADFILE` (77)](https://curl.se/libcurl/c/libcurl-errors.html#CURLESSLCACERTBADFILE).
