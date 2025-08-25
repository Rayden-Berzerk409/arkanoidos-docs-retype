---
icon: cpu-24
label: Instalando ArkanoidOS - Instalación por EasyBCD
order: 25
---

# Instalando ArkanoidOS - Instalación por EasyBCD
--------------------------------

Si no pudiste crear la USB, sigue este método:

## Paso 1 - Instala EasyBCD

Sigue el link dejado en la página [Instalando ArkanoidOS](/instalando-arkanoidos/Instalando-ArkanoidOS.md) para descargar EasyBCD.

Una vez lo descargues, ejecuta el instalador, sigue los pasos en pantalla e instala EasyBCD.

## Paso 2 - Configura la partición de arranque del instalador

Antes de trabajar con EasyBCD, deberás configurar una partición desde la cual arrancar el instalador.

Primero, abre el Administrador de discos.

- Presiona la tecla **Windows + R**, escribe diskmgmt.msc y presiona Enter.
- Te aparecerá esta ventana:

![Administrador de discos](/assets/8dwe_b51xeg9ghfgff2zx_image.webp)

- Haz clic derecho en tu partición principal (C:) y haz clic en Reducir volumen.
- Espera un momento y te aparecerá la siguiente ventana:

![Reducción del volumen](/assets/nwdbe0wxt3jxkcydysvej_image.webp)

!!!
Si instalarás las ediciones Lite, haz la partición de mínimo **4 - 5 GB (4000 o 5000 MB).**

Si instalarás las ediciones + (Plus), haz la partición de mínimo **5 - 6 GB (5000 o 6000 MB).**

Igual pasa con las ediciones Pro y VIP.
!!!

- Una vez asignes el espacio de la partición de arranque, haz clic en **Reducir.**
- Cuando finalice el proceso, la partición que crees aparecerá de la siguiente manera:

![Apariencia del espacio no asignado](/assets/6awaovywvui1d9sot137w_image.webp)

- Haz clic derecho en la partición con la cinta negra y haz clic en **Nuevo volumen simple**.
- Sigue los pasos en pantalla y finalmente haz clic en Finalizar.

## Paso 3 - Monta la ISO y extrae sus archivos

Una vez crees la partición, lo siguiente será montar la ISO y extraer su contenido en la partición que acabas de crear.

- Ve a la carpeta donde descargaste la ISO, selecciónala, dale click derecho y haz clic en **Montar imagen de disco.**
- Te debería aparecer así:

![Contenidos de la ISO](/assets/6awaovywvui1d9sot137w_image.webp)

- Selecciona todos los contenidos de la ISO, presiona Ctrl + C, dirígete a la partición que creaste y presiona Ctrl + V para extraer los archivos en la partición.

## Paso 4 - Utiliza EasyBCD para configurar el arranque

Una vez extraigas los archivos de la ISO en la partición, es hora de utilizar EasyBCD.

- Abre el menú Inicio y busca EasyBCD en él.
- Selecciona el idioma y haz clic en **Go**.
- En el aviso que salga, selecciona Aceptar.
- Te debería sacar una interfaz como esta:

![Interfaz de EasyBCD](/assets/cqiew_xsw9935stipjvs6_image.webp)

- Haz clic en **Añadir entrada**.

- En el apartado **Medio Portátil/Externo**, haz clic en la pestaña **WinPE**.

- Asígnale nombre a la entrada y haz clic en este ícono ![](/assets/Captura-de-pantalla-2025-08-22-231838.png)

- Ingresa a la partición que creaste y entra en la carpeta llamada **sources.**

- Allí, selecciona el archivo llamado **boot.wim** y selecciona Aceptar.

- Una vez lo hagas, selecciona este ícono ![](/assets/Captura-de-pantalla-2025-08-22-231559.png) y cuando te aparezca abajo de la ventana de EasyBCD lo siguiente:

> "¡Entrada [nombre de la entrada] añadida al menú de arranque!"

- Dirígete a **Editar el menú de arranque.**
- Comprueba que los datos que aparezcan allí sean los correctos, configura el tiempo del cargador de arranque en 60 segundos y haz clic en **Guardar configuración**.

Si te aparece debajo de la ventana de EasyBCD lo siguiente:

> "¡Configuración del menú de arranque guardada con éxito!"

Puedes proceder a cerrar la ventana de EasyBCD y reiniciar la PC.

Cuando arranque, Windows te preguntará qué sistema operativo iniciar. Haz clic en la entrada que creaste (identifícala por el nombre) y espera.

Efectúa la instalación normalmente (como se indica en el sub-artículo [Instalando ArkanoidOS - Instalación por USB](/instalando-arkanoidos/Instalando-ArkanoidOS-Instalación-por-USB.md)) e instala tus programas preferidos cuando la instalación finalice usando el menú extendido, accediendo al submenú **ArkanoidOS - Program Hub.**

¡Disfruta tu nuevo ArkanoidOS!