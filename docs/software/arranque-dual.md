# Arranque dual (Windows 11 y Ubuntu 24.04 / 26.04)

Guía de configuración y mantenimiento para sistemas con arranque dual (Windows 11 y Ubuntu 24.04 / 26.04).

## 1. Ajustes de GRUB

Estas instrucciones configuran GRUB para esperar un máximo de **10 segundos** al iniciar y recordar automáticamente la **última selección de sistema operativo** (por ejemplo, Ubuntu si fue el último usado, o Windows si fue Windows). El proceso es idéntico en Ubuntu 24.04 y 26.04.

### Pasos de configuración

1. Abre el archivo de configuración de GRUB en una terminal:
   ```bash
   sudo nano /etc/default/grub
   ```
   - **Verificación:** El archivo se abre en `nano` mostrando las variables `GRUB_` actuales.

2. Actualiza las líneas existentes —o añádelas si faltan— para que coincidan con estos valores exactos (asegúrate de no dejar líneas `GRUB_DEFAULT` ni `GRUB_TIMEOUT` duplicadas):
   ```ini
   GRUB_DEFAULT=saved
   GRUB_SAVEDEFAULT=true
   GRUB_TIMEOUT_STYLE=menu
   GRUB_TIMEOUT=10
   ```
   Guarda y sal (`Ctrl+O`, `Enter` y luego `Ctrl+X`).
   - **Verificación:** Ejecuta el siguiente comando y confirma que las cuatro líneas aparecen una sola vez con los valores indicados:
     ```bash
     grep -E '^GRUB_(DEFAULT|SAVEDEFAULT|TIMEOUT)' /etc/default/grub
     ```

3. Aplica los cambios al gestor de arranque:
   ```bash
   sudo update-grub
   ```
   - **Verificación:** La salida termina con `done` y muestra tanto los kernels de Ubuntu como `Windows Boot Manager`.

4. Reinicia dos veces para probar (elige Windows en el primer reinicio y vuelve a reiniciar):
   ```bash
   sudo reboot
   ```
   - **Verificación:** El menú de GRUB muestra una cuenta atrás de 10 segundos y, en el segundo arranque, el cursor selecciona automáticamente Windows.

### Nota sobre sistemas de archivos

`GRUB_SAVEDEFAULT=true` guarda tu última elección en `/boot/grub/grubenv`. Esto funciona sin problemas en una partición `/boot` estándar en `ext4`, pero GRUB no puede escribir en `grubenv` si `/boot` está dentro de **LVM, Btrfs, ZFS o un volumen cifrado con LUKS** (en esos casos ignorará el ajuste o mostrará el aviso `sparse file not allowed`).

### Solución de problemas y ajustes extra

#### 1. Solucionar `error: bad shim lock signature`

Si aparece el error `bad shim lock signature` (habitualmente provocado por entradas de `memtest86+` sin firmar cuando Secure Boot está activo), desactiva el script de `memtest86+` en GRUB y regenera la configuración:
```bash
sudo chmod -x /etc/grub.d/20_memtest86+
sudo update-grub
```

#### 2. Solucionar teclas de flecha lentas o con doble salto

En algunos portátiles con pantallas de alta resolución, el modo gráfico de GRUB puede provocar retardo en el teclado o saltos dobles al pulsar las flechas. Cambiar GRUB a modo consola de texto soluciona el problema.

Añade o descomenta la siguiente línea en `/etc/default/grub`:
```ini
GRUB_TERMINAL=console
```
Después, aplica los cambios:
```bash
sudo update-grub
```

---

## 2. Sincronización de relojes

La solución más permanente para el desfase horario (habitualmente de 1 hora) entre ambos sistemas es configurar **Windows 11 para que utilice UTC** en el reloj de hardware, en lugar de cambiar Ubuntu a hora local.

Cambiar Ubuntu (`timedatectl set-local-rtc 1`) suele fallar a largo plazo —especialmente en los cambios de horario de verano/invierno— porque ambos sistemas operativos intentan ajustar el reloj de hardware de forma independiente.

> **Ubuntu 24.04 vs. 26.04:** No hay diferencias entre ambas versiones. Las dos utilizan `systemd-timesyncd` y guardan por defecto el reloj de hardware en UTC.

### Parte 1: Asegurar que Ubuntu usa UTC

Si anteriormente aplicaste el ajuste en Ubuntu, reviértelo para volver al comportamiento predeterminado en UTC:

1. Abre una terminal en Ubuntu y ejecuta:
   ```bash
   timedatectl set-local-rtc 0
   ```

2. Comprueba el cambio:
   ```bash
   timedatectl
   ```
   - **Verificación:** Confirma que la salida muestra `RTC in local TZ: no`.

### Parte 2: Configurar Windows 11 para usar UTC

Inicia sesión en Windows 11 y añade la clave de registro `RealTimeIsUniversal`.

1. Haz clic derecho en el botón **Inicio** y selecciona **Terminal (Administrador)** (o **Símbolo del sistema (Administrador)**).

2. Ejecuta el siguiente comando para crear la entrada de registro QWORD (64 bits):
   ```cmd
   reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\TimeZoneInformation" /v RealTimeIsUniversal /t REG_QWORD /d 1 /f
   ```
   - **Verificación:** La terminal responde `La operación se completó correctamente.`

3. Ve a **Configuración > Hora e idioma > Fecha y hora**.
   - Asegúrate de que **Establecer hora automáticamente** esté **Activado**.
   - Haz clic en **Sincronizar ahora**.
   - **Verificación:** La hora de última sincronización se actualiza y el reloj de la barra de tareas muestra la hora correcta.

4. Haz un **Reinicio** completo (no Apagar) hacia Ubuntu, y vuelve a reiniciar hacia Windows 11.
   - **Verificación:** Ambos sistemas muestran exactamente la misma hora local sin necesidad de sincronizar manualmente.

### Opcional: Comprobar o desactivar el Inicio rápido (Fast Startup) de Windows

El **Inicio rápido** de Windows hiberna el kernel en lugar de hacer un apagado completo, lo que en ocasiones puede causar pequeños desajustes horarios en arranque dual.

Para desactivarlo:
1. Abre el **Panel de control**.
2. Ve a **Hardware y sonido > Opciones de energía > Elegir el comportamiento de los botones de inicio/apagado**.
3. Haz clic en **Cambiar la configuración actualmente no disponible**.
4. Desmarca **Activar inicio rápido (recomendado)** y guarda los cambios.

> **Nota:** Si la opción **Activar inicio rápido** no aparece en ese menú (algo habitual en portátiles modernos), significa que la Hibernación está desactivada a nivel de sistema y, por tanto, el Inicio rápido ya está deshabilitado. Puedes confirmarlo en **Terminal (Administrador)** ejecutando:
> ```cmd
> powercfg /a
> ```
> Si **Hibernar** e **Inicio rápido** aparecen en la sección de estados no disponibles, no necesitas hacer nada más.