# Reporte Consolidado CBOM & PQC Readiness
**Fecha de escaneo:** 2026-12-28T16:32:43Z | **Total de nodos:** 2

| Host | OS | Política RHEL | OpenSSL | SSH PQC Híbrido | Alertas Débiles (Legacy) | Alertas Cuánticas (PQC) |
|---|---|---|---|---|---|---|

| node1 (192.168.0.14) | RedHat 9.4 | LEGACY | OpenSSL 3.0.7 1 Nov 2022 | NO | 4 | 4 |

| aap27 (192.168.0.11) | RedHat 10.2 | DEFAULT | OpenSSL 3.5.5 27 Jan 2026 | SI | 1 | 2 |

## Detalle de Hallazgos por Nodo
### node1
* **FIPS:** FIPS mode is disabled (kernel fips=0)
* **Puertos criptográficos activos:** 0.0.0.0:22 -> users:(("sshd",pid=57547,fd=3)), [::]:22 -> users:(("sshd",pid=57547,fd=4))
* **Certificados X.509:**
  * /etc/pki/tls/certs/localhost.crt|C = US, O = Unspecified, CN = node1.jmanuelcalvo.com, emailAddress = root@node1.jmanuelcalvo.com|rsaEncryption|2048|sha256WithRSAEncryption|Aug 26 19:37:59 2027 GMT
  * /etc/pki/tls/certs/test-weak-legacy.crt|CN = legacy-app.node1.local|rsaEncryption|1024|sha1WithRSAEncryption|Jan 27 16:21:57 2027 GMT
* **Algoritmos débiles encontrados:**
  * macs hmac-sha2-256-etm@openssh.com,hmac-sha1-etm@openssh.com,umac-128-etm@openssh.com,hmac-sha2-512-etm@openssh.com,hmac-sha2-256,hmac-sha1,umac-128@openssh.com,hmac-sha2-512
  * kexalgorithms curve25519-sha256,curve25519-sha256@libssh.org,ecdh-sha2-nistp256,ecdh-sha2-nistp384,ecdh-sha2-nistp521,diffie-hellman-group-exchange-sha256,diffie-hellman-group14-sha256,diffie-hellman-group16-sha512,diffie-hellman-group18-sha512,diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1
  * hostkeyalgorithms ecdsa-sha2-nistp256,ecdsa-sha2-nistp256-cert-v01@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com,sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,ecdsa-sha2-nistp384,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521,ecdsa-sha2-nistp521-cert-v01@openssh.com,ssh-ed25519,ssh-ed25519-cert-v01@openssh.com,sk-ssh-ed25519@openssh.com,sk-ssh-ed25519-cert-v01@openssh.com,rsa-sha2-256,rsa-sha2-256-cert-v01@openssh.com,rsa-sha2-512,rsa-sha2-512-cert-v01@openssh.com,ssh-rsa,ssh-rsa-cert-v01@openssh.com
  * /etc/pki/tls/certs/test-weak-legacy.crt|CN = legacy-app.node1.local|rsaEncryption|1024|sha1WithRSAEncryption|Jan 27 16:21:57 2027 GMT
### aap27
* **FIPS:** FIPS mode is disabled (kernel fips=0)
* **Puertos criptográficos activos:** 0.0.0.0:8443 -> users:(("nginx",pid=5531,fd=5),("nginx",pid=5530,fd=5),("nginx",pid=5529,fd=5),("nginx",pid=5528,fd=5),("nginx",pid=5514,fd=5)), 0.0.0.0:22 -> users:(("sshd",pid=992,fd=7)), [::]:8443 -> users:(("nginx",pid=5531,fd=6),("nginx",pid=5530,fd=6),("nginx",pid=5529,fd=6),("nginx",pid=5528,fd=6),("nginx",pid=5514,fd=6)), [::]:22 -> users:(("sshd",pid=992,fd=8)), *:443 -> users:(("envoy",pid=2809,fd=41)), *:443 -> users:(("envoy",pid=2809,fd=46)), *:443 -> users:(("envoy",pid=2809,fd=47)), *:443 -> users:(("envoy",pid=2809,fd=48))
* **Certificados X.509:**
  * Ninguno detectado
* **Algoritmos débiles encontrados:**
  * macs hmac-sha2-256-etm@openssh.com,hmac-sha1-etm@openssh.com,umac-128-etm@openssh.com,hmac-sha2-512-etm@openssh.com,hmac-sha2-256,hmac-sha1,umac-128@openssh.com,hmac-sha2-512

