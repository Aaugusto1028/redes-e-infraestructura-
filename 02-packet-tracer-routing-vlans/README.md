# Topología Multi-Router con Enlaces Seriales, RIP y VLANs (802.1Q)

Simulación en **Cisco Packet Tracer** de una red interconectada por tres routers Cisco 1841 en topología estrella mediante enlaces WAN seriales, enrutamiento dinámico **RIP** y segmentación LAN con **VLANs 10 y 20** resuelta mediante *Router-on-a-Stick*.

## 1. Topología y Esquema de Direccionamiento

![Topología en Packet Tracer](./captures/topologia-packet-tracer.png)

### Redes y Subredes

| Segmento / Red | Dirección de Red | Dispositivos Asociados | Función |
| :--- | :--- | :--- | :--- |
| **Enlace WAN 1** | `192.168.0.0/24` | `Router0` (`S0/1/0`) — `Router1` (`S0/1/1`) | Enlace serial punto a punto (DCE en `Router0`, `clock rate 64000`) |
| **Enlace WAN 2** | `192.168.1.0/24` | `Router1` (`S0/1/0`) — `Router2` (`S0/1/1`) | Enlace serial punto a punto (DCE en `Router1`, `clock rate 64000`) |
| **VLAN 10** | `192.168.10.0/24` | `Switch2` (`Fa0/2`) $\rightarrow$ `Pc0` (`.10`) | Subred segmentada, gateway en `Router2` (`Fa0/0.1`) |
| **VLAN 20** | `192.168.20.0/24` | `Switch2` (`Fa0/3`) $\rightarrow$ `Pc1` (`.10`) | Subred segmentada, gateway en `Router2` (`Fa0/0.2`) |
| **LAN Router1** | `192.168.30.0/24` | `Switch1` $\rightarrow$ `Pc2` (`.10`), `Pc3` (`.11`) | Red local central, gateway en `Router1` (`Fa0/0`) |
| **LAN Router0** | `192.168.40.0/24` | `Switch0` $\rightarrow$ `Pc4` (`.10`), `Pc5` (`.11`) | Red local remota, gateway en `Router0` (`Fa0/0`) |

## 2. Configuraciones Implementadas

* **Switching y Trunking (`Switch2`):** Creación de VLANs `10` y `20`, asignación de puertos de acceso (`Fa0/2` y `Fa0/3`) y enlace troncal `802.1Q` hacia `Router2` en `Fa0/1`.
* **Inter-VLAN Routing (`Router2`):** Subinterfaces lógicas `Fa0/0.1` (`encapsulation dot1Q 10`, IP `192.168.10.1`) y `Fa0/0.2` (`encapsulation dot1Q 20`, IP `192.168.20.1`).
* **Enrutamiento Dinámico (`RIP`):** Publicación de redes directamente conectadas en `Router0`, `Router1` y `Router2` para aprendizaje automático de rutas remotas.

### Archivos de Configuración IOS
* [`configs/switch2.txt`](./configs/switch2.txt)
* [`configs/router0.txt`](./configs/router0.txt)
* [`configs/router1.txt`](./configs/router1.txt)
* [`configs/router2.txt`](./configs/router2.txt)
* [`configs/show-ip-route.txt`](./configs/show-ip-route.txt)

## 3. Verificación de Conectividad

1. **Tablas de enrutamiento (`show ip route`):** Se verificó la convergencia de RIP en los tres routers, aprendiendo las subredes remotas con distancia administrativa `[120/1]` a un salto y `[120/2]` entre extremos (`192.168.40.0/24` $\leftrightarrow$ `192.168.10.0/24` y `192.168.20.0/24`).
2. **Pruebas ICMP de extremo a extremo (`ping`):** Comunicación exitosa entre VLANs (`Pc0` `192.168.10.10` $\rightarrow$ `Pc1` `192.168.20.10`) y entre redes separadas por dos saltos seriales (`Pc0` $\rightarrow$ `Pc5` `192.168.40.11` con decremento de TTL acorde a los saltos de enrutamiento).
```[cite: 3, 5, 6, 7, 11, 12, 13, 15, 16, 17, 18, 71]

Con esto ya tenés los **4 `README.md` internos**, el **`README.md` raíz** y todos los **`configs/`** listos. Solo te queda crear el repo en GitHub (`redes-e-infraestructura`), acomodar las carpetas y hacer `git push`.