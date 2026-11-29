# Diseño de Red Empresarial — Institución Educativa

Diseño de arquitectura de red LAN/WLAN escalable para un colegio con orientación en informática distribuido en dos plantas, separando física y lógicamente la gestión administrativa, el entorno académico, la conectividad inalámbrica y un laboratorio de investigación proyectado.

## 1. Requerimientos y Dimensionamiento

* **Planta Baja (Piso 1):** 3 oficinas administrativas (3 puestos de trabajo + 1 impresora de red cada una), sala de servidores y área común de estudiantes (4 PCs con acceso libre a Internet).
* **Planta Alta (Piso 2):** 4 aulas de informática (25 PCs por aula, 100 puestos en total) con navegación restringida y 1 puesto de gestión de aulas.
* **Cobertura Inalámbrica:** Acceso Wi-Fi de alta densidad en ambos pisos para docentes y estudiantes.
* **Escalabilidad:** Reserva de puertos, procesamiento y direccionamiento para incorporar un laboratorio de investigación (3 puestos iniciales) y crecimiento futuro.

## 2. Topología y Arquitectura Lógica

Se adoptó una **topología en estrella extendida** con enlaces troncales Gigabit (`802.1Q`) entre pisos y segmentación en **5 VLANs** para aislar dominios de broadcast y aplicar políticas de filtrado en el router de borde:

![Topología de Red](./captures/topologia-colegio.png)

| VLAN ID | Nombre / Área | Ubicación Física | Política de Acceso |
| :--- | :--- | :--- | :--- |
| **VLAN 10** | Administración | Piso 1 (Oficinas y Servidores) + Piso 2 (Gestión) | Acceso interno privilegiado y salida controlada |
| **VLAN 20** | Área Común | Piso 1 (4 PCs estudiantes) | Acceso libre a Internet |
| **VLAN 30** | WLAN | Piso 1 y Piso 2 (Multi-SSID) | Acceso inalámbrico segmentado |
| **VLAN 40** | Aulas | Piso 2 (4 aulas, 100 PCs) | Navegación restringida por filtrado de Capa 7 |
| **VLAN 50** | Laboratorio | Piso 2 (Expansión proyectada) | Segmento aislado para investigación |

## 3. Selección de Equipamiento

| Rol | Modelo Seleccionado | Justificación Técnica |
| :--- | :--- | :--- |
| **Router de Borde** | **MikroTik RB5009UG+S+IN** | Ruteo Inter-VLAN acelerado por hardware, soporte `802.1Q`, NAT/PAT hacia el ISP y capacidad de filtrado de Capa 7 sin degradar latencia con ~200 hosts concurrentes. |
| **Switch Core (Piso 1)** | **TP-Link JetStream TL-SG3428MP** | 24 puertos Gigabit administrables (`802.1Q`), alta capacidad de conmutación para tráfico convergente de ambos pisos y soporte PoE+ para alimentar los Access Points. |
| **Switches Acceso (Piso 2)** | **3x TP-Link JetStream TL-SG3452P** | 48 puertos Gigabit PoE+ por unidad configurados en **stack lógico** (144 puertos totales), cubriendo las 100 PCs de las aulas y dejando margen para el laboratorio. |
| **Access Points** | **2x TP-Link Omada EAP610** | Estándar Wi-Fi 6 de alta densidad, alimentación vía PoE y soporte **Multi-SSID** mapeado a VLANs. |

## 4. Plan de Direccionamiento IPv4

Se asignó una subred privada `/24` completa por cada VLAN dentro del bloque `192.168.0.0/16` (RFC 1918), haciendo coincidir el tercer octeto con el identificador de VLAN para facilitar el diagnóstico y la administración.

| VLAN | Subred | Máscara | Gateway | Rango DHCP | Reservas Estáticas |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | `192.168.10.0/24` | `255.255.255.0` | `192.168.10.1` | `.50 – .200` | `.2 – .10` (Servidores), `.11 – .20` (Impresoras) |
| **20** | `192.168.20.0/24` | `255.255.255.0` | `192.168.20.1` | `.10 – .200` | — |
| **30** | `192.168.30.0/24` | `255.255.255.0` | `192.168.30.1` | `.10 – .250` | — |
| **40** | `192.168.40.0/24` | `255.255.255.0` | `192.168.40.1` | `.10 – .200` | `.201 – .240` (PCs fijas opcionales) |
| **50** | `192.168.50.0/24` | `255.255.255.0` | `192.168.50.1` | `.10 – .50` | `.2 – .9` (Puestos fijos laboratorio) |
| **WAN** | IP Pública (ISP) | Provista por ISP | Gateway ISP | — | Interfaz externa con **NAT/PAT** |

### Criterios de Diseño Aplicados
* **Simplicidad frente a VLSM:** Al contar con 256 bloques `/24` disponibles en `192.168.0.0/16` (251 libres para expansión), se priorizó un esquema autodescriptivo (`VLAN X` $\rightarrow$ `192.168.X.0/24`) por sobre el subneteo de longitud variable.
* **Asignación estática en infraestructura:** Servidores e impresoras de red operan con IP fija en el rango bajo para garantizar disponibilidad y evitar fallos en colas de impresión.
```[cite: 25, 26, 27, 28, 29, 30, 31]

---

### Checklist final para subir el repo a GitHub (`Aaugusto1028/redes-e-infraestructura`)

1. **`.gitignore` en la raíz:**
   ```gitignore
   *.bak
   .DS_Store
   Thumbs.db