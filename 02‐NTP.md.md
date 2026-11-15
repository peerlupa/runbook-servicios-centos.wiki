# 02 - Sincronización Horaria Corporativa (NTP)

## 01 Arquitectura y Requisitos
* **Rol:** Servidor maestro de tiempo en CentOS (`chronyd`) encargado de sincronizar el reloj del equipo cliente Windows tras una desconfiguración manual deliberada.
* **Conectividad:** Red en modo **Bridge** con visibilidad directa entre el host Windows y la máquina virtual CentOS.
<img width="855" height="351" alt="image" src="https://github.com/user-attachments/assets/8888eeeb-a91f-4bb6-90b2-2ff94f643d02" />

## 02 Despliegue y Configuración
1. **Desconfiguración intencional en Windows:** Se desactivó el ajuste automático de hora y se adelantó el reloj manualmente.
2. **Configuración en CentOS (`/etc/chrony.conf`):** Se habilitó el permiso de consultas de red y estrato local:
```text
allow all= 192.168.0.0/16
local stratum 10
<img width="886" height="737" alt="image" src="https://github.com/user-attachments/assets/633dd2e3-eddf-4a3d-bc7b-4aea6640ed0f" />
## 03 Sincronización exitosa
1. **Colocamos la IP del servidor y actualizamos la hora para verificar el cambio exitoso.
<img width="592" height="629" alt="image" src="https://github.com/user-attachments/assets/d38f2849-76cb-4d71-9652-631933854967" />

# 02 - Sincronización Horaria Corporativa (NTP)

## 01 Arquitectura y Requisitos
* **Rol:** Servidor maestro de tiempo en CentOS (`chronyd`) encargado de sincronizar el reloj del equipo cliente Windows tras una desconfiguración manual deliberada.
* **Conectividad:** Red en modo **Bridge** con visibilidad directa entre el host Windows y la máquina virtual CentOS.
<img width="855" height="351" alt="image" src="https://github.com/user-attachments/assets/8888eeeb-a91f-4bb6-90b2-2ff94f643d02" />
