---
title: "Lo que queda cuando cierro el chat"
date: 2026-10-29
draft: true
description: "Mis pequeñas aplicaciones personales combinan conversación y pantallas persistentes. Una experiencia cotidiana que me hace pensar en cómo debería ser un dispositivo inteligente."
tags:
  - "LLMs"
  - "agentes"
  - "interfaces"
  - "educación"
---

La última tarea que he añadido a mi lista de pendientes la he dictado usando el modo de voz de ChatGPT. He explicado lo que quería recordar y el asistente la ha guardado mediante un conector. Después he abierto mi aplicación de tareas y estaba allí.

La operación es sencilla. Lo que más me interesa sucede después: puedo cerrar ChatGPT. La tarea tiene un lugar fuera de la conversación, junto a las demás, donde volveré a encontrarla y podré marcarla como terminada.

Estoy usando esta combinación en varias herramientas personales: hablar o escribir para incorporar información y utilizar una pantalla para consultarla y actuar sobre ella. Cada vez me gusta más. Quiero contar cómo funciona, porque creo que permite imaginar un dispositivo inteligente bastante distinto de un asistente al que hay que pedírselo todo.

## Lo que le digo al agente

Mi aplicación de pendientes tiene pocas cosas: recordatorios breves, la fecha en que los he añadido y un número que permite identificarlos. Algunas tareas tienen un enlace relacionado. Puedo terminar una tarea o eliminarla pulsando su ficha. Para añadirla o corregir su redacción utilizo el agente.

Un ejemplo inventado de la interacción por voz sería este:

> Añade un pendiente para revisar el artículo sobre interfaces persistentes.

Lo que quiero encontrar después es «Revisar el artículo sobre interfaces persistentes». Si he dado rodeos al hablar, no necesito conservarlos. Si hay una página relacionada, prefiero guardar un único enlace en su campo correspondiente, separado del texto.

![Recreación de una conversación por voz y de Pendientes con tareas ficticias](voz-pendientes-demo.png)

*Conversación recreada e interfaz con tareas ficticias. También se han simulado las lecturas que aparecen más adelante. La captura de Series sí es real; se omiten las direcciones de acceso a las aplicaciones.*

