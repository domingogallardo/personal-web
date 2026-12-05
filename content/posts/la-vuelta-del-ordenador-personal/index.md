---
title: "La vuelta del ordenador personal"
date: 2026-12-05
draft: false
tags:
  - "LLMs"
  - "newsletter"
  - "educación"
params:
  illustrated_article: true
---

> La IA nos acerca a la visión original del ordenador personal: una herramienta que adaptamos a nuestras necesidades. Hoy podemos crear aplicaciones y sacar partido a nuestros datos sin saber programar.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/ilustracion-crear-app-de-gastos-con-codex.png" alt="Ilustración sobre la creación de una aplicación de gastos con Codex" width="602" >}}

La llegada de agentes de IA como Codex o Claude Code, capaces de construir aplicaciones completas, nos permite convertir nuestras ideas en programas reales sin necesidad de escribir código. La programación no desaparece ni pierde su valor, pero ha dejado de ser una barrera de entrada. Millones de personas van a poder transformar sus ordenadores en verdaderas herramientas personales.

Para entender el alcance de esta idea, nada mejor que llevarla a la práctica. Vamos a crear una pequeña aplicación adaptada a una necesidad cotidiana: registrar nuestros gastos. Utilizaremos Codex para construirla, Tailscale para acceder a ella desde el móvil y descubriremos cómo trabajar con los datos que guarda en nuestro ordenador.

La aplicación de gastos es solo un ejemplo. Puedes aplicar esta misma idea a tus propias necesidades, desde llevar un registro de tus lecturas o planificar las comidas de la semana hasta organizar una colección de fotografías o hacer un seguimiento de tus proyectos personales. Las posibilidades están cada vez menos limitadas por la tecnología y más por tu imaginación.

Te invito a seguir los pasos de este artículo y, después, a pensar en alguna pequeña necesidad de tu vida cotidiana para la que te gustaría tener una aplicación.

## 1. Recuperar el ordenador personal

