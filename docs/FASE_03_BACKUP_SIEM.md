
# Fase 3: Hardening de Auditoría (GPO) y Despliegue de Wazuh SIEM

En esta tercera fase se habilitó la generación de telemetría crítica de seguridad en el Controlador de Dominio (`DC01` — Windows Server 2025) mediante Políticas de Grupo (GPO) y se desplegó una plataforma SIEM centralizada (**Wazuh 4.11 All-in-One**) sobre el nodo Ubuntu (`cyem-ubuntu.corp.cesartraining.com`) para la recolección y correlación de eventos.

*(Nota de Arquitectura: Para optimizar el almacenamiento y los recursos de hardware del entorno virtualizado, se omitieron copias de seguridad locales redundantes, priorizando el endurecimiento de auditoría en tiempo real, el monitoreo SIEM y la integración de agentes).*

---

## 1. Hardening de Auditoría Avanzada en Active Directory (GPO)

Por defecto, Windows Server omite el registro detallado de eventos de autenticación y cambios administrativos. Se editó la política **`Default Domain Controllers Policy`** (`gpmc.msc`) bajo la ruta:
`Configuración del equipo > Directivas > Configuración de Windows > Configuración de seguridad > Configuración de directiva de auditoría avanzada > Directivas de auditoría`

Se habilitó el registro de **Éxitos y Fallos (*Success and Failure*)** en las siguientes subcategorías críticas:

- **Inicio/cierre de sesión:**
  - *Auditar inicio de sesión* — Event IDs `4624` (inicio exitoso) y `4625` (inicio fallido / detección de fuerza bruta).
  - *Auditar bloqueo de cuenta* — Event ID `4740`.
- **Administración de cuentas:**
  - *Auditar administración de cuentas de usuario* — Event IDs `4720` (creación), `4726` (eliminación) y `4724` (restablecimiento de contraseña).
  - *Auditar administración de grupos de seguridad* — Event IDs `4728` y `4732` (detección de escalada de privilegios en grupos como `GRP_Admin_RW` o `Domain Admins`).

### Aplicación y Verificación en `DC01`:
```powershell
gpupdate /force
auditpol /get /category:*
```

<img width="428" height="111" alt="image" src="https://github.com/user-attachments/assets/e12ad365-3f67-48e9-b381-4b34ea8a4378" />


<img width="430" height="145" alt="image" src="https://github.com/user-attachments/assets/1dac8d65-1304-40bf-80e1-080760868f94" />

## 2. Despliegue de Servidor Wazuh SIEM 4.11 (All-in-One)
Para centralizar el análisis de seguridad sin añadir una máquina virtual adicional al hipervisor, se instaló el stack completo de Wazuh 4.11 (wazuh-indexer, wazuh-manager y wazuh-dashboard) directamente en el nodo Ubuntu (cyem-ubuntu).

### Instalación Automatizada:
``` bash
curl -fSLO [https://packages.wazuh.com/4.11/wazuh-install.sh](https://packages.wazuh.com/4.11/wazuh-install.sh)
sudo bash ./wazuh-install.sh -a -i
```

## 3. Optimización de Recursos y Estabilización (Performance Tuning)
Al ejecutar el stack SIEM (Java/OpenSearch + Node.js) en paralelo con Windows Server 2025 en un host con recursos limitados, se aplicaron cuatro ajustes de rendimiento y red para garantizar la estabilidad tras cada reinicio:

### 3.1Reducción y Simetría de JVM Heap Size (Wazuh Indexer):

``` bash
sudo sed -i '/^-Xm[sx]/d' /etc/wazuh-indexer/jvm.options
echo -e "-Xms1g\n-Xmx1g" | sudo tee -a /etc/wazuh-indexer/jvm.options
sudo sysctl -w vm.max_map_count=262144
```
### 3.2 Ajuste de Memoria en Node.js (Wazuh Dashboard):

``` bash
sudo mkdir -p /etc/systemd/system/wazuh-dashboard.service.d
echo -e "[Service]\nEnvironment=NODE_OPTIONS=--max-old-space-size=1024" | sudo tee /etc/systemd/system/wazuh-dashboard.service.d/override.conf
```

### 3.3 Aprovisionamiento de Memoria Swap Persistente (2 GB):

``` bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### 3.4 Optimización de Arranque del Manager y Migración a Puerto No Privilegiado (8443):
- Se deshabilitó el módulo vulnerability-detection en /var/ossec/etc/ossec.conf y se amplió TimeoutStartSec=300 para evitar bloqueos por I/O durante el arranque.
- Se configuró server.port: 8443 y server.host: 0.0.0.0 en /etc/wazuh-dashboard/opensearch_dashboards.yml y se habilitaron las reglas en UFW:

### UFW:

``` bash
sudo ufw allow 8443/tcp
sudo ufw allow 1514/tcp
sudo ufw allow 1515/tcp
```

### Validación de Servicios Activos:

``` bash
sudo systemctl is-active wazuh-indexer wazuh-manager wazuh-dashboard
# Salida verificada: active / active / active
```
<img width="724" height="69" alt="image" src="https://github.com/user-attachments/assets/62d07705-b3e8-40c6-8815-04fb841adf9a" />

## 4. Integración y Registro del Agente (DC01-WindowsServer)

### 4.1. Desde el panel web de Wazuh (https://<IP_UBUNTU>:8443 $\rightarrow$ Endpoints summary $\rightarrow$ Deploy new agent), se generó el instalador MSI para Windows con el nombre de agente DC01-WindowsServer.
### 4.2. Se ejecutó la instalación vía PowerShell como Administrador en DC01 (192.168.100.222) y se inició el servicio:

``` PowerShell
NET START WazuhSvc
```

### 4.3 Estado Verificado en Dashboard:

Agent ID: 001

Name: DC01-WindowsServer

IP Address: 192.168.100.222

OS: Microsoft Windows Server 2025 Standard Evaluation (10.0.26100.32230)

Status: Active (Conectado)

<img width="1863" height="482" alt="image" src="https://github.com/user-attachments/assets/8daed00a-e0f5-49a1-94fe-10ba969d5509" />
