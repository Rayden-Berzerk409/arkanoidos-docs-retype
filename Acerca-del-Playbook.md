---
label: Acerca del Playbook
icon: book-24
layout: default
order: 18
---

# Acerca del Playbook
--------------------------------

Espera... qué? ¿Qué es esto?

Tal vez te preguntes el motivo de la existencia de esta nueva página en nuestra Base de Conocimientos.

En el equipo de ArkanoidOS estamos realmente muy ansiosos, ¿sabes porqué?

Pues te lo decimos.... ¡ahora nos convertimos en un proyecto de Windows modificado open-source!

Pero no somos completamente open-source; todo viene gracias a un gran proyecto, proyecto el cual ya algunos proyectos de Windows modificados se están uniendo (incluyéndonos a nosotros!), y que puede marcar un nuevo estándar en esto de los Windows modificados: ¡AME Wizard!

Para explicar de forma breve, AME Wizard es un asistente para trabajos de desatendido para Windows creado por el equipo de Windows Ameliorated, programado en C# y Microsoft .NET, para facilitarnos a nosotros como modificadores (y por supuesto, a ti como usuario final) el poder tener un Windows a medida sin necesidad de tareas demasiado técnicas (cosas de las cuales ya nos encargamos nosotros).

AME Wizard basa su funcionamiento mediante archivos llamados Playbooks, los cuales son archivos comprimidos en un formato 7-Zip que dentro contienen las instrucciones que AME Wizard ejecutará para personalizar tu Windows, optimizarlo y limpiar su basura sin necesidad de poseer una ISO en frío; en pocas palabras, AME Wizard optimiza tu sistema en caliente, para que tengas el Windows mod que quieras instalado en un chasquido de tus dedos.

Los Playbooks de AME Wizard son hechos en lenguaje YAML, un lenguaje parecido al HTML y XML, pero con una sintaxis más comprensible para el desarrollador.

Ahora que contextualizamos un poco, estás en lo correcto: hemos tomado la decisión de pasarnos de la modalidad de ISO precompilada como la llevamos hasta ahora, para pasarnos al innovador modelo de los Playbooks de AME Wizard. ¿Interesante, no lo crees?

Nuestros Playbooks, a diferencia de otros proyectos como AtlasOS y ReviOS (por el Revision Project), que sólo poseen 1 Playbook, son hechos de a 3 Playbooks, para poder cubrir las ediciones de ArkanoidOS: Lite, + (Plus) y Pro. Cada Playbook está programado para implementar la edición específica de ArkanoidOS que quieras, todo simplemente con el hecho de descargar nuestro Playbook desde nuestro repositorio de GitHub oficial, arrastrarlo dentro de AME Wizard, personalizar las opciones del Playbook y dejar que AME Wizard se encargue de todo.

Además... momento del dato curioso: si en medio de las pruebas, logramos testear y certificar esto, nuestro proyecto sería el **3° proyecto de Windows modificado en transicionarse a la modalidad de Playbooks de AME Wizard**, el **1° en poseer más de 1 Playbook** (para cubrir las ediciones y para proveer una experiencia ArkanoidOS personalizada para cada usuario), y el **1° en que sus Playbooks soporten versiones ya descontinuadas de Windows, pero que aún así nosotros cubrimos, tales como Windows 7 y Windows 8.1.**

Entonces sí... aparte de que nos facilitamos la vida, ¡nos convertimos oficialmente en open-source!

Aunque claro, no nos llevamos TODO el crédito del trabajo que se ha hecho con los Playbooks; claro que no ^^.

Nuestros Playbooks son forks o remixes de un Playbook ya conocido: el Playbook del proyecto ReviOS, por el Revision Project.

Aproximadamente de un 75%-80% del código de los Playbooks fue hecho utilizando de base el Playbook de ReviOS.

Lo bueno es que están licenciados bajo la licencia Creative Commons CC-BY-NC-SA 4.0, lo que nos permite remixearlo o adaptarlo, siempre y cuando demos créditos.

Personalmente (aquí... perspectiva propia del creador), de los Playbooks que hasta ahora han salido, ReviOS ha sido mi favorito, ya que aunque mi PC es bastante limitada, con el Playbook de ReviOS, ni siquiera se siente tanto el impacto negativo de rendimiento, aún en Windows 11, por lo que me ha gustado mucho y como muestra de admiración, he decidido basar los Playbooks de ArkanoidOS en su Playbook.

Así que, un ligero paréntesis: sabiendo ya esto, te sugiero (y también por parte de todo el equipo) que vayas y les muestres todo su apoyo, ya que, literalmente, sin ellos, nuestros Playbooks jamás hubiesen visto la luz!

Aquí están sus canales oficiales:

[!ref Página oficial de Revision](https://revi.cc/)

[!ref Repositorio de GitHub oficial que aloja su Playbook, ya verificado por Ameliorated](https://github.com/meetrevision/playbook)

A medida que obtenga más enlaces a sus canales de interacción, los agregaré aquí, como muestra de agradecimiento y enorme apoyo!

Ahora sí, volvamos al tema....

Retomando el hilo del tema, esto quiere decir que podrás ver todo el Detrás de Escenas de los Playbooks: qué cosas eliminan, qué cosas modifican, qué aspectos optimiza, qué cosas agrega, qué cosas apaga, desactiva o suspende, etc., y también podrás reportar errores con los mismos y ayudar a mejorarlos, ya que con la tecnología de Git, todo queda registrado en un historial del control de versiones para los Playbooks, así sabremos qué se modifica, y tú como usuario, si experimentaste algún error en alguna versión previa de los Playbooks, ¡podrás saber en tiempo real si fue corregido en la siguiente versión, y qué se hizo para arreglarlo!

Pero alto, creo que se nos pasa algo... ¿y qué va a pasar con las ISO precompiladas?

Te lo explicamos:

!!!warning
Las ISO precompiladas que hay lanzadas hasta ahora seguirán existiendo, y su descarga seguirá siendo disponible; sin embargo, **no poseerán el mismo nivel de soporte que los Playbooks de AME Wizard.** A pesar de que podrás seguir utilizándolas, si encuentras algún error en ellas, el tiempo que podamos tomarnos para arreglar dicho error sería considerablemente mayor respecto a los Playbooks, debido a todo el procedimiento que implicaría inspeccionar el error en las ISO precompiladas.

Resumido, si bien las ISO precompiladas seguirán existiendo, serán un método de ArkanoidOS con soporte limitado. Esto quiere decir que si deseas un soporte más completo, más detallado, más rápido, estable y demás, deberás realizar la transición de ISO precompilada a los Playbooks de AME Wizard.

¡Anímate, es rápido y sencillo!
!!!

También... ¿y qué pasa si ya tengo instalado ArkanoidOS por medio de una ISO precompilada? ¿Cómo hago para transicionarme al método del Playbook de AME Wizard?

¡Fácil como cocinar un pastel 🎂! Aquí te explicamos:

!!!
Si ya instalaste ArkanoidOS por una ISO precompilada, y deseas convertir tu instalación existente a una instalación amelioratizada (por el Playbook de AME Wizard), simplemente descarga AME Wizard Beta [desde la página oficial del equipo de Windows Ameliorated](https://ameliorated.io), luego descarga la versión más reciente del Playbook correspondiente a la edición que ya tengas instalada de ArkanoidOS [desde nuestro repositorio oficial de GitHub](https://github.com/jointhearkanoid/playbook).

Luego abre AME Wizard, arrastra el Playbook hacia su ventana, personaliza las opciones, sigue los pasos en pantalla y finalmente deja que AME Wizard haga su trabajo.

La conversión de ISO precompilada a Instalación Amelioratizada (por el Playbook de AME Wizard), dependiendo de la potencia de tu equipo, y de la velocidad de tu conexión a Internet, no debería de demorar más de 15 minutos o media hora.

Te recomendamos que, mientras el Playbook se implementa, abras una ventana del Administrador de tareas, así te mantienes en constante supervisión de las tareas que el Playbook va implementando, y así te aseguras de que no se congela en mitad del proceso.

Asimismo, te recomendamos dejar marcada la opción "Restart your PC automatically when the process finishes" (Reiniciar tu PC automáticamente cuando el proceso finalice), así te aseguras que, cuando el Playbook termine de implementarse, y tu instalación se haya convertido exitosamente, los cambios realizados se mantendrán luego del reinicio.
!!!

!!!danger
No te recomendamos que implementes los Playbooks en instalaciones de Windows que no sean Windows stock o ISO precompilada de ArkanoidOS (por ejemplo, en instalaciones dañadas o en instalaciones de otros proyectos), ya que eso puede arruinar tu instalación por los Playbooks, al armarse un desorden en las modificaciones que puede dar a lugar a posteriores errores.
!!!

Así que, con esta breve introducción, damos oficialmente la bienvenida a los Playbooks! Las ISOs quedan deprecadas, ¡larga vida a los Playbooks de AME Wizard!

¿Estás listo para experimentar la nueva experiencia ArkanoidOS?

Te detallaremos los procedimientos para hacer las instalaciones stock en la página Instalando Windows de forma oficial para el Playbook.

Así que... ISOs ahora deprecadas. ¡Larga vida a AME Wizard!

¿Estás preparado para probar el nuevo ArkanoidOS?