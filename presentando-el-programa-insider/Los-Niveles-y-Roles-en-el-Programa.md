---
label: Los Niveles y Roles en el Programa
icon: upload-24
layout: default
order: 16
---

# Los Niveles y Roles en el Programa
--------------------------------

Para mayor gestión del Programa, hemos designado una serie de niveles o roles, para gestionar la organización, y que los miembros del Programa sepan qué rol tienen en él y qué funciones desempeñarán en ellos.

¡Conócelos a fondo!

## Probador (Tester)

Los miembros de este rol en el Programa, cumplen las siguientes funciones:

Cuando el creador tenga una nueva ISO en fase Beta, la instalarán en su PC físico o máquina virtual, y reportarán:

- Consumo de recursos
- Comportamiento de la ISO instalando programas
- Algún bug preinstalación

Este rol se complementa con los **Aportantes de características** y los **Reporteros de bugs.**

## Auditor de versiones

Los miembros de este rol en el Programa, cumplen la siguiente función: Cuando los **Reporteros de bugs**, **Aportantes de características**, **Probadores o Testers** y/o **el mismo creador** hayan compartido un **changelog** (historial de cambios) de lo reportado, eliminado o agregado en la ISO Beta en cuestión y la ISO Beta esté publicada, el **Auditor de versiones** instalará la ISO Beta objeto de pruebas y supervisará todo lo incluido en el changelog, y aplicará el siguiente filtro:

!!!success
Si la ISO cumple correcta y completamente el changelog, dará luz verde a la ISO Beta, para sacarla de la fase Beta y convertirla a un lanzamiento público.
!!!

!!!danger
Si la ISO incumple en algún aspecto el changelog, lo reportará a los roles mencionados antes, y devolverá la ISO para la respectiva aplicación de los cambios pertinentes.
!!!

## Reporteros de bugs
Los miembros de este rol en el Programa Insider, cumplen las siguientes funciones:

Suelen ser siempre los primeros en recibir las compilaciones más frescas de las nuevas versiones de ArkanoidOS; ellos instalan la compilación Beta más fresca producida para testeo especial de Insiders, y básicamente su rol consiste en reportar cualquier clase de bug que encuentren y que se considere que afectará a la usabilidad plena y correcta del sistema a futuro, en la compilación Beta objeto de pruebas.

## Aportantes de características

Los miembros de este rol en el Programa Insider, cumplen las siguientes funciones:

Es un rol que complementa al de los Reporteros de bugs y los Probadores o Testers, ellos trabajan conjuntamente con los Reporteros de bugs y con la misma compilación especial que reciben.

El trabajo de ellos consiste en buscar diferentes clases de software, personalizaciones y utilidades que cumplan con los lineamientos de ArkanoidOS y que puedan aportarle algo al sistema en su nueva versión. Es el rol que participa más activamente en la creación del changelog.

## Developers
Este rol ayuda y provee una mano en la producción de nuevas ediciones.