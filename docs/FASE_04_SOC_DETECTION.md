# Fase 4: Detección de Incidentes, Simulación MITRE ATT&CK y Análisis SOC

En esta fase final se ejecutaron escenarios controlados de ataque y manipulación de privilegios contra el Controlador de Dominio (`DC01` — Windows Server 2025), validando la recolección de logs mediante el agente Wazuh (`DC01-WindowsServer`), la correlación con el marco **MITRE ATT&CK** y el flujo de triaje L1/L2 en **Wazuh SIEM 4.11**.

---

## 1. Matriz de Detección y Telemetría Validada

| Escenario Simulado | Táctica / Técnica MITRE ATT&CK | Vector / Origen | Event ID (Windows) | Regla Wazuh (`rule.id`) | Severidad (`level`) |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **Alteración de Política de Auditoría** | Defense Evasion (`T1562.002`) | Local (`DC01`) | `4719` | `60112` (*Windows Audit Policy changed*) | `8` (Alta) |
| **Fuerza Bruta Local / LSASS** | Credential Access (`T1110`) | Local (`DC01`) | `4625` | `60122` (*Logon Failure - Unknown user or bad password*) | `5` (Media) |
| **Fuerza Bruta Remota vía SMB/NTLM** | Credential Access (`T1110.001`) | Remoto (`cyem-ubuntu` $\rightarrow$ `DC01`) | `4776` | `60104` (*Windows audit failure event*) | `5` (Media) |
| **Escalada de Privilegios en Grupo AD** | Persistence / Privilege Escalation (`T1098`) | Local (`DC01`) | `4728` / `4729` | `60137` / `60138` (*Group member added/removed*) | `5` / `3` |
| **Creación y Borrado de Cuenta Rogue** | Persistence (`T1136.001`) | Local (`DC01`) | `4720` / `4726` | `60109` / `60111` (*User account created/deleted*) | `8` / `8` (Alta) |

---

## 2. Ejecución y Triaje de Incidentes (SOC Incident Triage)

### Escenario 1: Ataque de Fuerza Bruta Local y Remota (`MITRE T1110`)

1. **Simulación Ejecutada:**
   - **Vector Local (`LogonUser` API):** Se ejecutó una ráfaga de 10 intentos de autenticación fallidos contra `corp.cesartraining.com\Administrator` mediante llamadas directas a `advapi32.dll` en PowerShell. <img width="1613" height="351" alt="image" src="https://github.com/user-attachments/assets/78bfa928-3456-40f6-890f-88e4ca9eaf29" />

   - **Vector Remoto (SMB/NTLM desde Linux):** Tras habilitar la regla entrante `445/tcp` en el Firewall de Windows y la subcategoría de validación de credenciales (`{0CCE923F-69AE-11D9-BED3-505054503030}`), se lanzaron 10 intentos consecutivos de sesión SMB desde el nodo Ubuntu (`cyem-ubuntu`):
     ```bash
     for i in {1..10}; do smbclient //192.168.100.222/IPC$ -U "CORP\\Administrator\%BruteForce$i" -c "exit"; done
     ```
     <img width="1610" height="346" alt="image" src="https://github.com/user-attachments/assets/a2569f2d-8803-4f85-8a88-ba5121be97c3" />

2. **Telemetría y Alertas Observadas en Wazuh:**
   - Los intentos locales generaron 10 alertas consecutivas bajo la regla **`60122`** (*Logon Failure - Unknown user or bad password*, Event ID `4625`).
   - La habilitación de auditoría disparó la alerta **`60112`** (*Windows Audit Policy changed*, severidad `8`), seguida inmediatamente por 10 alertas **`60104`** (*Windows audit failure event*, Event ID `4776`) correspondientes a la validación fallida de credenciales NTLM desde Ubuntu.
   - 
3. **Acción de Contención (Playbook SOC):**
   - Identificar la dirección IP origen del tráfico SMB (`cyem-ubuntu`) y aislar o bloquear el host si se trata de un intento no autorizado.
   - Verificar el estado de bloqueo de la cuenta objetivo (`Get-ADUser Administrator -Properties LockedOut`) y auditar la política de umbral de bloqueo de cuentas (*Account Lockout Policy*).

---

### Escenario 2: Escalada de Privilegios en Grupos Administrativos (`MITRE T1098`)

1. **Simulación Ejecutada:**
   Se asignó temporalmente una cuenta de usuario estándar del dominio al grupo privilegiado de administración (`GRP_Admin_RW`) y posteriormente se revirtió el cambio para restaurar el principio de mínimo privilegio:
   ```powershell
   Add-ADGroupMember -Identity "GRP_Admin_RW" -Members "<USUARIO_ESTANDAR>"
   Start-Sleep -Seconds 3
   Remove-ADGroupMember -Identity "GRP_Admin_RW" -Members "<USUARIO_ESTANDAR>" -Confirm:$false
   ```
   
2. **Telemetría y Alertas Observadas en Wazuh:**
   - Wazuh detectó en tiempo real la incorporación al grupo de seguridad global mediante el Event ID 4728 (A member was added to a security-enabled global group, regla 60137) y la posterior eliminación mediante el Event ID 4729 (regla 60138), registrando tanto la cuenta modificada como el administrador ejecutor (SubjectUserName). <img width="1601" height="107" alt="image" src="https://github.com/user-attachments/assets/c59caf05-e1ac-4328-9997-8037d8b1a1b1" />
3. **Acción de Contención (Playbook SOC):**
   - Contrastar el evento 4728 con los registros de gestión de cambios (Change Management / tickets L2).
   - Ante una modificación no autorizada, revocar de inmediato la membresía del grupo privilegiado, forzar el cierre de sesiones activas/tickets Kerberos y auditar la actividad reciente de la cuenta que ejecutó el cambio.

### Escenario 3: Creación y Eliminación de Cuenta de Persistencia (MITRE T1136.001)

1. **Simulación Ejecutada:**
Se simuló la creación de una cuenta de respaldo no autorizada (rogue account) en Active Directory para establecer persistencia y su posterior eliminación inmediata para limpiar el directorio:

```powershell
New-ADUser -Name "svc_backup_rogue" -SamAccountName "svc_backup_rogue" -Enabled $false
Start-Sleep -Seconds 3
Remove-ADUser -Identity "svc_backup_rogue" -Confirm:$false
```
2. **Telemetría y Alertas Observadas en Wazuh:**
   - La creación de la cuenta svc_backup_rogue disparó una alerta de severidad Alta (level 8) asociada al Event ID 4720 (A user account was created, regla 60109), seguida de la alerta correspondiente al borrado de la cuenta mediante el Event ID 4726 (A user account was deleted, regla 60111). <img width="1614" height="71" alt="image" src="https://github.com/user-attachments/assets/b8e33c8b-8337-4ea4-a5c4-de6ce1a8adc1" />

3. **Acción de Contención (Playbook SOC):**
   - Deshabilitar (Disable-ADAccount) o eliminar (Remove-ADUser) de inmediato cualquier cuenta que no cuente con una solicitud de alta aprobada en el inventario IAM.
   - Revisar los eventos de inicio de sesión (4624) para comprobar si la cuenta llegó a autenticarse y auditar la actividad de la cuenta administradora que ejecutó la creación (SubjectUserName).
