---
icon: command-palette-24
label: Capítulo 5.3 - Win Debloat Tools (LeDragoX)
order: 5
---

# Capítulo 5.3 - Win Debloat Tools (LeDragoX)
---------------------------------

*(Contenido generado y curado por Inteligencia Artificial (IA))*

Tras integrar las bondades de **Sophia Script** y **Windows 11 Debloat** en nuestro proyecto, es momento de añadir lo que podríamos llamar la “vainilla de la crema” en este proceso: **Win Debloat Tools**, una caja de herramientas multifuncional que lleva la personalización y optimización de Windows a otro nivel. 🎯

Esta completa solución no solo se centra en el debloating, sino que también abre la puerta a personalizar hasta el más mínimo detalle del sistema operativo, con ajustes clave que mejoran el rendimiento y la privacidad, y hasta te permite instalar programas de forma automática. ¡Sí, adiós procesos manuales! 😉

## ¿Qué es Win Debloat Tools?
Win Debloat Tools es el proyecto resucitado de un script originalmente creado por W4RH4WK, pero completamente reinventado por **LeDragoX**. Su misión: *"Reimaginar Windows como un sistema operativo mínimo, optimizado y libre de bloatware, pero sin sacrificar funciones esenciales"*. Puedes explorar su repositorio oficial en GitHub:

[!ref Win Debloat Tools | LeDragoX | GitHub](https://github.com/LeDragoX/Win-Debloat-Tools)

Lo que realmente nos encanta de esta herramienta en ArkanoidOS es lo versátil que resulta para cualquier nivel de personalización, desde eliminar bloatware hasta aplicar ajustes de seguridad, personalización, e incluso manejar servicios con un impacto mínimo en el rendimiento.

## Características clave de Win Debloat Tools

Win Debloat Tools lo tiene todo. Aquí te dejamos las principales funciones que lo hacen tan especial:

1. **Optimización total del sistema:**
- Elimina bloatware, incluidas aplicaciones UWP que vienen preinstaladas.
- Desactiva telemetría intrusiva y servicios que afectan la privacidad.
- Aplica ajustes que optimizan la velocidad y el rendimiento del sistema.

2. **Ajustes avanzados de personalización:**
- Modifica la interfaz de usuario según tus preferencias.
- Desactiva funciones obsoletas y habilita características útiles.
- Cambia configuraciones en el Explorador de archivos y el menú contextual.

3. **Gestión de software:**
- Permite instalar programas automáticamente a través de **winget** o **Chocolatey**.
- Facilita la eliminación de servicios como **OneDrive**, **Xbox** y hasta **Microsoft Edge.**

4. **Limpieza del sistema:**
- Realiza una limpieza de archivos temporales, carpetas residuales como Windows.old, y más.
- Incluye herramientas externas como **AdwCleaner** y **OOShutUp10** para ajustes de seguridad adicionales.

5. **Sistema robusto y seguro:**
- Crea puntos de restauración antes de aplicar cambios.
- Optimiza servicios pesados para SSDs o discos mecánicos según lo necesites.
- Registra logs de los ajustes aplicados para mayor transparencia.

## Cómo usar Win Debloat Tools

Win Debloat Tools es fácil de usar, ya sea que prefieras trabajar directamente con código (CLI) o con una interfaz gráfica (GUI). Aquí te mostramos cómo empezar:

1. **Descarga y configuración inicial:**

- Dirígete al repositorio de GitHub y descarga el archivo ZIP desde la sección [README.md](https://github.com/LeDragoX/Win-Debloat-Tools/blob/main/README.md).

- Extrae el contenido y abre el archivo **OpenTerminalHere.cmd.** Esto abrirá una ventana de PowerShell como administrador y posicionará automáticamente la consola en la carpeta del script.

2. **Ejecución en modo GUI:**

`Set-ExecutionPolicy Unrestricted -Scope CurrentUser -Force; ls -Recurse *.ps*1 | Unblock-File; .\"WinDebloatTools.ps1"`

Esto configura los permisos y ejecuta el script principal.

3. **Usa la interfaz gráfica:**

- Espera a que cargue el logo ASCII de Win Debloat Tools y su elegante GUI. Una vez lista, estarás a un clic de transformar tu sistema.

## Presets ArkanoidOS

En ArkanoidOS, la regla es simple: ¡mantenerlo eficiente y fácil! Aquí te contamos cómo lo usamos:

1. **Optimización inicial:** Presiona el botón **"Apply Tweaks"** y deja que Win Debloat Tools haga su magia. Este paso aplica todos los ajustes preconfigurados y toma entre 5 y 15 minutos, dependiendo del rendimiento de tu equipo.

2. **Ajustes adicionales:**
- Para una experiencia **ArkanoidOS Lite**, utiliza los siguientes botones:
- *Run a Disk Cleanup*: Limpieza de disco.
- *Remove Temporary Files*: Eliminar archivos temporales.
- *Remove Windows.old Folder*: Eliminar la carpeta Windows.old.
- *Remove OneDrive*: Quitar OneDrive.
- *Remove Xbox*: Eliminar apps y servicios de Xbox.

- Para una experiencia **ArkanoidOS Plus**, usa los mismos botones pero **no elimines Xbox.**

3. **Instalación de programas (opcional):** Si necesitas instalar software adicional, dirígete a la pestaña *Software Install*, selecciona los programas que desees y haz clic en *Install Selected*. En unos minutos, estarán listos para usar.

## Un consejo final

Una vez que termines, cierra la interfaz GUI. Win Debloat Tools te pedirá reiniciar el sistema para aplicar ciertos cambios. Aunque puedes continuar sin reiniciar, te recomendamos hacerlo para evitar problemas más adelante. ¡Mejor prevenir que lamentar! 😉

Con Win Debloat Tools, ya estás un paso más cerca de un Windows totalmente optimizado. Y lo mejor es que todavía hay más herramientas por descubrir. En el próximo capítulo, exploraremos **Winhance**, una solución innovadora creada por **Memstechtips** que ha sido una gran incorporación en ArkanoidOS. ¡No te detengas ahora, que el viaje sigue siendo emocionante! 🚀