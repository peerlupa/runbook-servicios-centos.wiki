# Runbook Técnico de Implementación y Endurecimiento - CentOS

Documentación operativa para el despliegue, aseguramiento (Firewalld / SELinux) y validación de los servicios **SSH, NTP, FTP y HTTP** en entorno virtualizado en modo **Red Bridge**.

---

## 1. Diagrama de Arquitectura y Topología

```mermaid
graph LR
    subgraph Host["Host Anfitrión (Windows)"]
        Moba["Cliente MobaXterm<br/>(SSH / FTP)"]
        WinTime["Servicio Horario Windows<br/>(w32time)"]
        Browser["Navegador Web<br/>(Cliente HTTP)"]
    end

    subgraph Red["Red Local (Modo Bridge)"]
        Switch((Switch Virtual / LAN))
    end

    subgraph Guest["Servidor Virtual (CentOS)"]
        SSHD["Demonio SSH<br/>(Puerto 22/TCP)"]
        CHRONY["Servidor NTP chronyd<br/>(Puerto 123/UDP)"]
        VSFTPD["Servidor FTP vsftpd<br/>(Puertos 20-21 + Pasivos)"]
        HTTPD["Servidor Web Apache<br/>(Puertos 80-443/TCP)"]
        SEC["Firewalld + SELinux<br/>(Capa de Endurecimiento)"]
    end

    Moba <-->|22/TCP & 21/TCP| Switch
    WinTime <-->|123/UDP| Switch
    Browser <-->|80/TCP| Switch
    Switch <--> SEC
    SEC --> SSHD
    SEC --> CHRONY
    SEC --> VSFTPD
    SEC --> HTTPD