Cuando Apple empezó a vender el Apple II, en 1977, todavía había que explicar para qué podía servir un ordenador personal[^1]. Sus anuncios proponían utilizarlo para crear videojuegos, enseñar matemáticas a los niños o gestionar los gastos y las recetas familiares.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/anuncio-apple-ii-revista-byte-1977.png" alt="Anuncio del Apple II en la revista BYTE, 1977" caption="Anuncio del Apple II en la revista BYTE, 1977. Citado en [*The Useful Personal Computer*](https://technicshistory.com/2025/11/02/the-useful-personal-computer/)." >}}

Steve Jobs utilizó la metáfora de «la bicicleta para la mente» para explicar cómo el ordenador podía amplificar nuestras capacidades intelectuales, del mismo modo que una bicicleta multiplica nuestra eficiencia para desplazarnos.

Esta idea resonó en mí desde la primera vez que la oí. En los años ochenta, con poco más de veinte años, daba clases de BASIC a chavales de octavo de EGB para pagarme mi primer Spectrum. Entonces empecé a pensar que la programación podía convertirse en esa bicicleta: aprender a «ordenar la mente» y construir nuestras propias herramientas. Después conocí Smalltalk, leí a Alan Kay y _Mindstorms_, de Seymour Papert. Todos ponían la programación en el centro.

Han pasado muchos años y hemos revisitado esas ideas una y otra vez: Logo, el pensamiento computacional o la educación STEM. Pero no hemos conseguido que programar se convierta en una actividad cotidiana para la mayoría de las personas.

Pero ahora con la IA podemos recuperar parte de aquel sueño: hacer del ordenador una herramienta que adaptamos a nuestras necesidades, aunque no sepamos programar. Aprender a programar sigue teniendo un enorme valor educativo, pero ya no es imprescindible para crear nuestras propias herramientas. [Maggie Appleton](https://maggieappleton.com/home-cooked-software) habla de una nueva era del _software casero_, pequeñas aplicaciones creadas para resolver necesidades personales. Y [Avery Pennarun](https://tailscale.com/blog/100x-more-programmers), cofundador de Tailscale, aventura que la IA podría multiplicar por cien el número de personas capaces de crear programas.

Veamos cómo podemos llevar estas ideas a la práctica.

## 2. Construir nuestra aplicación con Codex

Vamos a crear una aplicación muy sencilla con la que podremos anotar nuestros gastos personales. Queremos que sea lo suficientemente simple como para examinar sus elementos básicos sin perdernos en detalles.

Podríamos usar otros asistentes, como Claude Code o Cursor. Para este ejemplo he elegido Codex, que es el que uso habitualmente. Las capturas son de un Mac. En Windows o Linux cambian algunos pasos, pero la idea es la misma.

### Preparar el proyecto

Lo primero es instalar la aplicación de escritorio de ChatGPT e iniciar sesión con nuestra cuenta. Podemos empezar con el plan gratuito, aunque estaremos más limitados que si tenemos un plan de pago. Los límites de uso de Codex [dependen del plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan).

En la aplicación de ChatGPT seleccionamos Codex en el desplegable. En el escritorio del Mac creamos una carpeta llamada `Mis apps` y, dentro de ella, otra llamada `Mis gastos`.

Creamos en Codex un proyecto llamado `Mis gastos` y elegimos esa carpeta como lugar de trabajo. Allí podremos encontrar el código, los datos y las instrucciones de la aplicación.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/codex-proyecto-mis-gastos.png" alt="Proyecto Mis gastos en Codex" width="650" caption="El proyecto Mis gastos en Codex, listo para recibir la primera instrucción." >}}

La forma de trabajar de Codex es similar a la de ChatGPT: tenemos un chat en el que le damos instrucciones al modelo y conversamos con él[^2]. Debemos elegir el modelo con el que vamos a trabajar, utilizando un selector en la parte inferior del chat. Para una aplicación sencilla como la que vamos a hacer es más que suficiente GPT-6.2 Sol Medium.

Por último, como Codex va a trabajar directamente con nuestro ordenador, creando ficheros y ejecutando comandos, debemos definir un nivel de autorización. En la imagen se ve el modo `Aprobar automáticamente`, en el que Codex nos pide autorización para las acciones que requieren una aprobación adicional. El modo más permisivo es `Acceso completo`, en el que le damos amplios permisos para acceder a los ficheros, conectarse a Internet y ejecutar comandos. Y el más restrictivo es `Solicitar aprobación`, en el que nos pedirá permiso con mayor frecuencia.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/codex-modos-de-aprobacion.png" alt="Modos de aprobación de Codex" width="388" caption="El menú de permisos de Codex, con «Aprobar automáticamente» seleccionado." >}}

Queremos registrar nuestros gastos y guardarlos en un fichero de texto que podamos consultar después. Se lo pedimos a Codex con estas palabras.

```text
Crea una aplicación web sencilla que me sirva para registrar mis gastos personales. Guarda los datos en un fichero de texto para que pueda trabajar con ellos y analizarlos.
```

Dejamos libertad a Codex para que decida el lenguaje de programación, el formato del fichero de texto, la forma de la interfaz de usuario, etc. Después podremos examinar los resultados e ir cambiando la interfaz o la organización de los ficheros.

Durante las pruebas puede ser que tome el control del ordenador para comprobar el aspecto de la aplicación. Podemos verlo en una pequeña ventana que aparece en la parte superior del chat.

Después de un rato pensando, escribiendo el código y probándolo, nos explicará el resultado.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/codex-creacion-de-mis-gastos.png" alt="Creación de Mis gastos en Codex" caption="Codex explica qué ha creado y cómo abrir Mis gastos en el Mac." >}}

Codex guarda el programa en la carpeta del proyecto y nos indica cómo abrirlo. En esta primera versión, el lanzador abre una ventana de Terminal donde se ejecuta el servidor. Cuando abrimos la aplicación en el navegador, vemos en esa ventana las peticiones que recibe.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/mis-gastos-servidor-en-terminal.png" alt="Servidor de Mis gastos en el terminal" width="537" caption="La ventana de Terminal muestra la dirección local donde podemos abrir Mis gastos." >}}

Abrimos en el navegador la dirección que nos indica Codex y ya podemos ver la primera versión de nuestra aplicación.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/mis-gastos-primera-version-en-safari.png" alt="Primera versión de Mis gastos en Safari" caption="La primera versión de Mis gastos abierta en Safari." >}}

En esta primera versión podemos detener el servidor pulsando `Ctrl+C` en su ventana de Terminal. Si recargamos entonces la página, el navegador nos avisará de que no puede conectarse.

Para volver a abrir la aplicación, basta con hacer doble clic en el lanzador desde el Finder. También podemos examinar allí los ficheros, incluso con Codex cerrado.

### Mejorar la aplicación

La primera versión nos sirve para probar la idea. Al usarla un rato vemos qué nos sobra y qué echamos de menos. Vamos a hacer que la página empiece directamente con el resumen del mes. Para ello, le pedimos a Codex que quite la cabecera «Mis gastos» y el botón para descargar el CSV. Si queremos abrir `gastos.csv`, ya lo tenemos en la carpeta del proyecto.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/codex-retira-cabecera-y-descarga-csv.png" alt="Solicitud a Codex para quitar la cabecera y la descarga del CSV" width="742" caption="Le pedimos a Codex que quite la cabecera y el botón de descarga del CSV." >}}

También le pedimos que destaque el nombre del mes encima del total. Así podemos ver de un vistazo a qué mes corresponde la cifra cuando cambiamos de periodo. Cada vez que hagamos un cambio podemos recargar la página y comprobar cómo queda. Si Codex nos indica que hay que reiniciar la aplicación, la paramos en el terminal y la volvemos a abrir.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/codex-destaca-el-mes-del-resumen.png" alt="Solicitud a Codex para destacar el mes del resumen" caption="Le pedimos que destaque el mes al que corresponde el total." >}}

Para probar que todo funciona, rellenamos el concepto, la categoría, la fecha y el importe de un par de gastos. Al guardarlos aparecen en el historial y se suman al total del mes.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/mis-gastos-resumen-mensual-e-historial.png" alt="Resumen mensual e historial de Mis gastos" width="580" caption="El resumen muestra el total del mes y el historial recoge cada gasto por separado." >}}

Ya podemos anotar nuestros gastos desde el navegador del ordenador. Ahora vamos a abrir esa misma aplicación desde el móvil.

## 3. Llevar nuestra aplicación al móvil

Hasta ahora hemos abierto la aplicación en el navegador del Mac con una dirección que empieza por `127.0.0.1`. Ese número significa «este mismo dispositivo». Si lo escribimos en el iPhone, Safari buscará la aplicación en el teléfono. Queremos que la busque en el Mac, incluso cuando estemos fuera de casa.

Para eso vamos a usar Tailscale. Instalamos la aplicación [en el Mac](https://tailscale.com/docs/install/mac) y [en el iPhone](https://tailscale.com/docs/install/ios) e iniciamos sesión con la misma cuenta en los dos. En el iPhone aceptamos la configuración de la VPN cuando nos la pida y comprobamos que Tailscale está conectado. Con esto tenemos los dos dispositivos en una red privada que funciona también cuando el teléfono está usando datos móviles.

Para abrir la aplicación en Safari usaremos Serve, una función incluida en Tailscale. Serve recibe la petición del iPhone a través de nuestra red privada y la dirige a la aplicación que se ejecuta en el Mac.

Abrimos otro chat de Codex[^3] dentro del proyecto `Mis gastos` y le pedimos que deje preparado el acceso.

```text
Quiero usar Mis gastos desde el iPhone con Tailscale Serve y seguir usándola en local desde el Mac. Configura Serve en segundo plano. Haz que Tailscale y Mis gastos arranquen al iniciar sesión y que macOS relance la aplicación si el servidor se cierra. Adapta la aplicación si hace falta. Comprueba el acceso local y dame la dirección HTTPS privada para probarla en Safari desde el iPhone.
```

Codex comprueba en qué puerto escucha la aplicación y configura [Tailscale Serve](https://tailscale.com/docs/reference/tailscale-cli/serve). Si hace falta algún paso adicional, nos indica qué hacer. Al terminar nos da la dirección HTTPS que corresponde a nuestro Mac.

Para probar el acceso desde fuera de casa, desactivamos la wifi del iPhone, dejamos conectados los datos móviles y Tailscale y abrimos el enlace en Safari. Anotamos un gasto de prueba, por ejemplo, un libro de 15,40 € en la categoría `Compras`.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/mis-gastos-formulario-en-iphone.png" alt="Formulario de Mis gastos abierto en Safari en el iPhone con datos móviles" class="portrait" caption="Antes de guardar el gasto de prueba, el formulario muestra «Libro», la categoría «Compras» y el importe de 15,40 €. El iPhone está conectado por 5G." >}}

Al volver al Mac, recargamos la página o abrimos `gastos.csv` para comprobar que el libro está ahí. Lo hemos anotado desde el teléfono y ha quedado guardado en el Mac.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/mis-gastos-libro-en-el-csv.png" alt="El libro en el fichero de gastos" width="615" caption="El libro de 15,40 € aparece en el fichero `gastos.csv` del Mac." >}}

Para usar Mis gastos desde el móvil, el Mac debe estar encendido y despierto, con la sesión iniciada y Tailscale conectado. Podemos cerrar Terminal. Serve funciona en segundo plano y el [agente de inicio de macOS](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/CreatingLaunchdJobs.html) (`LaunchAgent`) se encarga de arrancar la aplicación al iniciar sesión y de relanzarla si se cierra.

## 4. Nuestros datos están en el ordenador

Hasta ahora hemos utilizado el navegador para interactuar con la aplicación. Pero también podemos examinar directamente los ficheros que ha creado Codex, desde el propio Codex o desde el Finder.

Volvamos a la carpeta `Mis gastos`. Ahí encontramos `gastos.csv`, con una fila por gasto, y `categorias.txt`, con una categoría por línea. El primero contiene lo que hemos anotado, incluido el libro que acabamos de registrar desde el móvil. El segundo es la lista que la aplicación lee para llenar el desplegable del formulario.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/mis-gastos-archivos-en-finder.png" alt="Archivos de Mis gastos en el Finder" width="501" caption="En el Finder podemos ver los ficheros donde Mis gastos guarda los gastos y las categorías." >}}

Si en Codex pulsamos en un enlace a un fichero, se abre un panel a la derecha del chat en el que podemos examinarlo y editarlo. Desde el Finder podemos pulsar con el botón derecho sobre el fichero y abrirlo con TextEdit o, si se trata de un CSV, con Numbers o Excel.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/gastos-csv-abierto-en-codex.png" alt="Archivo gastos.csv abierto en Codex" width="498" caption="Codex nos muestra el contenido de `gastos.csv`, con una fila por gasto." >}}

Podemos hacer una prueba sencilla. Abrimos `gastos.csv` en TextEdit, anotamos otro gasto desde la aplicación y volvemos a abrir el fichero. Al final veremos una fila nueva con los datos que acabamos de introducir.

Vamos ahora a añadir una categoría. Abrimos `categorias.txt` con TextEdit como fichero de texto plano, escribimos «Mascotas» en una línea nueva y guardamos. Si recargamos la página, ya podemos elegir «Mascotas» al anotar un gasto. Si cambiamos el nombre de una categoría, los gastos anteriores conservan la que tenían cuando los guardamos. Podemos corregirlos desde el historial si queremos que aparezcan bajo el nuevo nombre.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/mis-gastos-categoria-mascotas.png" alt="La categoría Mascotas en categorias.txt y en el desplegable de Mis gastos" width="334" caption="Al añadir «Mascotas» a `categorias.txt`, la categoría aparece en el formulario." >}}

Tener los datos en un fichero de texto tiene otras ventajas. Si queremos una copia de seguridad de lo que hemos anotado, basta con copiar `gastos.csv`. Y si queremos averiguar cuánto hemos gastado en cada categoría, podemos abrir una copia del fichero en una hoja de cálculo.

## 5. Analizar nuestros gastos

### Hacer un gráfico con Numbers

Vamos a probarlo con Numbers. En el Finder hacemos una copia de `gastos.csv` y la arrastramos al icono de Numbers. Deberíamos ver la fecha, el concepto, la categoría y el importe en columnas distintas, además de la columna `id` que usa la aplicación para identificar cada gasto. Si Numbers coloca toda la fila en una sola columna, seleccionamos la tabla, abrimos los ajustes de importación en la barra lateral de formato y elegimos el punto y coma como separador. Antes de seguir, comprobamos que un importe como 1,50 se haya leído como número. [Importar un fichero de texto en Numbers](https://support.apple.com/es-us/guide/numbers/tan9f3c54bdc/mac).

Ya podemos hacer un gráfico que responda a una pregunta concreta: ¿en qué categorías se nos ha ido más dinero? Seleccionamos la tabla y creamos una tabla dinámica con `categoria` en las filas y la suma de `importe_eur` en los valores. Seleccionamos las categorías y sus subtotales, dejando fuera el total general, y creamos un gráfico de barras. Si hemos introducido solo dos o tres gastos de prueba, podemos añadir alguno más en distintas categorías y volver a importar una copia del fichero. [Crear una tabla dinámica en Numbers](https://support.apple.com/es-us/guide/numbers/tan7f62056cf/mac) · [Crear un gráfico de barras](https://support.apple.com/es-lamr/guide/numbers/tan727160fa/mac).

{{< figure src="/posts/la-vuelta-del-ordenador-personal/mis-gastos-grafico-por-categoria.png" alt="Gastos por categoría con datos de prueba" width="334" caption="El gráfico de Numbers permite comparar cuánto hemos gastado en cada categoría." >}}

### Pedir un informe a Codex

También podemos volver a Codex para hacerle preguntas sobre el mismo fichero. Por ejemplo, si ya llevamos varios meses anotando gastos, podemos abrir otro chat en el proyecto y pedirle un informe:

```text
Lee gastos.csv y compara los gastos de los dos últimos meses completos.
Dime en qué categorías ha cambiado más el gasto y prepara un gráfico.
Guarda el informe por separado y deja gastos.csv y la aplicación tal como están.
```

Si queremos comprobar las cifras del informe, podemos filtrar por las mismas fechas en Numbers y comparar los totales.

En el móvil seguimos teniendo un formulario sencillo para apuntar un gasto. Para el análisis usamos el fichero que ese formulario va llenando, sin necesidad de añadir nuevas funcionalidades a la aplicación.

## 6. Volver al ordenador personal

Empezamos pidiendo una aplicación para anotar gastos. Ahora podemos apuntar la compra de un libro desde el móvil, encontrarlo en un fichero de nuestro ordenador y usarlo para hacer un gráfico junto con todo lo que hemos gastado ese mes. Después de construir la aplicación, podemos cerrar Codex y seguir utilizándola. Volveremos a abrirlo cuando queramos cambiar algo o hacerles una pregunta nueva a los datos.

Quizá esa sea una forma de recuperar la idea de la bicicleta para la mente. Es posible que esa visión no se haya llegado a materializar del todo porque el ordenador ha estado limitado por el software de los demás. Hemos utilizado aplicaciones que solo se aproximaban a lo que necesitábamos, sin poder modificarlas, combinar sus funcionalidades o integrar sus datos con la libertad que nos hubiera gustado. Durante demasiado tiempo hemos tenido que adaptar nuestra forma de trabajar a las decisiones de quienes diseñan el software que instalamos en nuestros ordenadores.

La inteligencia artificial nos permite empezar a invertir esa relación. Podemos imaginar una herramienta, construirla, utilizarla y hacerla evolucionar a medida que cambian nuestras necesidades. Y podemos conservar los datos que vamos generando, explorarlos desde nuevas perspectivas y utilizarlos en aplicaciones que todavía no hemos imaginado.

Lo interesante no es solo que ahora resulte más fácil construir software, sino que podemos incorporarlo a nuestra vida cotidiana como una actividad creativa, al alcance de cualquiera. Estamos recuperando así el sentido más profundo del adjetivo «personal» con el que, hace décadas, empezamos a llamar a nuestros ordenadores.

[^1]: El término "ordenador personal" era solo una de las opciones en aquella época para denominar a ese artefacto curioso que tenía un teclado y se podía conectar al televisor. Como cuenta Chris McDonald en su artículo [The Useful Personal Computer](https://technicshistory.com/2025/11/02/the-useful-personal-computer/), se usaban también "microcomputer", "home computer" o incluso "appliance computer" (ordenador electrodoméstico).

[^2]: Cuando un chat se alarga, Codex puede resumir el contexto anterior para poder continuar. Si pasamos a otra parte del proyecto, podemos empezar un chat nuevo y decirle en qué queremos trabajar.

[^3]: Todos los chats en un mismo proyecto comparten la carpeta del proyecto, por lo que Codex puede examinar los ficheros que ya existen e incorporar a su contexto la información necesaria. En este caso, Codex ha dejado en `README.md` las instrucciones para poner en marcha la aplicación y una descripción de dónde guarda los datos. Este fichero nos sirve de guía y también le da a Codex un punto de partida cuando abrimos otro chat.
