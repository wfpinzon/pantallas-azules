# 💻 Recuperación de Sistemas Operativos tras Actualizaciones Fallidas (BSOD)

### 1. Síntoma Común
El equipo entra en un bucle de reinicios constantes mostrando una Pantalla Azul (BSOD) con códigos como `INACCESSIBLE_BOOT_DEVICE` o `PAGE_FAULT_IN_NONPAGED_AREA` después de un despliegue de parches.

### 2. Acciones de Recuperación Avanzada

#### Paso A: Acceder al Entorno de Recuperación (WinRE)
Fuerza el apagado del equipo 3 veces seguidas durante el arranque para activar el menú de **Reparación Automática** > **Opciones Avanzadas** > **Solucionar Problemas** > **Opciones Avanzadas** > **Símbolo del Sistema**.

#### Paso B: Desinstalación de Actualizaciones por Comando
Identificar el disco real de Windows (a veces en WinRE cambia a `D:` o `E:`) y listar los paquetes instalados recientemente:
```cmd
dism /image:C:\ /get-packages /format:table
```
Busca el paquete instalado en la fecha del fallo (ej: `Package_for_RollupFix~...`). Desinstálalo con:
```cmd
dism /image:C:\ /remove-package /packagename:NOMBRE_DEL_PAQUETE_AQUÍ
```

#### Paso C: Reparación de Archivos de Sistema e Integridad del Disco
Si el problema no fue una actualización, ejecuta diagnósticos de hardware/software sobre el disco duro:
```cmd
chkdsk C: /f /r
sfc /scannow /offbootdir=C:\ /offwindir=C:\windows
```
Reinicia el equipo para comprobar si el sistema operativo inicia normalmente.
