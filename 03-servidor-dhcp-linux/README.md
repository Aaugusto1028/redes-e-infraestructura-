# Implementación de Servidor DHCP en Linux (`isc-dhcp-server`)

Despliegue y verificación de un servicio DHCP sobre **Ubuntu Server 24.04 LTS** (headless) en un entorno virtualizado cliente-servidor completamente aislado, analizando el intercambio de paquetes del proceso **DORA** mediante `tcpdump`.

## 1. Arquitectura del Laboratorio

Ambas máquinas virtuales se conectaron en **Oracle VM VirtualBox** utilizando un adaptador en modo **Red Interna (`red-dhcp`)** para aislar el dominio de broadcast y evitar colisiones con el servidor DHCP de la red anfitriona.

| Rol | Sistema Operativo | Interfaz | Configuración IP | Software |
| :--- | :--- | :--- | :--- | :--- |
| **Servidor DHCP** | Ubuntu Server 24.04 LTS | `enp0s3` (Internal: `red-dhcp`) | `192.168.1.10/24` (Estática) | `isc-dhcp-server`, Netplan, `tcpdump` |
| **Cliente DHCP** | Linux Mint 22 XFCE | `enp0s3` (Internal: `red-dhcp`) | Dinámica (`192.168.1.100/24`) | `dhclient` / NetworkManager, `resolvectl` |

## 2. Parámetros del Servicio

* **Transporte y Puertos:** UDP `67` (escucha del servidor) y UDP `68` (escucha del cliente).
* **Subred Administrada:** `192.168.1.0/24` (`255.255.255.0`).
* **Pool Dinámico:** `192.168.1.100` – `192.168.1.150`.
* **Gateway (`option routers`):** `192.168.1.1`.
* **Servidores DNS (`option domain-name-servers`):** `8.8.8.8`, `1.1.1.1`.
* **Tiempos de Concesión (*Lease*):** `600s` por defecto (10 min) / `7200s` máximo (2 hs).

### Archivos de Configuración
* [`configs/50-cloud-init.yaml`](./configs/50-cloud-init.yaml): Definición de IP estática en el servidor mediante Netplan.
* [`configs/isc-dhcp-server`](./configs/isc-dhcp-server): Vinculación del demonio `dhcpd` exclusivamente a la interfaz `enp0s3`.
* [`configs/dhcpd.conf`](./configs/dhcpd.conf): Declaración de subred, rango dinámico, opciones de red y tiempos de concesión.

## 3. Verificación y Análisis del Proceso DORA

Para validar el funcionamiento del protocolo se capturó el tráfico en el servidor con `tcpdump` mientras el cliente solicitaba una dirección IP:

1. **DHCPDISCOVER (Broadcast):** El cliente (`0.0.0.0:68`) envía una difusión (`255.255.255.255:67`) anunciando su MAC (`08:00:27:69:08:10`).
2. **DHCPOFFER (Unicast):** El servidor (`192.168.1.10:67`) responde ofreciendo la primera IP libre del pool (`192.168.1.100`) junto con máscara, gateway y DNS.
3. **DHCPREQUEST (Broadcast):** El cliente acepta formalmente la oferta recibida.
4. **DHCPACK (Unicast):** El servidor confirma la concesión y registra el *lease*.

![Captura tcpdump y logs de dhcpd](./captures/tcpdump-dora.png)

### Comprobación en el Cliente Linux Mint

Mediante `ip a` y `resolvectl status` se verificó la asignación efectiva de la IP `192.168.1.100/24`, el tiempo de validez del *lease* (`valid_lft`) y la resolución DNS configurada:

![Verificación IP y DNS en cliente](./captures/cliente-ip-dns.png)
```[cite: 33, 34, 35, 36, 72]

¿Con cuál seguimos ahora: con el **TP5** (`02-packet-tracer-routing-vlans`) o con el **TP7** de IPFire (`04-firewall-ipfire-acls`)?