---
icon: desktop-download-24
expanded: false
label: Instalando ArkanoidOS
order: 27
---

# Instalando ArkanoidOS

¿Has decidido comenzar tu aventura por ArkanoidOS?

¡Perfecto! 🤩

Aquí te dejamos un tutorial breve sobre cómo instalar ArkanoidOS, ya que al no ser un Windows oficial, la instalación difiere un poco. Y es importante que conozcas eso, para instalar satisfactoriamente ArkanoidOS en tu PC.

!!!
Antes de que procedas con la instalación, [escoge qué edición de ArkanoidOS vas a instalar.](/Ediciones-de-ArkanoidOS.md)
!!!

## Paso 1 - Descarga de la ISO

!!!success
Dado que a partir del 4/03/2025 nuestro dominio cambia a uno propio, también cambiaremos nuestra página de Descargas.

Nuestra nueva página de descargas es: https://downloads.arkanoidos.com/.

¡Más simplificada, más útil, más unificada, tal como ArkanoidOS! En ella puedes filtrar por las versiones de Windows, las ediciones de ArkanoidOS, y puedes disfrutar de nuestra **Herramienta de identificación de PCs de ArkanoidOS (beta)**, que te ayuda a identificar la edición de ArkanoidOS más apta para tu PC específico.

Buen upgrade... ¡Esperamos que lo disfrutes!
!!!

