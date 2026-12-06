---
title: "Mis apps empiezan a tener dos interfaces"
date: 2026-10-29
draft: true
description: "Tareas, series y lecturas: cómo combino pequeñas interfaces personales con agentes, y qué me sugiere esta experiencia sobre el futuro dispositivo inteligente."
tags:
  - "LLMs"
  - "agentes"
  - "interfaces"
  - "educación"
---

Cada vez uso más ChatGPT para introducir información en pequeñas aplicaciones que he creado para mi uso personal. Son herramientas bastante sencillas: una lista de tareas pendientes, un catálogo de series, una biblioteca de lecturas. Buena parte de sus datos y de los programas que los gestionan está en mi Mac. Para acceder a las webs privadas desde el móvil uso Tailscale, y para realizar determinadas operaciones desde ChatGPT he conectado herramientas propias mediante MCP.

La última vez he usado el modo de voz de ChatGPT para añadir un ToDo. Se me ocurre algo que tengo que hacer, se lo digo al asistente y la tarea queda guardada en mi lista. Después puedo abrir la página de pendientes, verla junto a las demás y marcarla como terminada cuando corresponda.

Parece una cosa pequeña. Lo es. Pero al usarla me resulta cada vez más clara una forma de interacción que me gusta mucho: hablar o escribir cuando quiero incorporar información y utilizar una interfaz visual cuando quiero consultar, comparar o cambiar algo sencillo.

Quiero contar con cierto detalle cómo lo estoy haciendo, porque creo que estos pequeños ejemplos permiten pensar en algo bastante más amplio: qué debería ofrecernos un futuro dispositivo inteligente.

*Las imágenes de tareas, conversación y lecturas que aparecen a continuación son recreaciones con datos ficticios. La captura del catálogo de series sí es real. He omitido las direcciones de acceso a mis aplicaciones.*

## Una lista de tareas que puedo alimentar hablando

Mi aplicación de pendientes tiene muy pocas cosas. Una página con las tareas, la fecha en la que las he añadido y un número que permite identificarlas. Algunas tienen un enlace relacionado. Al pulsar una ficha puedo terminar la tarea o eliminarla.

No hay proyectos, etiquetas, prioridades ni una organización especialmente sofisticada. Para este uso me basta con una lista de recordatorios breves. Tampoco hay un formulario para añadir tareas: esa parte la hago desde el agente.

La prueba más reciente ha sido hacerlo por voz. En lugar de abrir la lista, buscar un botón y escribir, explico lo que quiero recordar en la conversación con ChatGPT. El asistente utiliza el conector de Pendientes para guardar la tarea. Cuando vuelvo a la web, aparece allí.

Podemos representar la interacción con un ejemplo inventado:

> Añade un pendiente para revisar el artículo sobre interfaces persistentes.

La tarea que quiero encontrar después es «Revisar el artículo sobre interfaces persistentes». Si he dado rodeos al hablar, no necesito conservarlos en el recordatorio. Y si hay una página relacionada, prefiero guardar un único enlace en su campo correspondiente, separado del texto.

![Recreación de una conversación por voz y de la interfaz de Pendientes, con tres tareas ficticias](voz-pendientes-demo.png)

*Recreación editorial, no transcripción de una conversación real. La lista utiliza la interfaz de la aplicación con datos de ejemplo.*

Lo interesante llega después de la conversación. La tarea sigue en la lista aunque cierre ChatGPT. No tengo que buscar el mensaje en el que la dicté ni pedir al asistente que me vuelva a enumerar todos los pendientes. Abro una pantalla que ya conozco, con una disposición estable, y veo el estado actual.

Para terminar una tarea, muchas veces es más cómodo tocarla y elegir «Terminar». Para corregir su redacción puedo volver a la conversación y decir, por ejemplo, «Cambia el texto de la tarea 3 por…». Ese 3 identifica la tarea; no significa que ahora ocupe la tercera posición de la lista. Si añado otras o elimino una anterior, conserva su número.

No estoy intentando hacer todo hablando. Si tengo delante ocho pendientes, verlos de una vez me resulta mucho más útil que escuchar una enumeración. Y si ya estoy mirando una ficha, tocarla puede ser más rápido que explicar verbalmente a cuál me refiero. La conversación y la pantalla se complementan.

