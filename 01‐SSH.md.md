# 01 - Servicio de Administración Remota (SSH)

## 01 Arquitectura y Requisitos
* **Rol:** Acceso administrativo cifrado al servidor CentOS desde el host anfitrión Windows mediante el cliente MobaXterm en modo de red **Bridge**.
* **Puerto:** `22/TCP` gestionado por el demonio `sshd`.
* **Política de control:** Separación de privilegios entre cuentas operativas (con acceso a consola `/bin/bash`) y cuentas exclusivas de servicio como `ftp_estudiante` (restringidas con `/sbin/nologin` para proteger la terminal frente a ataques de fuerza bruta).

## 02 Despliegue y Configuración
1. **Habilitación y verificación del servicio `sshd`:**
```bash
sudo systemctl enable --now sshd
sudo systemctl status sshd
```
<img width="886" height="616" alt="image" src="https://github.com/user-attachments/assets/3b38a808-d43a-4438-a77c-b362db1873b5" />

## 03 Aseguramiento Seguridad SELinux/Firewall
* **Firewalld:** Apertura estricta del servicio `ssh` (puerto `22/TCP`) mediante `sudo firewall-cmd --permanent --add-service=ssh` y `sudo firewall-cmd --reload`.
* **SELinux y Endurecimiento:** Ejecución del demonio bajo el dominio confinado `sshd_t` y asignación de shell nulo (`/sbin/nologin`) en cuentas de transferencia de archivos para impedir sesiones interactivas no autorizadas.

## 04 Pruebas de Aceptación y Troubleshooting
* **Caso de Prueba 1 (Conexión administrativa exitosa):** Sesión SSH establecida desde MobaXterm hacia la dirección IP del servidor CentOS en red Bridge:
  
<img width="886" height="616" alt="image" src="https://github.com/user-attachments/assets/b9f53a68-3d0d-46a0-8373-28c85d7e5331" />


* **Caso de Prueba 2 (Restricción de cuentas de servicio):** Validación de bloqueo de consola interactiva para el usuario `ftp_estudiante` debido al intérprete `/sbin/nologin`.
* **Contingencia / Troubleshooting (Cuenta de servicio con acceso a shell o bloqueo de conexión):** Si una cuenta operativa de servicio logra abrir consola SSH, verificar `/etc/passwd` con `grep ftp_estudiante /etc/passwd` y corregir con `sudo usermod -s /sbin/nologin ftp_estudiante`. Si MobaXterm arroja *Connection timed out*, comprobar que `ssh` esté habilitado en `sudo firewall-cmd --list-all` y que la interfaz esté en red Bridge.