---
icon: command-palette-24
label: Capítulo 5.1 - Sophia Script
order: 7
---

# Capítulo 5.1 - Sophia Script
---------------------------------

*(Contenido generado y curado por Inteligencia Artificial (IA))*

Cuando se trata de modificar y optimizar Windows, el equipo de ArkanoidOS tiene claro cuál es la herramienta que debe encabezar la lista: **Sophia Script for Windows**, conocida como la navaja suiza de la personalización. ¡Y vaya que hace honor a su apodo! ✨

## ¿Qué es Sophia Script?

Sophia Script es un módulo de PowerShell inmensamente poderoso, diseñado para llevar tu sistema Windows al siguiente nivel. Su creador la describe como el módulo de PowerShell más completo y grande disponible en GitHub, y la verdad es que no exagera. Sophia Script no solo optimiza y limpia, sino que también automatiza tareas repetitivas y aporta más de 150 ajustes únicos que te permiten configurar Windows sin dañarlo.

Según su equipo, *"Sophia Script para Windows es ideal para optimizar y automatizar tareas rutinarias. Es el módulo más grande en GitHub para Windows 10 y Windows 11"*. Puedes explorar su magia en su repositorio oficial en GitHub:

[!ref Sophia Script for Windows | farag2 | GitHub](https://github.com/farag2/Sophia-Script-for-Windows)

## ¿Qué puede hacer Sophia Script?
La lista de funciones de Sophia Script es extensa, pero aquí te dejamos algunas de nuestras favoritas que usamos regularmente en ArkanoidOS:

- Optimiza la **privacidad y telemetría.**
- Desinstala OneDrive correctamente.
- Configura ajustes avanzados de **interfaz de usuario y personalización.**
- Desactiva tareas programadas innecesarias con un menú interactivo.
- Cambia la ubicación de carpetas de usuario (sin mover archivos).
- Elimina aplicaciones UWP (a nivel de usuario o globalmente).
- Instala **Visual C++ Redistributable** y **.NET Runtime** de forma automática.
- Integra distribuciones WSL (Linux) con un simple menú.
- Ajusta las características de seguridad.
- ¡Y mucho más! 

La capacidad de Sophia Script va desde limpiar archivos basura hasta desactivar funciones innecesarias, todo ello de manera segura y precisa.

Además, para los amantes de los detalles, Sophia Script incluso permite instalar cursores personalizados, como los que usamos en ArkanoidOS, con el estilo elegante de *Linux Mint* o *Manjaro*. 😉

## Requisitos para usar Sophia Script
Antes de lanzarte a usar Sophia, debes asegurarte de cumplir con ciertos requisitos, ya que es bastante estricta al respecto (¡y no perdona!):

- **Versiones de Windows soportadas (con todas sus actualizaciones instaladas):**
- Windows 10 1809 (Enterprise LTSC 2019)
- Windows 10 21H2 (Enterprise LTSC 2021)
- Windows 10 22H2
- Windows 11 23H2 y 24H2
- Windows 11 Enterprise LTSC 2024
- **Condición adicional:** El sistema operativo debe estar en **estado limpio** y no modificado previamente. (Sophia detecta modificaciones previas y se niega a ejecutarse).

## Cómo comenzar con Sophia Script

Sigue estos pasos para empezar a usar esta poderosa herramienta:

1. **Abre PowerShell como administrador:** Haz clic derecho en el botón de Inicio y selecciona *Windows Terminal (Administrador)* o *PowerShell (Administrador).*
2. **Ejecuta el comando para descargar Sophia Script:** Copia y pega el siguiente comando en PowerShell y presiona Enter: `iwr script.sophia.team -useb | iex`
3. **Accede a la carpeta del script descargado:** Una vez descargado, abre la carpeta y copia la ruta completa del archivo **Sophia.ps1.**
4. **Cambia el directorio en PowerShell:** Escribe `cd [ruta al script]` (pegando la ruta copiada) y presiona Enter.
5. **Configura permisos de ejecución:** Ejecuta el comando: `Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process -Force`
6. **Inicia Sophia Script:** Escribe `./Sophia.ps1` y presiona Enter.

## Recomendaciones y presets ArkanoidOS

Durante la ejecución, Sophia te guiará con menús interactivos para ajustes y personalización. Aquí tienes algunos tips que usamos en ArkanoidOS:

- **Desactivación de características:**
- Marcamos todo excepto *Carpeta de trabajo del cliente.*
- **Eliminación de características opcionales:**
- Marcamos todo excepto *Reconocedor matemático*.
- **Desinstalación de apps UWP (Metro) (dejando marcado Para todos los usuarios):**
- Para ediciones Lite, desinstalamos todo excepto:
- Fotos de Microsoft
- Calculadora de Windows
- Herramienta Recortes
- Para ediciones Plus (+), añadimos soporte para:
- *Xbox*
- *Xbox TCUI*
- *Game Bar*
-*Xbox Identity Provider*
- *Game Bar*
- *Reproductor multimedia de Windows (UWP)*

## El toque final
Al finalizar, Sophia aplicará los ajustes y reiniciará el Explorador de Windows. Si todo fue bien, verás las notificaciones de escritorio que confirman que el proceso ha concluido. ¡Tu sistema ahora está más ligero, optimizado y listo para lo que venga!

Con Sophia Script en tu arsenal, ya has dado un gran paso hacia la creación de un Windows completamente modificado y optimizado. ¿Qué sigue? **Windows 11 Debloat (por Raphire).** ¡No pares ahora, lo mejor está por venir! 🚀