# Inventario Criptográfico (CBOM) y Preparación Post-Cuántica (PQC) con Ansible

Este proyecto automatiza la recolección del **CBOM (Cryptographic Bill of Materials)** en servidores Red Hat Enterprise Linux (RHEL 8, 9 y 10) utilizando Ansible. Su objetivo es dar visibilidad sobre los algoritmos criptográficos activos, detectar configuraciones obsoletas (riesgo inmediato) y evaluar la preparación frente a la computación cuántica (riesgo futuro).

---

## 1. Estructura de Archivos Generados

Cada ejecución genera un historial con marca de tiempo (`AAAAMMDD-HHMMSS`) dentro de la carpeta `./cbom_reports/` sin sobrescribir auditorías anteriores:

* **`CBOM-EXECUTIVE-SUMMARY-<fecha>.md`**: Resumen ejecutivo en formato tabla y detalle por servidor para lectura rápida o auditoría.
* **`CBOM-CONSOLIDATED-<fecha>.json`**: Consolidado técnico con los datos completos de todos los nodos escaneados en un solo archivo JSON.
* **`CBOM-<host>-<fecha>.json`**: Inventario individual por servidor alineado con el estándar **CycloneDX 1.6**, listo para integrarse con herramientas de gestión de vulnerabilidades o GRC.

---

## 2. Cómo Interpretar el Reporte Ejecutivo

### Tabla Principal

| Columna | Qué mide | Cómo interpretarla |
| :--- | :--- | :--- |
| **Host** | Nombre e IP del servidor escaneado. | Identifica el activo dentro del inventario. |
| **OS** | Sistema operativo y versión (ej. `RedHat 9.4`, `RedHat 10.0`). | Determina el soporte nativo de librerías modernas. |
| **Política RHEL** | Perfil activo de `update-crypto-policies`. | **`DEFAULT`**: Estándar seguro actual.<br>**`FUTURE`**: Endurecimiento estricto.<br>**`LEGACY`**: **Riesgo alto** (permite protocolos rotos). |
| **OpenSSL** | Versión del motor criptográfico del sistema. | Versiones `3.x` (especialmente `3.5+`) cuentan con soporte para criptografía post-cuántica. |
| **SSH PQC Híbrido** | Indica si `sshd` negocia intercambio de llaves híbrido (clásico + post-cuántico). | **`SI`**: Protegido con `ML-KEM` o `sntrup761` + `X25519`.<br>**`NO`**: Solo usa criptografía clásica. |
| **Alertas Débiles (Legacy)** | Cantidad de algoritmos obsoletos o inseguros detectados hoy (`SHA-1`, `MD5`, `RC4`, `3DES`, `ssh-rsa`, `TLS 1.0/1.1`). | **Objetivo: `0`**. Cualquier valor mayor a `0` requiere remediación prioritaria. |
| **Alertas Cuánticas (PQC)** | Cantidad de componentes que usan algoritmos clásicos vulnerables a computación cuántica (`RSA`, `ECDSA`, `ECDH`, `curve25519`). | Es normal ver valores `> 0` durante la transición hacia PQC. Sirve como métrica de inventario para planificar la migración. |

---

### Detalle de Hallazgos por Nodo

1. **FIPS (`fips_enabled`):**
   * `FIPS mode is enabled (kernel fips=1)`: El kernel restringe el sistema únicamente a módulos criptográficos validados bajo estándar FIPS.
   * `FIPS mode is disabled (kernel fips=0)`: Modo estándar de operación en Linux.
2. **Puertos criptográficos activos:**
   * Lista los servicios de red escuchando en puertos cifrados (`22` SSH, `443`/`8443` HTTPS, `636` LDAPS, etc.) para identificar la superficie de exposición del servidor.
3. **Certificados X.509:**
   * Se muestra en formato delimitado por barras (`|`):
     `Ruta | Sujeto (CN) | Algoritmo de Llave | Tamaño (Bits) | Algoritmo de Firma | Fecha de Expiración`
   * *Qué vigilar:* Llaves RSA menores a `2048` bits, firmas `sha1WithRSAEncryption` o fechas próximas a vencer.
4. **Algoritmos débiles encontrados:**
   * Muestra exactamente qué línea de configuración SSH o qué certificado disparó la alerta en la columna **Alertas Débiles (Legacy)**.

---

## 3. Guía Rápida de Ejecución

### Auditoría de solo lectura (Recomendada para monitoreo)
Escanea los servidores y genera los reportes sin modificar ninguna configuración:
```bash
ansible-playbook cbom_enterprise.yml -i inventory
```

### Ver el último reporte ejecutivo generado
```bash
cat \$(ls -t cbom_reports/CBOM-EXECUTIVE-SUMMARY-*.md | head -n 1)
```

### Remediación y activación de SSH PQC Híbrido (Opcional)
Aplica un archivo drop-in seguro en `/etc/ssh/sshd_config.d/99-pqc-hardening.conf` (validado previamente con `sshd -t`) para habilitar intercambio de llaves híbrido post-cuántico (si la versión de OpenSSH lo soporta) y eliminar `hmac-sha1`:
```bash
ansible-playbook cbom_enterprise.yml -i inventory --limit <nombre_host> -e "enable_pqc_hardening=true"
```

---

## 4. Glosario Rápido

* **CBOM (Cryptographic Bill of Materials):** Inventario estructurado de todos los activos criptográficos (librerías, protocolos, llaves y certificados) de un sistema.
* **PQC (Post-Quantum Cryptography):** Algoritmos matemáticos diseñados para resistir ataques realizados por futuras computadoras cuánticas.
* **Esquema Híbrido:** Combinación simultánea de un algoritmo clásico probado (`X25519`) y un algoritmo post-cuántico (`ML-KEM-768`). Para vulnerar la sesión, un atacante tendría que romper ambos al mismo tiempo.
* **HNDL (Harvest Now, Decrypt Later):** Estrategia de ataque donde se captura tráfico cifrado hoy para almacenarlo y descifrarlo en el futuro cuando exista capacidad cuántica suficiente.

