<p align="center"><img src="./assets/banner.svg" alt="Cybersecurity Labs — Blue Team" width="100%"></p>

Laboratorios de **Blue Team** que estoy construyendo como parte del Tecnólogo en Ciberseguridad (ITLA) y por mi cuenta: monitorear, detectar, investigar y responder a incidentes, y automatizar la respuesta.

Cada laboratorio documenta el objetivo, la arquitectura, la configuración, las evidencias y, cuando aplica, un **informe de incidente** como el que se entregaría en un SOC.

> 🚧 **Repositorio en construcción.** Los laboratorios se publican a medida que los termino y documento.

> ⚠️ Todo se hace en entornos propios, aislados y con fines educativos. Los ataques se ejecutan solo contra máquinas de mi laboratorio.

## 🗺️ Hoja de ruta

| # | Laboratorio | Qué demuestra | Herramientas | Estado |
|---|---|---|---|---|
| 01 | **SIEM propio con Wazuh** | Recolección y monitoreo de eventos de servidores Linux y Windows | Wazuh, Ubuntu Server, Windows | ⚪ Próximo |
| 02 | **Detección de fuerza bruta y escaneo** | Ataque controlado → alerta en el SIEM → investigación de logs | Wazuh, Kali (Hydra, Nmap) | ⚪ Planificado |
| 03 | **Informe de incidente** | Línea de tiempo, indicadores de compromiso, impacto y recomendaciones | Plantilla de IR | ⚪ Planificado |
| 04 | **Firewall perimetral FortiGate** | Políticas, segmentación y registro de tráfico | FortiGate-VM, VMware | 🟡 En curso |
| 05 | **App vulnerable detrás del NGFW** | Ataque → detección (IPS/WAF) → bloqueo → mitigación | FortiGate, PHP, Kali | ⚪ Planificado |
| 06 | **Mini SOAR con n8n** | Alerta de Wazuh → enriquecimiento de IP (AbuseIPDB, VirusTotal) → notificación | n8n, Wazuh, Telegram | ⚪ Planificado |
| 07 | **Endurecimiento de Active Directory** | GPO de seguridad, auditoría de inicios de sesión y detección de eventos | Windows Server, AD DS | ⚪ Planificado |

## 🧭 Estructura de cada laboratorio

```
NN-nombre-del-lab/
├── README.md        # Objetivo, arquitectura, pasos, verificación y conclusiones
├── arquitectura.png # Diagrama del entorno
├── configs/         # Reglas, decodificadores y configuraciones (sin credenciales)
├── evidencias/      # Capturas de alertas, dashboards y logs
└── informe.md       # Informe de incidente (cuando aplica)
```

## 🔗 Otros laboratorios

- 🌐 **[Enterprise Networking Labs](https://github.com/V-Perezz/enterprise-networking-labs)**: OSPF, ACL, NAT, VPN IPsec, QoS y redes jerárquicas (CCNA 3).
- 🐧 **[Linux SysAdmin Labs](https://github.com/V-Perezz/linux-sysadmin-labs)**: servidores web con TLS, SFTP, correo, DNS/DHCP, Docker y virtualización.

## 👤 Autor

**Victor Manuel Pérez Féliz**, estudiante de Ciberseguridad (ITLA) con enfoque en Blue Team
[LinkedIn](https://linkedin.com/in/victormperezfeliz) · [GitHub](https://github.com/V-Perezz)
