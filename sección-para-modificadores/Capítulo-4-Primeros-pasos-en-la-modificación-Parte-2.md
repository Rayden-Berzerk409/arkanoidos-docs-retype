---
icon: list-ordered-24
label: Capítulo 4 - Primeros pasos en la modificación (Parte 2)
order: 9
---

# Capítulo 4 - Primeros pasos en la modificación (Parte 2)
---------------------------------

*(Contenido generado y curado por Inteligencia Artificial (IA))*

Ahora que has preparado tu entorno de trabajo con VirtualBox o VMware, es momento de afinar detalles cruciales antes de sumergirnos en la modificación profunda. Para garantizar un funcionamiento fluido y sin interrupciones, debes instalar los controladores adecuados y actualizar el sistema operativo. Estos pasos son fundamentales para asegurar compatibilidad, estabilidad y acceso a herramientas esenciales de optimización.

## Instalación de controladores en la máquina virtual

Tanto si has elegido VirtualBox como VMware Workstation 17 Pro, necesitarás instalar sus respectivos controladores para mejorar el rendimiento y la integración con el sistema anfitrión.

Estos son los pasos si utilizas VirtualBox como tu software de virtualización:

1. Una vez dentro de la máquina virtual con Windows instalado, dirígete a la barra superior de VirtualBox.
2. Haz clic en **Dispositivos** y selecciona **Insertar imagen de CD de los complementos del invitado.**
3. Espera unos segundos a que Windows reconozca el CD virtual.
4. Abre el **Explorador de Windows** y verás una nueva unidad de disco llamada *VirtualBox Guest Additions*.
5. Haz doble clic en ella y luego ejecuta el archivo **VBoxGuestAdditions-amd64.exe.**
6. Sigue los pasos del asistente de instalación.
7. Al finalizar, reinicia la máquina virtual.

Ahora, si utilizas VMware Workstation 17 Pro, estos son los pasos que debes seguir:

1. Con la máquina virtual encendida, dirígete a la barra superior de VMware Workstation.
2. Haz clic en **VM** y luego en **Install VMware Tools....**
3. Abre el **Explorador de Windows** y busca el CD virtual llamado *VMware Tools*.
4. Dentro, ejecuta el archivo **setup.exe**.
5. Selecciona la opción de instalación **Típica** y sigue las instrucciones.
6. Una vez completada la instalación, reinicia la máquina virtual.

## Actualización del sistema operativo

Para una modificación efectiva, es indispensable tener Windows completamente actualizado. Esto garantizará que las herramientas de optimización funcionen sin problemas y que el sistema sea lo más estable posible.

1. Abre **Configuración** en la máquina virtual (atajo: Windows + I).
2. Dirígete a Windows Update.
3. Busca actualizaciones y descarga todas las que aparezcan.
4. **Importante**: NO instales actualizaciones de características que cambien la versión de Windows (ejemplo, de Windows 10 2004 a 22H2 o de Windows 11 22H2 a 24H2), ya que podrías perder la base sobre la que trabajarás.
5. Las actualizaciones esenciales incluyen:
- Actualizaciones de seguridad.
- Actualizaciones de vista previa de **.NET Framework 3.5 y 4.8.**
- Parches y mejoras de estabilidad.

6. Reinicia la máquina virtual tantas veces como sea necesario hasta que Windows Update indique que el sistema está completamente actualizado.

## Listo para la modificación

Con los controladores instalados y el sistema actualizado, tu máquina virtual está lista para entrar en la fase de optimización y modificación. En el siguiente capítulo, abordaremos las herramientas y técnicas necesarias para comenzar a transformar Windows en una versión personalizada y optimizada al estilo ArkanoidOS.

Prepárate, porque aquí es donde la verdadera magia comienza. ¡Nos vemos en el siguiente capítulo!