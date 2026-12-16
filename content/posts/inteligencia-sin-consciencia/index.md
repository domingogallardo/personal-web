---
title: "Inteligencia sin consciencia"
date: 2026-12-16
draft: false
description: "Qué significa que un modelo de lenguaje razone y por qué no necesitamos llegar a la IA fuerte."
tags:
  - "LLMs"
params:
  illustrated_article: true
---

*Qué significa que un modelo de lenguaje razone y por qué no necesitamos llegar a la IA fuerte.*

{{< figure src="/posts/inteligencia-sin-consciencia/escaleras-imposibles-inteligencia-sin-consciencia.webp" alt="Grabado de escaleras imposibles y arcos de piedra en torno a un hueco oscuro" width="700" >}}

En una reciente discusión sobre inteligencia artificial, mi amigo Alfonso me reprochaba que aceptara que los LLMs razonan y, sin embargo, fuera tan escéptico respecto a las predicciones de quienes anuncian que estas inteligencias terminarán desarrollando una tendencia a acumular poder y escaparán al control humano.

Me parece una buena oportunidad para explicar qué entiendo por razonamiento cuando utilizo este término para referirme a un modelo de lenguaje. Y también para aclarar algunas ideas sobre la inteligencia y la consciencia que he ido desarrollando en esta newsletter.

## ¿Una versión sofisticada de la fuerza bruta?

Uno de los argumentos que surgieron en nuestra conversación fue que los modelos de lenguaje no razonan, sino que implementan una versión tremendamente sofisticada de la fuerza bruta.

Como informático, me parece especialmente interesante este argumento.

Muchos problemas que requieren inteligencia pueden formularse como problemas de búsqueda en un espacio de posibles soluciones. Pensemos en encontrar una demostración matemática. Podemos imaginar todas las posibles secuencias de proposiciones que podrían constituir una demostración válida. El problema es que el número de posibilidades crece de forma combinatoria y resulta inabordable mediante una búsqueda exhaustiva.

La clave está en encontrar mecanismos que permitan identificar qué caminos merece la pena explorar y cuáles podemos descartar.

Esto es algo bien conocido en informática. Durante décadas hemos diseñado algoritmos de búsqueda utilizando heurísticas y funciones de evaluación. Así funcionan, por ejemplo, los programas clásicos de ajedrez.

Lo fascinante de los LLMs es que buena parte de ese conocimiento heurístico no se programa explícitamente. Se adquiere durante el entrenamiento.

Un modelo capaz de resolver un problema matemático nuevo tiene que aprovechar las regularidades que ha aprendido para identificar relaciones relevantes, formular conjeturas y explorar líneas de razonamiento prometedoras.

Me parece que esa capacidad constituye una manifestación de inteligencia. No porque la máquina haga algo distinto de ejecutar un algoritmo. Precisamente porque ejecuta un algoritmo que permite aprender a resolver problemas de una forma que no hemos programado directamente.

## De la intuición al razonamiento

