# Firewall Perimetral y Control de Acceso (ACLs) con IPFire

Implementación y auditoría de un cortafuegos perimetral **IPFire 2.29** en un entorno virtualizado multi-máquina (Oracle VM VirtualBox), aplicando segmentación por zonas de confianza (`GREEN` / `RED`), política predeterminada de bloqueo (*default-deny*) y ordenamiento de 16 reglas ACL por especificidad.

## 1. Arquitectura y Segmentación por Zonas

IPFire divide las interfaces según su nivel de confianza para filtrar el tráfico entre la red interna y los servicios externos:

* **Zona GREEN (`green0` — Red Interna `192.168.50.0/24`):** Conectada a una red interna aislada (`redGREEN`), donde IPFire actúa como gateway (`192.168.50.1`) y servidor DHCP.
* **Zona RED (`red0` — Red Externa `192.168.18.0/24`):** Conectada en modo puente (*Bridged*) donde operan los servidores de aplicaciones y bases de datos.

![Topología de Zonas GREEN y RED](./captures/topologia-zonas-green-red.png)

### Inventario de Nodos Desplegados

| Nodo | Sistema / Appliance | Zona | Dirección IP | Servicios / Puertos Evaluados |
| :--- | :--- | :--- | :--- | :--- |
| **IPfire_FW** | IPFire 2.29 (`x86_64`) | GREEN / RED | `192.168.50.1` / `192.168.18.38` | Web Admin (`444/TCP`), DHCP, Firewall/ACL |
| **Debian24-cliente** | Ubuntu/Debian 24 | GREEN | `192.168.50.102` (DHCP) | Cliente de pruebas (`ping`, `ssh`, `psql`, `ftp`, `nc`) |
| **Servidor_LAMP** | TurnKey LAMP (Debian 12) | RED | `192.168.18.39` | HTTP (`80`), HTTPS (`443`), Webmin (`12321`), Adminer (`12322`), SSH (`22`) |
| **Servidor_Archivos** | TurnKey FileServer (Debian 12) | RED | `192.168.18.40` | FTP (`21`), SSH (`22`), SMB/CIFS (`139`, `445`), WebDAV (`443`) |
| **Servidor_Postgres** | TurnKey PostgreSQL (Debian 12) | RED | `192.168.18.41` | PostgreSQL (`5432`), Adminer (`12322`), SSH (`22`) |

## 2. Política de Filtrado y Ordenamiento de Reglas

1. **Política Base (`FORWARD: Bloqueado`):** Se desactivó el tráfico saliente irrestricto por defecto, pasando a un esquema de mínimo privilegio donde solo circula el tráfico explícitamente autorizado.
2. **Criterio de Precedencia (First-Match):** Como el cortafuegos evalúa las reglas de arriba hacia abajo y ejecuta la primera coincidencia, las **reglas específicas por IP de host** (`Cliente_GREEN` = `192.168.50.102`) se ubicaron en las primeras posiciones (1 a 8) y las **reglas generales de subred** (`192.168.50.0/24`) debajo (9 a 16).
3. **Desglose de Servicios:** El protocolo SMB/CIFS se dividió en dos reglas independientes para bloquear ambos puertos TCP estándar (`139` y `445`).

![Tabla de Reglas Ordenadas en IPFire](./captures/reglas-firewall-ordenadas.png)

### Matriz de Reglas Implementadas

| Orden | Origen | Destino | Protocolo / Puerto | Acción |
| :-: | :--- | :--- | :--- | :--- |
| **1** | `Cliente_GREEN` (`192.168.50.102`) | `Servidor_LAMP` (`192.168.18.39`) | ICMP | **ACEPTAR** |
| **2** | `Cliente_GREEN` (`192.168.50.102`) | `Servidor_Archivos` (`192.168.18.40`) | TCP `139` (SMB) | **RECHAZAR** |
| **3** | `Cliente_GREEN` (`192.168.50.102`) | `Servidor_Archivos` (`192.168.18.40`) | TCP `445` (SMB/CIFS) | **RECHAZAR** |
| **4** | `Cliente_GREEN` (`192.168.50.102`) | `Servidor_Archivos` (`192.168.18.40`) | TCP `21` (FTP) | **ACEPTAR** |
| **5** | `Cliente_GREEN` (`192.168.50.102`) | `Servidor_Archivos` (`192.168.18.40`) | TCP `22` (SSH) | **RECHAZAR** |
| **6** | `Cliente_GREEN` (`192.168.50.102`) | `Servidor_Postgres` (`192.168.18.41`) | TCP `12322` (Adminer) | **ACEPTAR** |
| **7** | `Cliente_GREEN` (`192.168.50.102`) | `Servidor_Postgres` (`192.168.18.41`) | ICMP | **ACEPTAR** |
| **8** | `Cliente_GREEN` (`192.168.50.102`) | Zona `RED` (NTP) | UDP `123` (NTP) | **ACEPTAR** |
| **9** | Red `GREEN` (`192.168.50.0/24`) | `Servidor_LAMP` (`192.168.18.39`) | TCP `12322` (Adminer) | **RECHAZAR** |
| **10** | Red `GREEN` (`192.168.50.0/24`) | `Servidor_LAMP` (`192.168.18.39`) | TCP `22` (SSH) | **RECHAZAR** |
| **11** | Red `GREEN` (`192.168.50.0/24`) | `Servidor_Archivos` (`192.168.18.40`) | ICMP | **RECHAZAR** |
| **12** | Red `GREEN` (`192.168.50.0/24`) | `Servidor_Postgres` (`192.168.18.41`) | TCP `5432` (PostgreSQL) | **ACEPTAR** |
| **13** | Red `GREEN` (`192.168.50.0/24`) | `Servidor_Postgres` (`192.168.18.41`) | TCP `22` (SSH) | **RECHAZAR** |
| **14** | Red `GREEN` (`192.168.50.0/24`) | `Servidor_LAMP` (`192.168.18.39`) | TCP `443` (HTTPS) | **RECHAZAR** |
| **15** | Red `GREEN` (`192.168.50.0/24`) | Zona `RED` (NTP) | UDP `123` (NTP) | **ACEPTAR** |
| **16** | Red `GREEN` (`192.168.50.0/24`) | Zona `RED` (DNS) | UDP `53` (DNS) | **ACEPTAR** |

## 3. Verificación y Auditoría de Tráfico

Desde `Debian24-cliente` (`192.168.50.102`) se contrastó el comportamiento antes y después de aplicar las reglas:

* **ICMP (`ping`):** Respuesta exitosa hacia LAMP (`.39`) y PostgreSQL (`.41`); rechazo activo (`Destination Port Unreachable` desde `192.168.50.1`) hacia Archivos (`.40`).
* **SSH (`ssh root@...`):** Bloqueado (`Connection refused`) hacia los tres servidores de la zona RED.
* **Transferencia de Archivos:** Acceso autenticado permitido vía `ftp 192.168.18.40` (puerto `21/TCP`), mientras que `nc -zv 192.168.18.40 139 445` confirmó el rechazo sobre SMB/CIFS.
* **Base de Datos y Web:** Conexión directa exitosa mediante `psql -h 192.168.18.41 -U postgres` (`5432/TCP`) y acceso web a Adminer en `.41:12322`, mientras que HTTPS/Adminer en `.39` quedaron bloqueados.

![Logs de Auditoría en IPFire](./captures/logs-auditoria.png)
