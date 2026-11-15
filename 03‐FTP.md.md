# 03 - Servidor de Transferencia de Archivos (FTP)

## 01 Arquitectura y Requisitos
* **Rol:** Servicio de transferencia de archivos mediante `vsftpd` con aislamiento de directorio local (`chroot`) y usuario restringido sin consola.
* **Cliente:** MobaXterm desde el host Windows conectado hacia la IP de CentOS en modo de red **Bridge**.
* **Control de acceso:** Usuario dedicado `ftp_estudiante` configurado con shell nulo (`/sbin/nologin`) para permitir transferencia de archivos pero impedir acceso interactivo a la terminal.

## 02 Despliegue y Configuración
1. **Instalación y habilitación del servicio:**
```bash
sudo dnf install vsftpd -y
sudo systemctl enable --now vsftpd
```
2. **Creación del usuario restringido sin shell:**
```bash
sudo useradd -s /sbin/nologin ftp_estudiante
sudo passwd ftp_estudiante
echo "/sbin/nologin" | sudo tee -a /etc/shells
```
3. **Parámetros aplicados en `/etc/vsftpd/vsftpd.conf`:**
```text
anonymous_enable=NO
local_enable=YES
write_enable=YES
chroot_local_user=YES
allow_writeable_chroot=YES
```
4. **Reinicio del servicio:**
```bash
sudo systemctl restart vsftpd
```

## 03 Aseguramiento Seguridad SELinux/Firewall
* **Firewalld:** Apertura estricta del servicio `ftp` (puertos `20/TCP`, `21/TCP` y rangos de puertos pasivos) mediante `sudo firewall-cmd --permanent --add-service=ftp` y `sudo firewall-cmd --reload`.
* **SELinux y Endurecimiento:** Habilitación del booleano `sudo setsebool -P ftpd_full_access on` para permitir transferencia controlada en directorios locales, combinada con `/sbin/nologin` para bloquear ejecución remota de comandos.

## 04 Pruebas de Aceptación y Troubleshooting
* **Caso de Prueba 1 (Conexión y transferencia FTP exitosa):** Sesión FTP establecida desde MobaXterm con `ftp_estudiante`, comprobando el acceso al entorno de transferencia de archivos:
<img width="758" height="595" alt="image" src="https://github.com/user-attachments/assets/7b3886ae-ba1d-4db0-9f6d-4b2cc46d2061" />

* **Caso de Prueba 2 (Restricción de consola / Acceso SSH denegado):** Intento de conexión SSH desde MobaXterm utilizando `ftp_estudiante`, rechazado por el sistema debido al shell nulo `/sbin/nologin`:
<img width="886" height="726" alt="image" src="https://github.com/user-attachments/assets/856646fc-5615-49df-883c-13417862cb8b" />

* **Contingencia / Troubleshooting (Bloqueo de SELinux impidiendo al FTP escribir en el directorio web):** Si en producción se configura un usuario FTP para publicar archivos directamente en `/var/www/html/`, SELinux bloquea la escritura (`553 Could not create file`) porque la carpeta posee el contexto `httpd_sys_content_t` y no `public_content_rw_t`. **Solución:** Habilitar el booleano `sudo setsebool -P ftpd_full_access on` y asignar el contexto `public_content_rw_t` al directorio compartido.