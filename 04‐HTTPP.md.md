# 04 - Despliegue de Servidor Web (HTTP)

## 01 Arquitectura y Requisitos
* **Rol:** Publicación de sitio web estático personalizado mediante **Apache (`httpd`)** en el directorio raíz `/var/www/html/` sobre CentOS en modo de red **Bridge**, incorporando los nombres completos de los estudiantes e imagen de evidencia.
* **Puertos:** `80/TCP` (HTTP) y `443/TCP` (HTTPS).

## 02 Despliegue y Configuración
1. **Instalación y activación del servidor web Apache:**
```bash
sudo dnf install httpd -y
sudo systemctl enable --now httpd
```
2. **Edición del código HTML personalizado (`sudo nano`):** Se modificó el archivo `index.html` sustituyendo la página predeterminada por el diseño personalizado (*"Página en mantenimiento por Patricio Pérez y Christian Valencia"*) e incorporando la imagen de evidencia:
   
<img width="886" height="984" alt="image" src="https://github.com/user-attachments/assets/742fe619-7107-4108-a5ec-df8018539fbd" />


3. **Despliegue en el directorio raíz web (`/var/www/html/`):** Copia del archivo `index.html` hacia el directorio de publicación de Apache:
   <img width="886" height="252" alt="image" src="https://github.com/user-attachments/assets/cea781af-2e1b-4e4d-8cb3-1165fd68ec07" />

## 03 Aseguramiento Seguridad SELinux/Firewall
* **Firewalld:** Habilitación de los puertos `80/TCP` y `443/TCP` mediante `sudo firewall-cmd --permanent --add-service=http`, `sudo firewall-cmd --permanent --add-service=https` y `sudo firewall-cmd --reload`.
* **Permisos y Contexto SELinux:** Asignación de permisos de lectura `chmod 644` sobre los archivos web y verificación del contexto `httpd_sys_content_t` (`sudo restorecon -Rv /var/www/html/`) para evitar bloqueos de acceso tipo `403 Forbidden`.

## 04 Pruebas de Aceptación y Troubleshooting
* **Caso de Prueba 1 (Validación de estado HTTP):** Comprobación de respuesta del servidor mediante `curl -I http://localhost` obteniendo código `HTTP/1.1 200 OK`.
* **Caso de Prueba 2 (Validación visual desde navegador cliente):** Acceso desde el navegador hacia la IP del servidor CentOS comprobando la publicación de la página personalizada a nombre de **Patricio Pérez y Christian Valencia**:
  <img width="1038" height="511" alt="image" src="https://github.com/user-attachments/assets/81cdecf7-f55d-4bf7-a798-57c950a92477" />
* **Contingencia / Troubleshooting (Error `403 Forbidden` al copiar o mover archivos a `/var/www/html/`):** Cuando un archivo HTML o imagen se edita en `/home/usuario` y se mueve con `mv` hacia `/var/www/html/`, conserva su etiqueta original `user_home_t`, haciendo que SELinux bloquee la lectura de Apache (`403 Forbidden`) incluso con permisos `644`. **Solución:** Ejecutar `sudo restorecon -Rv /var/www/html/` para restablecer el contexto `httpd_sys_content_t` y confirmar con `ls -Z /var/www/html/`.