En diciembre de 2024 dediqué [un artículo a François Chollet](https://domingogallardo.substack.com/p/francois-chollet-20-de-2024), en el que comentaba sus reflexiones sobre la combinación de los mecanismos cognitivos que Daniel Kahneman popularizó como Sistema 1 y Sistema 2.

Chollet explicaba que incluso las actividades aparentemente más deductivas, como las matemáticas, contienen una enorme dosis de intuición. No exploramos todas las demostraciones posibles: nuestro conocimiento previo nos permite reducir drásticamente el espacio de búsqueda.

Los LLMs son especialmente buenos realizando este tipo de reducción. Durante su preentrenamiento adquieren abstracciones y regularidades que les permiten generar hipótesis plausibles.

Los llamados modelos razonadores añaden algo más: la posibilidad de explorar, combinar y revisar esas hipótesis durante la inferencia, utilizando en ocasiones verificadores externos.

En [Qué nos enseña ARC-AGI sobre los modelos de lenguaje](https://domingogallardo.substack.com/p/que-nos-ensena-arc-agi-sobre-los) analizaba precisamente esta evolución.

Lo interesante de ARC es que intenta evaluar la capacidad de inferir reglas nuevas, no simplemente reproducir soluciones conocidas. En su artículo de 2019 [On the Measure of Intelligence](https://arxiv.org/abs/1911.01547), Chollet propone medir la inteligencia a partir de la eficiencia con la que un sistema adquiere nuevas habilidades.

Por supuesto, demostrar que los modelos razonan en determinadas situaciones no significa que sean capaces de razonar correctamente en todas.

Melanie Mitchell defiende en su reciente artículo [Six Principles for Evaluating Cognitive Capabilities in AI Models](https://doi.org/10.1002/aaai.70061) la necesidad de estudiar experimentalmente estas capacidades, distinguiendo entre la aplicación de abstracciones generalizables y el aprovechamiento de regularidades superficiales.

Comparto totalmente este enfoque. La pregunta interesante no es si los LLMs razonan o no, sino qué tipos de razonamiento realizan y cuáles son sus limitaciones.

## ¿Es necesario ser consciente para entender?

En este punto de nuestra conversación volvimos a un debate clásico: el de la IA fuerte y la IA débil.

La distinción fue popularizada por John Searle en su famoso artículo de 1980 [Minds, Brains, and Programs](https://doi.org/10.1017/S0140525X00005756), en el que formuló el experimento mental de la habitación china.

Aunque estos términos han adquirido distintos significados, a mí me resulta útil distinguir entre el objetivo de construir sistemas con capacidades intelectuales y el de construir máquinas que posean una mente consciente.

Siempre he defendido que son dos objetivos diferentes.

Ya comenté esta cuestión en [Hofstadter, Penrose y el «sentimiento de conciencia consciente»](https://domingogallardo.substack.com/p/hofstadter-penrose-y-el-sentimiento) y, posteriormente, en [Conciencia T1: sintiencia](https://domingogallardo.substack.com/p/conciencia-t1-sintiencia).

En esos artículos propuse distinguir tres fenómenos:

- T1: la experiencia subjetiva, aquello que sentimos al percibir el mundo.

- T2: las capacidades de representación, abstracción y procesamiento lingüístico que encontramos en los LLMs.

- T3: el acoplamiento entre ambos fenómenos que se produce en nuestra mente.

Lo fascinante de los modelos de lenguaje es que nos permiten estudiar de forma aislada las capacidades T2, que hasta hace poco solo conocíamos asociadas a nuestra experiencia consciente.

Mi hipótesis es que se puede entender sin ser consciente de que se entiende.

Utilizo aquí el término entender en un sentido funcional: adquirir una representación de un problema que permita extraer consecuencias, establecer relaciones y utilizar ese conocimiento en situaciones nuevas.

Nada de ello exige necesariamente experimentar una vivencia subjetiva.

En [The Debate over Understanding in AI's Large Language Models](https://doi.org/10.1073/pnas.2215907120), Melanie Mitchell y David Krakauer plantean la posibilidad de desarrollar una ciencia de la inteligencia que estudie distintas formas de comprensión, más allá de la humana.

Creo que estamos asistiendo precisamente al nacimiento de esa nueva ciencia.

## No necesitamos la IA fuerte

En nuestra conversación, Alfonso me aclaró que no pretende que lleguemos a la IA fuerte, sino que reservaría el término «inteligencia artificial» para las máquinas que la alcanzasen.

Para mí, reconocer formas de inteligencia sin consciencia no supone rebajar el listón.

Lo que me parece extraordinario es que podamos construir sistemas de inteligencia artificial capaces de realizar actividades intelectuales cada vez más complejas sin necesidad de dotarlos de consciencia, sentimientos o motivaciones propias.

Podemos imaginar un sistema capaz de demostrar la hipótesis de Riemann sin experimentar absolutamente nada. Ni la frustración ante los intentos fallidos ni la alegría de haber encontrado la demostración.

¿Sería menos interesante matemáticamente su resultado?

Creo que no deberíamos considerar la IA débil como una etapa previa que necesariamente tenemos que superar. Podemos aspirar a construir herramientas de inteligencia extraordinaria sin intentar reproducir en ellas la totalidad de la mente humana.

## Una discrepancia filosófica más profunda

Al continuar la conversación con Alfonso empecé a pensar que nuestro desacuerdo quizá tenía raíces más profundas. Quizá él piensa que es posible construir un algoritmo del que termine emergiendo la consciencia. No lo ha manifestado explícitamente en nuestra conversación, pero me pareció una posible explicación de nuestras diferentes posiciones. Yo no comparto esa idea. Mi posición, que ya he comentado en otros artículos, es que la experiencia subjetiva (la conciencia T1) no es un fenómeno que podamos explicar simplemente en términos algorítmicos. Y, en cualquier caso, no veo ninguna razón para pensar que mejorar las capacidades de razonamiento de los LLMs vaya a producir por sí solo consciencia, sentimientos o voluntad propia.

Quizá esta misma concepción de la inteligencia, en la que se contempla la posibilidad de que de un algoritmo emerja una mente dotada de consciencia y voluntad propias, subyace también al pensamiento de muchos de los que defienden visiones apocalípticas de la IA. Es una hipótesis que me parece interesante explorar. En su reciente [carta abierta a Scott Alexander](https://quillette.com/2026/09/26/an-open-letter-to-scott-alexander-steven-pinker-ai-alignment-safety/), Steven Pinker cita un artículo del informático Cal Newport, [How Scared Should We Be of A.I. Right Now?](https://www.nytimes.com/2026/09/05/opinion/ai-silicon-valley.html) (The New York Times, septiembre de 2026), que reconstruye la historia del movimiento racionalista en torno a Eliezer Yudkowsky y su relación con el extropianismo y las empresas actuales de IA. Newport describe cómo una visión inicialmente utópica de la superinteligencia dio paso al temor a que no pudiéramos controlarla. Quizá podamos interpretar ambas visiones como expresiones de una misma expectativa, de resonancias casi religiosas: la aparición de una entidad de capacidades casi divinas que podría salvarnos o destruirnos. Timnit Gebru y Émile P. Torres analizan también la utopía y el apocalipsis como dos caras de una misma visión de la AGI en [The TESCREAL bundle](https://doi.org/10.5210/fm.v29i4.13636).

Esta hipótesis no implica que todos los que temen la extinción humana por la IA presupongan la aparición de consciencia artificial. Otra posibilidad, defendida por Yudkowsky en [un artículo publicado en TIME en 2023](https://time.com/6266923/ai-eliezer-yudkowsky-open-letter-not-enough/), es que una IA no necesitaría ser consciente para constituir una amenaza existencial: bastaría con que fuese un sistema de gran capacidad intelectual que persiguiera persistentemente objetivos incompatibles con nuestra supervivencia. En ese caso, el desacuerdo ya no se refiere exclusivamente a la posibilidad de la IA fuerte, sino a cómo aparece y se mantiene esa clase de comportamiento en un sistema computacional.

En este punto me siento mucho más cerca de François Chollet y Melanie Mitchell. En [su conversación con Sean Carroll de 2024](https://www.preposterousuniverse.com/podcast/2024/06/24/280-francois-chollet-on-deep-learning-and-the-meaning-of-intelligence/), Chollet distingue expresamente la inteligencia de la capacidad de fijarse objetivos y actuar autónomamente. Y Mitchell, en [Misleading Metaphors, Real Risks](https://aiguide.substack.com/p/misleading-metaphors-and-real-risks), defiende que podemos decidir qué tipo de IA queremos construir, en lugar de dar por inevitable la aparición de agentes autónomos. Me parece mucho más interesante este enfoque: estudiar por separado las distintas capacidades que atribuimos a la mente humana, en lugar de presuponer que todas ellas aparecerán juntas al construir máquinas cada vez más inteligentes.

## Razonar no implica querer

Y llegamos, por fin, a la cuestión que originó nuestra discusión.

Una de las hipótesis centrales de quienes predicen una catástrofe causada por la IA es que los sistemas suficientemente inteligentes desarrollarán comportamientos de búsqueda instrumental de poder (*power-seeking*).

Entiendo el argumento. Para un agente que persigue persistentemente un objetivo, disponer de más recursos y capacidad de actuación puede facilitar su consecución. No hace falta que el agente sea consciente para que aparezca ese comportamiento.

Pero una cosa es que podamos diseñar sistemas en los que aparezcan esas dinámicas y otra muy distinta que sean una consecuencia inevitable del aumento de las capacidades de razonamiento.

Me gustaría que quienes defienden esa hipótesis explicaran el mecanismo. Partamos de un LLM razonador, entrenado para formular hipótesis, explorar alternativas y encontrar soluciones a los problemas que le planteamos. ¿Mediante qué procedimiento computacional llegaría ese sistema a generar de forma autónoma y sostenida un curso de razonamiento que condujera a la extinción de la humanidad, aunque esta no fuera su finalidad explícita? ¿De dónde surgirían los objetivos que orientarían ese razonamiento? ¿Qué papel desempeñarían el entrenamiento, la arquitectura del sistema y su capacidad efectiva de actuar sobre el mundo? No basta con imaginar un agente que ya posee esas características: lo que hay que explicar es cómo y en qué condiciones llegaría a adquirirlas, y qué evidencias tenemos de que ese proceso pueda producirse.

Me interesan las respuestas técnicas a estas preguntas, no las analogías con el comportamiento humano.

También hay otros riesgos, probablemente más inmediatos, relacionados con las personas y organizaciones que controlan estos sistemas. En [¿Herramientas o personajes?](https://domingogallardo.substack.com/p/herramientas-o-personajes) reflexionaba sobre la creciente influencia que pueden ejercer los asistentes inteligentes en nuestras decisiones y sobre los intereses de las empresas que los desarrollan.

No hace falta que una IA tenga objetivos propios para que su utilización pueda tener consecuencias indeseables.

## Una inteligencia distinta

Durante toda nuestra historia, la inteligencia, la consciencia y las motivaciones han aparecido ante nosotros entrelazadas en un mismo sistema: el cerebro de los seres vivos.

Quizá una de las mayores aportaciones científicas de los LLMs sea que nos están permitiendo separar experimentalmente algunas de estas capacidades.

Me parece tan antropocéntrico negar que una máquina pueda razonar porque no lo hace como nosotros, como suponer que, por el hecho de razonar, terminará adquiriendo nuestras mismas motivaciones.

No se trata de creer o no creer en la inteligencia artificial. Se trata de estudiarla.

*Artículo escrito junto con GPT-6.3 Astra.*