El conector de Pendientes ofrece cinco operaciones: consultar, añadir, editar, terminar y eliminar tareas. Para guardar el ejemplo, el modelo genera una petición estructurada a `anadir_tarea` con el texto del recordatorio. El programa que gestiona la conversación tramita esa petición; el servidor valida y guarda los datos, y devuelve el resultado. Es el ciclo que describe la [documentación de OpenAI sobre MCP](https://developers.openai.com/plugins/concepts/mcp-server).

También puedo decir «Cambia el texto de la tarea 3 por…». Ese número identifica siempre la misma tarea, aunque se mueva en la lista. Si la conexión falla durante un alta, hay que consultar antes de repetirla: puede haberse guardado sin que haya recibido la confirmación.

Con las series explico a Codex cambios algo más elaborados: he empezado una temporada, terminado la que estaba viendo o decidido apuntar otra para más adelante. Aquí importa entender qué registro cambia. La fecha en que termino una serie es distinta de su estreno; abandonarla no debe borrar que la empecé; volver a verla años después debe conservar el visionado anterior.

El agente me permite explicar esos matices, pero las herramientas tienen que traducirlos a operaciones precisas. Si faltan el título o la temporada, hay que resolverlos antes de escribir. El conector MCP de Series tiene, además, una función limitada: publicar el catálogo y consultar el resultado. La edición se hace con Codex y las herramientas del proyecto.

En el correo delego otro tipo de trabajo. Desde ChatGPT puedo pedir que se procese la bandeja de entrada de Gmail. Programas locales acceden a Apple Mail mediante Apple Events y aplican unas reglas definidas. Por ejemplo, parte de la clasificación de boletines de Substack utiliza los artículos a los que he dado un «me gusta» para distinguir los que quiero guardar.

La petición activa un procedimiento conocido. El conector permite iniciarlo y consultar cómo ha terminado, sin devolver el contenido privado de los mensajes. No necesito explicar cada movimiento de correo en cada ejecución.

## Lo que hago con las pantallas

Una vez introducida la información, muchas operaciones resultan más cómodas en una interfaz. Si tengo ocho pendientes delante, puedo recorrerlos a mi ritmo. Para terminar uno que ya estoy mirando, tocar su ficha es más directo que explicar verbalmente a cuál me refiero.

El catálogo de series es un ejemplo todavía más claro. Muestra las pendientes y las que estoy viendo, organizadas por plataforma, además del historial por años. Puedo recorrer carteles, buscar un título y recordar qué temporadas había visto. No quiero mantener una conversación cada vez que necesito echar un vistazo a mis próximas series.

Al escuchar una enumeración tengo que retener lo anterior mientras llega lo siguiente. Con los carteles delante puedo detenerme en uno, mirar otro y volver al primero. La pantalla sostiene una parte de esa comparación y me permite cambiar de criterio sobre la marcha. Incluso puedo descubrir qué quería preguntar mientras la recorro. Esta es una función de las interfaces que me gustaría conservar cuando el asistente sea capaz de hacer muchas más cosas.

![Captura real del catálogo personal de series sin dirección de acceso](series-captura-real.png)

*Interfaz real del catálogo, capturada desde su copia local y sin barra de direcciones.*

Para las lecturas utilizo [Docflow](https://github.com/domingogallardo/docflow), un proyecto que recoge artículos, documentos, fragmentos de podcasts, tweets y otros materiales. Guarda los archivos localmente y genera una intranet para consultarlos. Puedo explorar `Browse`, pasar un documento a `Reading` y, al terminarlo, a `Done`. También resaltar fragmentos y recuperar la posición de un artículo o la página de un PDF.

Un artículo largo puede acompañarme durante varios días. Recordar dónde lo dejé forma parte de la herramienta. El agente puede ayudar a preparar esa biblioteca, pero necesito seguir leyendo cuando ya ha terminado su trabajo.

![Recreación de la lista Reading de Docflow con títulos ficticios](docflow-lecturas-demo.png)

*Recreación del flujo de lecturas con títulos inventados.*

Correo y Docflow se conectan mediante otro procedimiento: puedo pedir a Codex que incorpore los artículos que he apartado para guardar. Hay que identificar la URL principal de cada mensaje entre enlaces de seguimiento, recomendaciones y botones de suscripción. Después se procesa y se comprueba que el artículo se ha guardado antes de dar por resuelta la entrada de correo.

Otra aplicación personal me sirve para consultar tráileres. Tiene una interfaz en SwiftUI para Mac y Apple TV. El catálogo y los vídeos se preparan en el Mac; desde el sofá recorro los carteles y elijo un tráiler con el mando. La recogida de información y su uso suceden en momentos distintos y tienen necesidades distintas.

Estas pantallas me permiten conservar el contexto sin tener que explicarlo de nuevo. Veo qué hay, qué queda por hacer y dónde estaba trabajando. Algunas acciones se resuelven con un toque; otras merecen volver a la conversación.

## Dónde queda lo que hemos hecho

Lo que une ambas formas de interacción es el estado que comparten. En Pendientes hay un servidor Python, una página de HTML, CSS y JavaScript y un TSV: un fichero de texto con columnas separadas por tabuladores. Guarda el identificador, el número visible, la fecha, el texto, el enlace y el estado.

La web y el servidor MCP utilizan la misma clase de almacenamiento, `TaskStore`. Las escrituras comparten un bloqueo, sustituyen el fichero de forma atómica y conservan una copia anterior. La página consulta los datos periódicamente y al regresar a ella. Una modificación desde el conector aparece así en la misma lista que utilizo con el dedo.

Las series también parten de un TSV. Su herramienta de edición permite ensayar un cambio y obtener una huella SHA-256 del fichero de partida. Al aplicarlo exige esa misma huella; si otro proceso ha cambiado el registro, hay que recalcular la propuesta. Después se genera la web estática y se completa con metadatos contrastados por identificador, como las calificaciones de IMDb.

El registro personal y esos metadatos tienen significados distintos. Que una plataforma anuncie una temporada no significa que yo la haya empezado. Mi fecha de visionado procede de lo que he contado; la puntuación de IMDb tiene su propia fecha de consulta. Abrir el catálogo no la actualiza. El agente puede ayudar a reunir información de varias fuentes, pero tiene que conservar esas diferencias. Si las mezcla, produce una historia convincente a costa de estropear el registro.

Hay dos caminos de acceso. Para abrir una web privada desde el iPhone uso Tailscale; [Tailscale Serve](https://tailscale.com/docs/features/tailscale-serve) ofrece HTTPS dentro de mi red autorizada. Los conectores utilizan [Secure MCP Tunnel](https://developers.openai.com/api/docs/guides/tools-connectors-mcp): un cliente en el Mac conecta los servidores MCP locales con OpenAI sin publicarlos directamente en Internet.

Los servicios arrancan con `launchd`, el gestor de procesos de macOS. En mi instalación el Mac debe estar encendido, conectado, despierto y con la sesión iniciada. Y conservar los registros localmente no significa ejecutar toda la IA en local: ChatGPT procesa en su infraestructura la conversación y los resultados que recibe de las herramientas.

Nada de esto convierte una frase en una autorización general. Apuntar «enviar un correo» en Pendientes guarda un recordatorio; no lo envía. Tampoco aceptar una petición de publicación demuestra que haya terminado. La confirmación tiene que proceder del resultado de la operación.

## Un ordenador que se deja cambiar

Hay otra parte de esta experiencia que me interesa: puedo modificar las propias herramientas. Si necesito otra forma de ordenar las series o de organizar mis lecturas, puedo trabajar con Codex para construirla. Las aplicaciones se van adaptando a mi uso, aunque siga habiendo que revisar el código y mantenerlas.

Esto conecta con una conversación que he recogido en Obsidian sobre los ordenadores como medios para ampliar nuestras capacidades. Douglas Engelbart planteaba en [Augmenting Human Intellect](https://dougengelbart.org/pubs/augment-3906-Framework.html), de 1962, un sistema de personas, herramientas y métodos para comprender y resolver problemas complejos. Alan Kay y Adele Goldberg desarrollaron en [Personal Dynamic Media](https://augmentingcognition.com/assets/Kay1977.pdf), de 1977, la idea de un medio computacional que su propietario pudiera utilizar para explorar, aprender y expresarse.

De Smalltalk y de HyperCard ya me atraía esa proximidad entre utilizar el ordenador y transformar su comportamiento. Crear una herramienta propia podía formar parte del trabajo que estabas haciendo, en vez de exigir que encajaras siempre en las opciones de una aplicación cerrada.

Los agentes de programación vuelven a abrir esa posibilidad, pero abaratar la creación de software no resuelve todo. Andy Matuschak lo examina en [Apps and programming: two accidental tyrannies](https://andymatuschak.org/tat/), y advierte de una trampa que reconozco: producir prototipos continuamente puede servir para aplazar el pensamiento cuidadoso sobre el problema.

Mis listas me ahorran operaciones y me ayudan a organizarme. Para acercarse a aquella ambición tendrían que permitir algo más: hacer visibles relaciones, explorar alternativas o entender cosas que antes me costaba entender. La cantidad de aplicaciones que consigo crear dice poco sobre eso.

## El dispositivo que me gustaría usar

Imagino un dispositivo al que pueda explicar qué necesito y que me ayude a construir el lugar donde voy a trabajar con esa información. Podría pedirle: «Quiero una pantalla con mis tareas pendientes, las series que estoy viendo y las lecturas que he dejado a medias». Revisaría la propuesta, cambiaría el orden y dejaría esa pantalla fijada.

![Ilustración de un dispositivo con interfaces persistentes de tareas, series y lecturas](dispositivo-interfaces-persistentes.png)

*Ilustración conceptual creada con IA. No representa un producto existente.*

Quiero encontrarla mañana con los mismos controles, mis modificaciones y los datos actualizados. Para eso hay que conservar varias cosas: los datos, la definición de la interfaz y el estado de uso. Un lector que conserva el PDF pero olvida la página ha perdido parte de la experiencia. Un panel que sigue existiendo pero muestra datos antiguos sin avisar también.

Pensemos en preparar un viaje. Reuniría trayectos, alojamientos, reservas confirmadas y decisiones pendientes. Podría incorporar un correo hablando y después comparar dos hoteles juntos. Si cambio las fechas, querría ver qué opciones siguen encajando y qué información necesita comprobarse otra vez. El agente me ayudaría a construir y mantener ese espacio; yo podría explorar alternativas dentro de él.

Me interesa especialmente poder dejar ese problema a medias. Hoy comparo dos alojamientos, descarto uno y anoto por qué; mañana retomo la decisión sin empezar de nuevo. El espacio debería conservar también lo provisional: preguntas abiertas, una reserva pendiente de confirmar, un precio que necesita revisión. La persistencia no consiste solo en guardar la conclusión. También permite dejar a la vista el trabajo que todavía no sé terminar.

Bret Victor muestra en [Media for Thinking the Unthinkable](https://worrydream.com/MediaForThinkingTheUnthinkable/) cómo las representaciones interactivas permiten observar y modificar el comportamiento de un sistema. Relaciono esos experimentos con este ejemplo: una interfaz que responde a mis cambios puede ayudarme a pensar de otra manera que una respuesta escrita.

En un curso podría ir más lejos. Además de reunir materiales y ejercicios, pediría ayuda para construir una simulación, mover parámetros y comprobar una hipótesis. Aquí tendría sentido la pregunta de Andy Matuschak y Michael Nielsen en [How Can We Develop Transformative Tools for Thought?](https://numinous.productions/ttft/): qué nuevos medios pueden transformar nuestra capacidad de aprender. Guardar lecturas es útil; comprender y utilizar sus ideas exige algo más.

Si estoy estudiando un algoritmo de ordenación, por ejemplo, podría disponer de una representación de sus pasos y cambiar los datos de entrada. Probaría con una lista ya ordenada, otra invertida o muchos valores repetidos. Después intentaría explicar las diferencias observadas. El agente podría ayudar a construir el experimento o señalar algo que he pasado por alto. El aprendizaje estaría en lo que voy comprendiendo al manipularlo, no en la mera existencia de la simulación.

No espero que cada pantalla se genere desde cero. Imagino componentes fiables —listas, tablas, calendarios, lectores— que el agente pueda combinar. También poder ajustar el diseño sin perder los datos y recuperar una versión anterior si el cambio no funciona. Una herramienta que voy aprendiendo a usar necesita cierta estabilidad para seguir siendo mi herramienta.

Gabriel Unger y Arvind Narayanan proponen en [Steering AI Beyond Automation](https://www.normaltech.ai/p/steering-ai-beyond-automation) investigar agentes con procesos legibles e interacción continua, en la que podamos intervenir mientras trabajan. Estas interfaces podrían ofrecer un lugar para examinar fuentes, corregir supuestos y modificar juntos un artefacto. Habría que comprobar después si esa colaboración nos ayuda a aprender y decidir mejor.

Tendría que poder entrar en el proceso cuando mi criterio importe, sin revisar cada operación mecánica. Al comparar hoteles, quizá quiera cambiar lo que entiendo por «bien situado». En la simulación, quizá descubra que mi pregunta estaba mal formulada. El sistema debería admitir esos cambios mientras trabajamos y conservar lo que sigue siendo útil.

En la nota que originó este artículo aventuraba que desaparecerían las apps. Quizá cambie la obligación de entrar en una diferente para cada fragmento de nuestra vida. Seguirán haciendo falta programas, servicios y permisos, pero podríamos componer espacios personales a partir de sus capacidades.

Me gustaría conservar esos espacios si cambio de proveedor, exportar sus datos y compartir una parte sin entregar toda mi información. También seguir leyendo o consultando una lista cuando el modelo no esté disponible. El acceso del agente a mi contexto y a Internet tendría que mantener visible qué he registrado yo, qué ha encontrado y qué propone.

Puede que ese dispositivo se parezca mucho al móvil o al ordenador que ya tengo. Lo que espero de él es poder explicar lo que necesito, darle una forma que me resulte útil y dejarla ahí. Añadir algo hablando y volver después a un lugar que conserva el hilo de lo que estaba haciendo.
