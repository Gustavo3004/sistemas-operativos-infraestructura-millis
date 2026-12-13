# Infraestructura de Red y Sistemas Operativos — Salón de Belleza Milli's

Proyecto grupal del curso **Sistemas Operativos** (UPN, 2026-2) orientado a centralizar la administración de usuarios, equipos y servicios internos, y proteger el perímetro de red del **Salón de Belleza Milli's** (Bellavista, Callao).

## Arquitectura y servicios implementados en laboratorio
- **Red interna (`MILLIS-LAN`):** Subred `192.168.10.0/24`, puerta de enlace `192.168.10.254` y servidor DNS `192.168.10.1`, con topología lógica, distribución física (144 m²) y 8 clientes Windows 11 segmentados por áreas (**Recepción**, **Estilistas** y **Administración**).
- **Windows Server 2022 (`SRV-MILLIS`):** Controlador de dominio para `salonmillis.local` con Active Directory (AD DS), DNS directo e inverso (registros A, PTR y MX), sitios web en IIS, repositorios FTP por área, Políticas de Grupo (GPO) y Escritorio Remoto (RDP).
- **Seguridad perimetral y VPN (`FIREWALL_MILLIS` / OPNsense):** Firewall virtualizado con interfaces WAN/LAN (`em0` y `em1`), filtrado y NAT, y acceso remoto cifrado mediante **WireGuard** (`wg0`, `10.10.10.0/24`, puerto `51820`).

## Contenido del repositorio
- Informe técnico del proyecto (`Proyecto_SO.docx`) con diagnóstico, diseño lógico y físico, evidencias de configuración, valoración económica y conclusiones.