## Qué ocurre entre la frase y el fichero

La aplicación está hecha con un servidor Python y una página de HTML, CSS y JavaScript. Los datos se guardan en un TSV: un fichero de texto con columnas separadas por tabuladores. En este caso son seis: identificador interno, número visible, fecha, texto, enlace y estado.

La web y el servidor MCP utilizan la misma clase de almacenamiento, `TaskStore`, para leer y modificar ese fichero. El MCP expone cinco operaciones: `consultar_tareas`, `anadir_tarea`, `editar_tarea`, `terminar_tarea` y `eliminar_tarea`. Son funciones acotadas a esta lista.

En el ejemplo anterior, los argumentos de `anadir_tarea` podrían ser estos:

```json
{
  "texto": "Revisar el artículo sobre interfaces persistentes.",
  "enlace": ""
}
```

El modelo genera una petición estructurada con esos argumentos. El programa que gestiona la conversación la tramita hacia la herramienta, el servidor valida los datos y realiza la escritura, y el resultado vuelve al asistente. La respuesta que leo debe apoyarse en ese resultado: decir «añadida» tiene sentido cuando la operación ha confirmado que se ha guardado. Este ciclo de descubrimiento, petición, ejecución y resultado es el que describe la [documentación oficial de OpenAI sobre servidores MCP](https://developers.openai.com/plugins/concepts/mcp-server).

Hay algunos detalles poco vistosos que hacen que el conjunto sea utilizable. Las escrituras comparten un bloqueo para que una acción en la web y otra desde el conector no se pisen. El contenido nuevo se prepara en un fichero temporal y después sustituye al anterior de forma atómica. Se conserva también una copia de la versión previa. La página vuelve a consultar el registro cada pocos segundos y al regresar a ella.

También hay que pensar en los fallos de conexión. Si una petición tarda y deja de responder, puede que la tarea se haya guardado aunque yo no haya recibido la confirmación. Repetirla a ciegas podría crear un duplicado. Por eso las instrucciones de la herramienta indican que se consulte primero la lista antes de repetir un alta dudosa.

El servidor no interpreta el texto de una tarea como un programa. Si apunto «enviar un correo», eso es un recordatorio, no una autorización para enviarlo. El conector de pendientes guarda datos y cambia sus estados; no abre sus enlaces ni ejecuta las acciones que describen.

Esta separación me parece importante. La parte flexible está en comprender lo que digo y convertirlo en una petición concreta. La parte que modifica el registro sigue teniendo reglas pequeñas y comprobables.

## Mi catálogo de series

Con las series tengo una combinación parecida, aunque el reparto de funciones es distinto. Mantengo un registro de las que estoy viendo, las pendientes, las terminadas y las abandonadas. A partir de ese registro se genera un catálogo web con carteles, plataformas, temporadas, puntuaciones y un historial por años.

La interfaz me sirve para explorar: mirar qué tengo pendiente en una plataforma, buscar un título o recordar qué temporadas había visto. Aquí las imágenes y la organización visual aportan mucho. No quiero conversar cada vez que necesito echar un vistazo a mis próximas series.

![Captura real de la pantalla inicial del catálogo personal de series, sin dirección de acceso](series-captura-real.png)

*Pantalla real del catálogo. La captura muestra solo el contenido de la página, sin la barra de direcciones.*

Para alimentar el registro, en cambio, resulta cómodo explicar el cambio a Codex: que he empezado una temporada, que he terminado la que estaba viendo o que quiero dejar una serie apuntada para más adelante. Si faltan el título o la temporada, hay que resolverlos antes de tocar el registro. «He terminado una serie» no contiene información suficiente para decidir cuál.

Hay diferencias que una interfaz de entrada debería respetar. La fecha en la que termino una serie no es su fecha de estreno. Haber abandonado una temporada no equivale a borrar que la empecé. Y si vuelvo a ver una serie años después, ese nuevo visionado no debe eliminar el anterior. El lenguaje natural me permite explicar estas situaciones, pero el resultado tiene que encajar en un modelo de datos que las distinga.

La fuente del catálogo es otro TSV, con una fila por anotación o visionado. Para modificarlo utilizo una herramienta de línea de comandos que permite ensayar un cambio antes de aplicarlo. El ensayo devuelve la propuesta y una huella SHA-256 del fichero de partida. Al aplicar, se exige esa misma huella: si otra operación ha cambiado el registro mientras tanto, hay que volver a leerlo y recalcular la propuesta.

Después se genera la web estática. Los metadatos complementarios se obtienen mediante scripts: las calificaciones se contrastan por identificador con el conjunto de datos de IMDb y las duraciones se calculan a partir de los episodios disponibles. Son datos con una procedencia y una fecha de consulta; una nota que aparece en la pantalla no debe confundirse con una consulta en directo a IMDb cada vez que abro la página.

En esta aplicación el conector MCP que he instalado tiene una misión concreta: publicar el catálogo y consultar el estado de esa publicación. No ofrece por sí mismo todas las operaciones para editar series. Los cambios del registro se preparan con Codex y las herramientas del proyecto; la publicación tiene su propio mecanismo.

Esta distinción se nota en una operación larga. Cuando pido publicar, la herramienta puede devolver que el trabajo está en marcha y un identificador. Después hay que consultar cómo ha terminado. «He recibido la petición» y «el catálogo ya está actualizado» son dos resultados diferentes. La publicación solo está confirmada cuando acaba su verificación.

## Correo y lecturas: varias piezas que se van conectando

Otra de mis herramientas actúa sobre el correo. Puedo pedir desde ChatGPT que se procese la bandeja de entrada de Gmail, pero el trabajo lo realizan programas locales que acceden a Apple Mail y aplican unas reglas que he definido. Hay una herramienta para iniciar el procesamiento y otra para consultar su resultado.

Por ejemplo, parte de la clasificación de boletines de Substack utiliza los artículos a los que he dado un «me gusta» para distinguir los que quiero guardar de los que pueden pasar a la lista de correo. El procesamiento está limitado a la bandeja y a los destinos previstos. El resultado del conector informa del trabajo sin devolver el contenido privado de los mensajes.

Aquí tampoco hace falta que el agente invente una clasificación desde cero cada vez. Mi petición activa un procedimiento conocido. En el puente actual, la lectura de Mail se hace mediante Apple Events, el mecanismo de automatización de macOS. Los permisos de ese proceso importan: que una lectura funcione desde un terminal no demuestra que funcione igual en un servicio que arranca en segundo plano.

Para las lecturas utilizo [Docflow](https://github.com/domingogallardo/docflow), un proyecto que llevo desarrollando desde hace tiempo. Recoge artículos web, documentos, fragmentos de podcasts, tweets y otros materiales; conserva los archivos localmente y genera una intranet desde la que puedo consultarlos.

En este flujo puedo pedir a Codex que incorpore los artículos que he apartado para guardar. Hay que identificar el enlace principal de cada mensaje, porque un boletín contiene también enlaces de seguimiento, recomendaciones y botones para cancelar la suscripción. Después se procesa la URL y se comprueba que el artículo se ha guardado correctamente. Solo entonces tiene sentido dar por resuelta esa entrada de correo.

La lectura cotidiana se hace en la interfaz de Docflow. Exploro lo guardado en `Browse`, paso un documento a `Reading` y, cuando lo termino, a `Done`. Puedo resaltar fragmentos y retomar un artículo en la posición en la que lo dejé; en un PDF, recuperar la página correspondiente.

![Recreación de la lista Reading de Docflow con tres títulos inventados y acciones para cambiar su estado](docflow-lecturas-demo.png)

*Recreación de la lista de lecturas con títulos ficticios. Los botones representan las acciones del flujo real.*

Los originales y el estado de lectura se conservan fuera del chat. Las páginas HTML son una forma de presentar ese archivo personal, y los estados y posiciones se guardan en archivos locales. Puedo cambiar cómo se ve la biblioteca sin tener que reconstruirla a partir de conversaciones antiguas.

No todas estas piezas están conectadas a ChatGPT del mismo modo. Pendientes tiene operaciones MCP para gestionar su registro; Correo expone un procedimiento acotado; Docflow se alimenta mediante sus scripts y el trabajo de Codex. Lo que se repite es la combinación: introducir o preparar información con ayuda de un agente y consultarla después en una interfaz que conserva su utilidad por sí misma.

## Dos caminos de acceso

Conviene aclarar una parte de esta arquitectura que, contada deprisa, puede resultar confusa. Cuando abro una de mis webs privadas desde el iPhone, utilizo Tailscale. Cuando ChatGPT llama a una herramienta de mis conectores, utiliza otra vía.

La web de Pendientes escucha en la dirección local del Mac. Tailscale Serve permite acceder a ella mediante HTTPS desde los dispositivos autorizados de mi red privada. Ese es el alcance de [Tailscale Serve](https://tailscale.com/docs/features/tailscale-serve): compartir el servicio dentro de la red Tailscale.

Los conectores utilizan Secure MCP Tunnel. Un cliente que se ejecuta en el Mac conecta los servidores MCP locales con el servicio de OpenAI. Así pueden utilizarse sus herramientas sin publicar directamente esos servidores en Internet, como explica la [documentación oficial del túnel MCP](https://developers.openai.com/api/docs/guides/tools-connectors-mcp).

En Pendientes, los dos caminos terminan en el mismo almacén:

```text
iPhone → web privada por Tailscale → servidor web ─┐
                                                 ├→ TaskStore → tareas.tsv
ChatGPT → túnel MCP → herramienta de Pendientes ──┘
```

Los servicios locales arrancan con `launchd`, el gestor de procesos de macOS. En mi instalación el Mac tiene que estar encendido, conectado, despierto y con la sesión iniciada. Todavía hay bastante trabajo de fontanería para que todo esto funcione con continuidad.

Y guardar los ficheros en local no significa que toda la operación de IA sea local. ChatGPT procesa en su infraestructura la conversación y la información que recibe de las herramientas. Conservar el registro en mi ordenador me da control sobre ese registro; no elimina la necesidad de decidir qué contexto comparto con el asistente.

## La interfaz también puede ser personal

Hay otra aplicación que me ayuda a pensar en esta separación: la que utilizo para consultar tráileres de estrenos. Tiene una interfaz en SwiftUI para Mac y Apple TV. El catálogo y los vídeos se preparan en el Mac; en la televisión navego por carteles y elijo qué tráiler reproducir.

El trabajo de recopilar y comprobar información sucede antes. La pantalla de la televisión muestra el catálogo preparado y reproduce el vídeo seleccionado. No necesito que un modelo de lenguaje vuelva a buscar una película cada vez que pulso un cartel.

Me parece un buen ejemplo de por qué seguimos necesitando interfaces. Para preparar información hay tareas en las que un agente resulta muy útil. Para recorrer una colección de carteles desde el sofá, el mando y una cuadrícula siguen funcionando estupendamente.

Además, puedo adaptar la herramienta a un uso muy concreto: los estrenos que me interesan, la organización que prefiero, las pantallas que utilizo. Desarrollar estas pequeñas aplicaciones con ayuda de Codex me permite probar decisiones que difícilmente justificarían crear un producto comercial.

Todo esto todavía son aplicaciones distintas, con sus servidores, sus scripts y sus pequeños problemas. Pero al usarlas voy viendo qué partes me gustaría que estuvieran resueltas de una forma común.

## Ordenadores para ampliar la mente

Esta idea conecta con una conversación que he mantenido recientemente y que he recogido en mis notas de Obsidian: la diferencia entre utilizar la IA para que haga cosas por nosotros y utilizarla para ampliar lo que podemos comprender y hacer. Las dos posibilidades tienen valor, pero no son equivalentes.

En [Augmenting Human Intellect](https://dougengelbart.org/pubs/augment-3906-Framework.html), de 1962, Douglas Engelbart planteaba el ordenador como parte de un sistema de personas, herramientas y métodos para abordar problemas complejos. El objetivo incluía comprender mejor y encontrar soluciones que antes quedaban fuera de nuestro alcance. Una interfaz podía ser una pieza de ese sistema de pensamiento.

Alan Kay y Adele Goldberg desarrollaron una ambición relacionada en [Personal Dynamic Media](https://augmentingcognition.com/assets/Kay1977.pdf), de 1977: un medio computacional personal que su propietario pudiera utilizar para explorar, aprender y expresarse. Smalltalk formaba parte de esa investigación. Me interesa especialmente la posibilidad de transformar el propio medio. Es algo que ya me atraía de Smalltalk y de HyperCard: poder pasar de usar una herramienta a modificar su comportamiento.

Mis listas están muy lejos de aquellas ambiciones. Guardar una tarea por voz me ahorra una operación; por sí solo, eso no transforma mi manera de pensar. El salto aparecería si pudiera construir representaciones que me ayudaran a descubrir relaciones, ensayar posibilidades o entender mejor un problema.

Bret Victor ha explorado precisamente ese terreno. En [Media for Thinking the Unthinkable](https://worrydream.com/MediaForThinkingTheUnthinkable/) muestra representaciones con las que observar el comportamiento de un sistema y modificar sus parámetros. Aplicado a mis ejemplos, habría una diferencia entre pedir un resumen de las opciones de un viaje y disponer de una vista donde pudiera cambiar fechas, comparar rutas y ver inmediatamente las consecuencias. Esta conexión es una interpretación mía de su trabajo, que tiene una trayectoria propia y no necesita de los actuales agentes de IA.

Andy Matuschak y Michael Nielsen amplían esta pregunta en [How Can We Develop Transformative Tools for Thought?](https://numinous.productions/ttft/): qué nuevos medios podrían transformar nuestra capacidad de aprender y pensar. En Docflow, conservar una lectura y mi posición me ayuda a continuar; una herramienta que además me ayudase a recordar, relacionar y utilizar sus ideas tendría una ambición mayor. Tener muchos artículos guardados todavía no equivale a comprenderlos.

Matuschak vuelve al problema del software personal en [Apps and programming: two accidental tyrannies](https://andymatuschak.org/tat/). Los agentes de programación pueden facilitar que más personas construyan herramientas ajustadas a sus necesidades, pero también advierte de una trampa que reconozco: producir prototipos continuamente puede convertirse en una forma de aplazar el pensamiento cuidadoso sobre el problema. La prueba de mis pequeñas apps será lo que me permitan hacer con ellas a lo largo del tiempo.

## El dispositivo inteligente que me gustaría tener

Cuando imagino un futuro dispositivo inteligente, pienso en un sistema al que pueda explicar qué información necesito y que me ayude a crear una interfaz para manejarla. Una interfaz que pueda guardar, volver a abrir y seguir utilizando al día siguiente.

Podría decirle: «Quiero una pantalla con mis tareas pendientes, las series que estoy viendo y las lecturas que he dejado a medias». El sistema prepararía una primera versión. Yo cambiaría el orden, quitaría lo que sobra y dejaría esa pantalla fijada. Más adelante podría añadir una tarea hablando, terminar otra tocándola o pedir una vista diferente de mis lecturas.

![Ilustración conceptual de un dispositivo con paneles persistentes de pendientes, series y lecturas, una mano que interactúa y una señal de voz](dispositivo-interfaces-persistentes.png)

*Ilustración creada con IA para este artículo. Representa una idea de interacción, no un producto existente.*

La persistencia es una parte esencial de esa idea. No me basta con que el asistente dibuje una pantalla bonita dentro de una respuesta. Quiero encontrarla mañana, con los datos actualizados, los mismos controles y las modificaciones que yo haya hecho. Quiero poder aprender dónde están las cosas.

En realidad habría que conservar varias cosas distintas: los datos, la definición de la interfaz y el estado de uso. Una lista puede mantener sus tareas y, aun así, perder el filtro que había elegido. Un lector puede conservar el PDF y olvidar la página por la que iba. Un panel puede seguir existiendo y mostrar una copia antigua sin avisar. La experiencia solo es continua cuando todas esas piezas encajan.

Pensemos en preparar un viaje. Podría pedir una pantalla con los trayectos, los alojamientos que estoy comparando, las reservas confirmadas y las cosas que quedan por decidir. Iría incorporando un correo de confirmación o una recomendación que me acaba de hacer un amigo. Pero cuando quiera comparar dos hoteles, me vendría bien tenerlos juntos en la pantalla, con los criterios que yo he elegido. La conversación serviría para construir y alimentar ese espacio, y la interfaz para trabajar en él.

O en un curso que estoy siguiendo. Me gustaría reunir los materiales, las notas, los ejercicios pendientes y el punto en el que dejé la última sesión. Podría pedir «añade esta explicación a las notas del tema dos» y continuar después leyendo o editando directamente. La pantalla debería conservar la relación con sus fuentes y permitir comprobar qué ha añadido el agente.

Si el curso trata sobre un sistema que puedo simular, querría ir más lejos: mover un parámetro, ver qué cambia, formular una hipótesis y comprobarla. El agente podría ayudarme a construir esa representación y a explorarla. Su utilidad se mediría también por lo que yo consiguiera entender trabajando con ella.

En casa podría tener una vista del mantenimiento: manuales, fechas, pequeñas reparaciones y recambios que necesito comprar. Una foto de una pieza podría convertirse en una nueva entrada, con una propuesta que yo revisaría. Al volver a esa pantalla meses después, tendría que poder distinguir lo comprobado de lo sugerido y encontrar el documento original.

No espero que todas estas interfaces se generen de cero cada vez. Me parece más razonable imaginar componentes fiables —listas, tablas, calendarios, lectores, reproductores— que el agente pueda combinar y adaptar. La flexibilidad estaría en decidir cómo se organizan y a qué datos se conectan. El comportamiento de un botón para guardar o terminar algo debería seguir siendo previsible.

También habría que distinguir entre cambiar una vista y actuar sobre el mundo. Reordenar una lista, añadir una nota, enviar un correo y comprar un billete tienen consecuencias distintas. El dispositivo tendría que mostrar qué va a hacer, ofrecer confirmaciones cuando correspondan y dejar un rastro comprensible de lo que ha hecho. Y permitir corregirlo o deshacerlo cuando sea posible.

Gabriel Unger y Arvind Narayanan defienden una agenda de este tipo en [Steering AI Beyond Automation](https://www.normaltech.ai/p/steering-ai-beyond-automation). Proponen investigar agentes con procesos más legibles, respuestas suficientemente rápidas para colaborar e interacción continua en la que podamos intervenir mientras se trabaja. Una interfaz persistente podría contribuir a esa colaboración: permitiría examinar las fuentes, corregir un supuesto y modificar juntos un artefacto. Conseguirlo no demostraría todavía que estamos ampliando nuestras capacidades intelectuales, pero sí nos daría un lugar donde intentarlo y comprobarlo.

## Qué podría quedar de las apps

En la nota que dio origen a este artículo aventuraba que desaparecerían las apps. Contemplando estos ejemplos, creo que conviene precisar qué podría desaparecer: quizá la obligación de entrar en una aplicación diferente para cada pequeño fragmento de nuestra vida.

Seguirían haciendo falta programas, servicios, formatos de datos, permisos y mecanismos de sincronización. También seguirían haciendo falta interfaces bien diseñadas. Lo que podría cambiar es quién decide su forma y dónde se encuentran. En vez de adaptarme siempre a la estructura cerrada de una app, podría componer espacios personales a partir de capacidades de distintos servicios.

Eso abre otra pregunta: quién controla esos espacios. Si mis interfaces dependen de un asistente, ¿puedo conservarlas cuando cambio de proveedor? ¿Puedo exportar los datos y entender su estructura? ¿Puedo seguir usando una lista o leer un documento cuando el modelo no está disponible? ¿Sé qué parte de mi contexto necesita cada operación?

Me interesa que el agente tenga acceso al contexto suficiente para ayudarme, pero ese contexto tiene que poder revisarse, corregirse y limitarse. Y me interesa que tenga acceso a Internet para buscar información, conservando la diferencia entre lo que yo he registrado, lo que ha encontrado y lo que propone a partir de ello.

Mis pequeñas aplicaciones actuales son una aproximación bastante artesanal a todo esto. El agente me ayuda a construirlas y a introducir información; las pantallas me permiten volver a ella sin reconstruir una conversación. Los datos tienen una vida que continúa cuando termino de hablar.

Quizá el dispositivo inteligente que acabe usando se parezca mucho al móvil, a una tableta o al ordenador que ya tengo. La novedad que espero está en poder decirle qué necesito, dar forma a una interfaz propia y dejarla ahí, funcionando. Hablar con él cuando tenga algo que añadir y encontrar después un lugar estable donde verlo, tocarlo y seguir trabajando.
