# 02 - Sincronización Horaria Corporativa (NTP)

## 01 Arquitectura y Requisitos
* **Rol:** Servidor maestro de tiempo en CentOS (`chronyd`) encargado de sincronizar el reloj del equipo cliente Windows tras una desconfiguración manual deliberada.
* **Conectividad:** Red en modo **Bridge** con visibilidad directa entre el host Windows y la máquina virtual CentOS, verificada mediante la dirección IP del servidor:
```bash
ip a
```
<img width="855" height="351" alt="image" src="https://github.com/user-attachments/assets/769a8e4e-cc3f-4b33-b9f0-1aa8bfa9e0c3" />

## 02 Despliegue y Configuración
1. **Desconfiguración intencional en Windows:** Se desactivó el ajuste automático de hora y se adelantó/atrasó el reloj manualmente.
2. **Configuración en CentOS (`/etc/chrony.conf`):** Se editó el archivo de configuración (`sudo nano /etc/chrony.conf`) para permitir consultas de red y definir el estrato local:
```text
allow 192.168.0.0/16
local stratum 10
```
<img width="886" height="737" alt="image" src="https://github.com/user-attachments/assets/18cffc88-0dd5-49ed-a934-726b2205095b" />

3. **Reinicio del servicio:**
```bash
sudo systemctl restart chronyd
```

## 03 Aseguramiento Seguridad SELinux/Firewall
* **Firewalld:** Apertura estricta del puerto `123/UDP` para tráfico NTP mediante `sudo firewall-cmd --permanent --add-service=ntp` y `sudo firewall-cmd --reload`.
* **SELinux:** Demonio ejecutado bajo el contexto confinado `chronyd_t`.

## 04 Pruebas de Aceptación y Troubleshooting
* **Validación de sincronización en Cliente Windows:** Tras apuntar el servicio horario de Windows hacia la IP del servidor CentOS, se comprobó la corrección y actualización exitosa de la hora del sistema:
<img width="592" height="629" alt="image" src="https://github.com/user-attachments/assets/87020c10-dd56-4ef1-8f98-080366844834" />

* **Contingencia / Troubleshooting (Desfase de tiempo en NTP rompiendo certificados SSL/TLS):** En producción, si el reloj de un servidor se desfasa respecto a la hora oficial, la validación de vigencia (`NotBefore` / `NotAfter`) de los certificados **SSL/TLS** falla, bloqueando conexiones HTTPS y servicios de autenticación. **Solución:** Mantener `chronyd` activo en el arranque (`systemctl enable chronyd`) y forzar el ajuste inmediato con `sudo chronyc makestep`.