Lo primero es ir a nuestra [página oficial](https://arkanoidos.com), y dirigirte a nuestra [página de Descargas.](https://downloads.arkanoidos.com)

![Página de Descargas de ArkanoidOS](/assets/Captura-de-pantalla-2025-08-22-221049.png)

Una vez allí, es hora de que escojas la edición que quieras de ArkanoidOS.

Para hacerlo, utiliza los filtros.

- Selecciona primero la versión de Windows base al lado izquierdo.
- Selecciona luego la edición de ArkanoidOS al lado derecho.

Una vez hayas seleccionado la que quieres, haz clic en el botón azul de Descargar para comenzar la descarga de la ISO.

!!!
Las ISOs están autoalojadas en nuestro dominio propio, por lo que gozarás de mejores velocidades de descarga de las ISO y una descarga más directa.
!!!

!!!
Si te sale más de 1 ISO con los filtros que utilices, **utiliza siempre la más reciente que salga de entre todas las que te salgan.**

Por cuestiones de ofrecerte la mejor experiencia, te recomendamos descargar siempre la **última versión disponible** de la edición que escojas, para tener las últimas soluciones de bugs, mejoras de rendimiento y agregados especiales.

Aunque... si la última versión disponible para la edición que escojas no te corre bien o experimenta errores o cuelgues en tu PC, puedes usar las versiones antiguas.
!!!

!!!
Aunque puedes utilizar nuestra **Herramienta de identificación de PCs de ArkanoidOS (beta)**, recuerda que esta todavía está en fase Beta. Ahora sólo es capaz de identificar procesadores Intel Core desde la 1° a la 14° Generación.

¡Pronto agregaremos soporte para más líneas de Intel (Atom, Celeron y Pentium) y procesadores AMD Stoney Bridge, Stoney Ridge y AMD Ryzen!

Si tienes un Intel Core, puedes utilizarla. Si tienes otros, te invitamos a esperar a los anuncios oficiales sobre esta herramienta en nuestros canales de interacción de ArkanoidOS.

¡Mantente atento!
!!!

!!!warning
Debido a que la actualización del hosting degradó su almacenamiento de 50 GB a 25 GB, **habrán algunas ISOs que no estén autoalojadas aún en el dominio.**

¡Esto es normal! Si una ISO que deseas no está autoalojada, utiliza la nota de Evernote del dominio temporal de ArkanoidOS para descargarla mientras obtenemos recurso económico para hacer un nuevo upgrade del hosting para que el almacenamiento sea suficiente para autoalojarlas todas.
!!!

Una vez escojas la versión, descárgala.

!!!
Recomendación personal: para una descarga más rápida de la ISO que escojas, te recomendamos usar la herramienta Internet Download Manager (IDM).

Puedes descargarla aquí:

https://internetdownloadmanager.com

Aunque primero, asegúrate de tener una conexión a Internet estable, o la ISO podría corromperse y darte problemas.

Si algo sale mal durante la descarga, puedes reiniciarla, y una vez finalice, te recomendamos comprobar su integridad con el método que te dejamos en la página oficial.
!!!

Una vez tengas la ISO descargada, usa la herramienta Rufus para flashear la ISO en tu USB.

Para hacerlo, sigue estos pasos:

- Descarga Rufus desde su página oficial: https://rufus.ie
- Una vez descargado, abre el ejecutable (debes tener permisos de administrador).
- Si Rufus te pregunta que si deseas permitir que Rufus busque automáticamente actualizaciones en línea, dale a No.
- Una vez hecho, se te desplegará esta interfaz:

![Tomado de Xataka Basics. Interfaz Rufus.](/assets/ormexbmr-hnbmd4pymltm_image.webp)

Asegúrate de que tu USB de instalación para ArkanoidOS esté enchufada. SI tienes otras conectadas, desconéctalas y deja sólo conectada la de instalación, para evitar confusiones.

!!!warning
Para las ediciones Lite, te recomendamos tener USB de mínimo 4 GB.

Para las ediciones + (Plus), mínimo 8 GB.

Para las ediciones Pro y VIP, los requisitos de USB son los mismos que las versiones Lite y + (Plus).

Si no cuentas con USB de las capacidades mínimas que requiere tu edición, puedes usar el programa [EasyBCD](https://easybcd.uptodown.com/windows) para arrancar el instalador sin usar USB.
!!!

- En **Elección de arranque**, haz clic en Seleccionar y busca el archivo ISO de instalación de ArkanoidOS que descargaste. Selecciónalo y cárgalo en Rufus haciendo clic en el botón de Abrir.
- Pon mucho cuidado en este aspecto: en el apartado **Esquema de partición**, si tienes un firmware BIOS de tipo UEFI, selecciona el esquema GPT. Si tienes un firmware BIOS de tipo BIOS/CSM/Legacy, selecciona MBR.

!!!danger
Antes de hacer la USB, fíjate en el tipo de BIOS que tiene tu PC.

Si escoges un esquema de partición incorrecto o uno que no corresponde a tu tipo de BIOS, Rufus te lanzará el siguiente error:

![](/assets/снимок-экрана-2022-10-31-021709.png)

Lo que básicamente te obligará a reiniciar la PC y recrear nuevamente la USB, usando el esquema correcto.

¡Asegúrate de escoger el esquema correcto para agilizar la instalación!
!!!

Puedes asegurarte del tipo de firmware BIOS de tu PC haciendo lo siguiente:

- Presiona las teclas **Windows + R**, escribe **msinfo32** y pulsa Enter.
- Una vez allí, busca el apartado **Modo de BIOS.**

!!!
Si en el apartado Modo de BIOS sale **Heredado**, significa que tu PC tiene un firmware BIOS de tipo **BIOS/CSM/Legacy**, es decir, de los antiguos.
!!!

!!!
Si en el apartado Modo de BIOS sale **UEFI**, pues... no hay pierde, tu PC tiene un firmware BIOS de tipo **UEFI (siglas de Unified Extensible Firmware Interface - Interfaz de Firmware Extensible Unificada)**.
!!!

- Luego de verificar esto, haz clic en Empezar para que Rufus comience el proceso.
- Si Rufus te despliega una ventana para configurar la experiencia de usuario de Windows, si usas una versión de ArkanoidOS desde Windows 7 a 10, ¡deja todo desmarcado! Esto evitará problemas en la instalación. Si usas una versión de Windows 11, marca todo, por seguridad.

!!!danger
Aunque Rufus lo advierte, te lo reiteramos:

Si tienes datos importantes en la USB que destinarás para instalar ArkanoidOS, **respáldalos primero, antes de crear la USB con el instalador.**

Dado que, con el proceso, Rufus **formateará por completo** la unidad USB que destines para ello.

¡Procede con cuidado!
!!!

Una vez estés seguro, dale a Sí. El proceso puede tardar unos minutos, así que sé paciente.

Una vez tengas la USB hecha, lo siguiente será proceder a arrancar el instalador.

## Paso 2 - Arrancar el instalador

Si creaste una USB, [sigue los pasos para instalar por USB](/instalando-arkanoidos/Instalando-ArkanoidOS-Instalación-por-USB.md).

Si no creaste USB porque no cuentas con USB de suficiente capacidad, [sigue los pasos para instalar mediante EasyBCD](/instalando-arkanoidos/Instalando-ArkanoidOS-Instalación-por-EasyBCD.md).

Si eres experimentado o si estás en una situación de emergencia donde los métodos anteriores no funcionen, [sigue los pasos para instalar mediante CMD](/instalando-arkanoidos/Instalando-ArkanoidOS-Instalación-por-CMD.md).