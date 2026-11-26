---
title: "La inteligencia de predecir la siguiente palabra"
date: 2026-11-26
draft: true
math: true
tags:
  - "LLMs"
---

¿Cómo puede una máquina que se limita a predecir el siguiente token llegar a resolver problemas matemáticos, escribir programas o dirigir un agente que utiliza herramientas? La aparición de modelos razonadores y sistemas agénticos ha reavivado una objeción: quizá la inteligencia ya no reside en el modelo de lenguaje, sino en el software que lo rodea.

La tesis central de este artículo es que **los modelos de lenguaje no han dejado de ser modelos de lenguaje; lo que ha cambiado es el significado y las consecuencias de los tokens que generan**. Existe una continuidad computacional entre los primeros LLM, los modelos razonadores y buena parte de los sistemas agénticos actuales.

## 1. Predecir la siguiente palabra no es una tarea tan sencilla

Una de las críticas habituales a los LLM es que «simplemente predicen la siguiente palabra». Ahora, con la incorporación de herramientas, mecanismos de razonamiento y *harnesses* (infraestructuras que organizan y ejecutan las acciones del modelo), aparece otra crítica: que la inteligencia de estos sistemas ya no reside realmente en el LLM, sino en todo el software que lo rodea.

Sin embargo, en muchos de estos sistemas, es precisamente el LLM el que decide qué hacer, generando los tokens que desencadenan las acciones. Para entender por qué esto es importante, podemos volver al funcionamiento más elemental de un modelo de lenguaje: la generación de una frase.

## 2. Un ejemplo sencillo: construir una frase

Imaginemos que un modelo de lenguaje está generando una pequeña historia y ha escrito lo siguiente:

> Para llegar a la otra orilla del río sin mojarse, Ana decidió…

El modelo debe elegir la siguiente palabra.

Estas son algunas posibles continuaciones:

Todas las palabras iniciales son gramaticalmente correctas. Pero no todas son igualmente adecuadas para construir una historia coherente con el objetivo establecido anteriormente.

![Elegir una continuación coherente](diagrama-01.svg)

Para asignar una alta probabilidad a una palabra como *buscar* y una baja probabilidad a *nadar*, resulta útil que el modelo haya aprendido conceptos como el agua, las propiedades físicas de los objetos, las relaciones causales, los objetivos humanos y las posibles consecuencias de una acción.

Y aquí está la idea fundamental: **la calidad de la elección de la siguiente palabra depende también de las posibilidades que esa palabra abre para construir el resto de la frase, que todavía no se ha generado.**

Esto no significa que el modelo conozca de antemano la frase completa ni que explore explícitamente todas las continuaciones posibles. Significa que durante su entrenamiento puede aprender representaciones internas que le permiten anticipar implícitamente esas consecuencias. En un LLM convencional, la distribución del siguiente token se aprende a partir de continuaciones observadas, no de una búsqueda explícita de la mejor frase futura.

El ejemplo no pretende demostrar que el modelo posea una representación física perfecta del mundo. Ilustra por qué aprender a predecir bien el lenguaje puede exigir adquirir regularidades mucho más amplias que las puramente gramaticales.

## 3. El mecanismo común: generación autorregresiva

Un LLM calcula una distribución de probabilidad para el siguiente token a partir del prefijo disponible. En notación matemática:

$$
P_{\theta}\bigl(t_{n+1} \mid t_1, \ldots, t_n\bigr)
$$

El token seleccionado se añade al contexto y la operación se repite. Un token no tiene por qué ser una palabra completa.

Aquí, θ representa los parámetros de la red neuronal, t₁,…,tₙ el contexto disponible y tₙ₊₁ el siguiente token. La red asigna probabilidades a los elementos del vocabulario; un procedimiento de decodificación selecciona uno de ellos. Se puede elegir el de mayor probabilidad o muestrear de la distribución, entre otras posibilidades.

La probabilidad de una secuencia completa de N tokens se descompone, por la regla de la cadena, como:

$$
P_\theta(t_1,\ldots,t_N)=\prod_{i=1}^{N}P_\theta(t_i\mid t_{<i})
$$

Esta factorización muestra cómo una sucesión de decisiones locales define una distribución sobre secuencias completas. No implica que elegir siempre el token más probable maximice la probabilidad de la secuencia completa, ni que maximizar la probabilidad equivalga a resolver correctamente un problema.

La generación autorregresiva sigue siendo fundamental en los LLM convencionales, los modelos razonadores y muchos sistemas agénticos. Lo que ha evolucionado es lo que aprenden durante el entrenamiento, el tipo de secuencias que generan, el objetivo perseguido y la interpretación de sus salidas. El mismo mecanismo puede producir una respuesta, pasos de razonamiento o una llamada estructurada a una herramienta.

![El mismo mecanismo generativo](diagrama-02.svg)

## 4. Los modelos razonadores: de palabras a pasos de resolución

Supongamos que el modelo está resolviendo una ecuación y llega a un punto en que ha dividido por una expresión que podría ser cero. Puede continuar con la derivación o generar algo como «Espera, hay que considerar por separado el caso en que el denominador es cero». Esta segunda continuación cambia el curso del cálculo y puede evitar una solución incorrecta.

Por ejemplo, al resolver la ecuación:

$$
x(x-2)=0
$$

Dividir ambos miembros por x conduce a x = 2, pero pierde la solución x = 0. Si el modelo genera una observación que lo lleva a reconsiderar la división, puede recuperar ambos casos. Aquí, una elección lingüística tiene una consecuencia computacional: modifica la estrategia de resolución.

### Una memoria de trabajo de duración variable

Cada paso generado amplía el contexto del siguiente. La secuencia de tokens actúa como espacio de trabajo, permitiendo encadenar operaciones de duración variable. Más tokens pueden aportar más capacidad de cálculo, aunque no garantizan mejores resultados.

Cada token generado pasa a formar parte del contexto a partir del cual se calcula el siguiente. Así, las propias salidas del modelo pueden funcionar como información intermedia para continuar computando. En cierta medida, una sucesión de inferencias de la red neuronal se convierte en un proceso computacional de duración variable, sin necesidad de postular un motor simbólico de razonamiento independiente.

![El razonamiento como memoria de trabajo](diagrama-03.svg)

### Evidencia experimental: o1 y DeepSeek-R1-Zero

En septiembre de 2024, OpenAI publicó [Learning to reason with LLMs](https://openai.com/index/learning-to-reason-with-llms/), donde explica cómo o1 aprende, mediante aprendizaje por refuerzo, estrategias de razonamiento y resolución de problemas.

[DeepSeek-R1-Zero](https://arxiv.org/abs/2501.12948) constituye un caso especialmente interesante. Partiendo de un modelo base, sus autores observaron durante el entrenamiento por refuerzo comportamientos de revisión de razonamientos, exploración de alternativas, corrección de errores y uso de más tokens para deliberar. Documentaron un ejemplo en que aparece espontáneamente la palabra *wait* («espera») cuando el modelo reconsidera una solución. Es una ilustración de cómo una continuación puede alterar el curso del razonamiento, no una prueba de que cada aparición de esa palabra sea útil.

**La elección de un token puede cambiar el curso de un razonamiento.** No hace falta que un programa externo haya prescrito cada uno de esos pasos.

## 5. La diferencia fundamental: el mecanismo de generación y el objetivo de entrenamiento

En el preentrenamiento clásico se minimiza la pérdida de predicción del siguiente token observado:

$$
\mathcal{L}(\theta)=-\sum_{i=1}^{N}\log P_\theta(t_i\mid t_{<i})
$$

La expresión representa la log-verosimilitud negativa de los tokens observados de una secuencia de entrenamiento. Se proporciona el prefijo real y se ajustan los parámetros para aumentar la probabilidad del token que aparece a continuación. En una implementación práctica se promedia sobre los tokens y ejemplos del corpus.

En el aprendizaje por refuerzo, podemos formular el objetivo de manera simplificada como:

$$
J(\theta)=\mathbb{E}_{\tau\sim\pi_\theta}[R(\tau)]
$$

Aquí, τ es una trayectoria generada siguiendo la política del modelo πθ (una secuencia de tokens y, si hay herramientas, decisiones e interacciones con el entorno), y R(τ) es su recompensa. La política sobre tokens puede expresarse mediante la misma distribución autorregresiva:

$$
\pi_\theta(t_{n+1}\mid t_{\leq n})=P_\theta(t_{n+1}\mid t_{\leq n})
$$

La recompensa puede depender del resultado final, por ejemplo de si una solución matemática es correcta o un programa supera las pruebas. El algoritmo de aprendizaje debe atribuir parte del mérito o del error a las decisiones anteriores. Así pueden reforzarse estrategias intermedias útiles, aunque nadie haya proporcionado una demostración humana de esos pasos.

| Característica | Preentrenamiento | RL de razonamiento |
| --- | --- | --- |
| Generación durante inferencia | Token a token | Token a token |
| Objetivo | Predecir texto observado | Maximizar recompensa esperada |
| Señal de aprendizaje | Token esperado | Recompensa |
| Estrategias intermedias | Aprendidas de los datos | Pueden descubrirse y reforzarse durante el entrenamiento |

Estas formulaciones son esquemáticas: los sistemas reales pueden combinar preentrenamiento, ajuste supervisado, RL y términos de regularización. No debe confundirse el procedimiento de inferencia con el objetivo utilizado para entrenar los parámetros.

Por tanto, el modelo sigue generando el siguiente token, pero ya no se entrena exclusivamente para reproducir las continuaciones que aparecen en textos escritos por humanos. Puede aprender a generar secuencias instrumentalmente útiles para alcanzar un objetivo. **Predecir el siguiente token y optimizar una trayectoria completa no son ideas incompatibles.**

## 6. Los sistemas agénticos: de generar palabras a generar acciones

Imaginemos ahora que, en lugar de escribir una historia sobre Ana, el modelo tiene que ayudarla realmente a cruzar el río y dispone de varias herramientas.

> Ana necesita llegar a la otra orilla sin mojarse. No sabe si hay algún puente cerca.

En este contexto, consultar un mapa es una acción más pertinente que consultar el clima o usar una calculadora. En lugar de generar la palabra *buscar*, el modelo puede generar una secuencia de tokens que represente una llamada a una herramienta:

```python
buscar_en_mapa(tipo="puente", ubicacion=posicion_actual)
```

![De la generación de tokens a las acciones](diagrama-04.svg)

El *harness* interpreta y valida esa llamada, ejecuta la herramienta y devuelve el resultado al contexto del modelo. Si el mapa indica que existe un puente cercano, el LLM puede generar instrucciones para llegar a él; si no existe, puede elegir una estrategia alternativa.

La llamada suele estar formada por varios tokens y una estructura validada, no por una única palabra mágica. Cuando el LLM determina qué herramienta usar, con qué parámetros y qué hacer después, parte de la lógica de control reside en la política aprendida por el modelo.

## 7. El LLM como controlador de un proceso

Desde el punto de vista computacional, el LLM se convierte en una especie de **controlador de propósito general**, cuya función consiste en seleccionar la siguiente acción en función del contexto disponible. En un programa convencional, el desarrollador puede especificar de antemano el flujo con condicionales, bucles y llamadas a funciones. En un agente, algunas de estas decisiones se delegan dinámicamente al modelo.

Anthropic, en [Building effective agents](https://www.anthropic.com/research/building-effective-agents) (diciembre de 2024), distingue entre *workflows*, donde el código convencional establece el flujo y las llamadas a los LLM, y *agentes*, donde los LLM dirigen dinámicamente sus procesos y el uso de herramientas. La distinción es fundamental desde el punto de vista de la ingeniería informática.

El *harness* proporciona el bucle de ejecución y la infraestructura; no necesariamente proporciona la estrategia concreta de resolución. El modelo sigue generando tokens, pero estos pueden formar parte de una frase, un razonamiento, una instrucción de programación o una llamada que modifique el entorno.

![El bucle de control de un agente](diagrama-05.svg)

Naturalmente, el *harness* también aporta funcionalidad: gestiona el contexto, la memoria, los permisos, los límites, las herramientas y puede imponer determinadas secuencias de ejecución. No todo el control reside necesariamente en el modelo. Sin embargo, cuando el LLM selecciona las acciones, las capacidades para seleccionarlas adecuadamente deben estar al menos en parte incorporadas en sus parámetros, en interacción con el contexto disponible.

No sería riguroso afirmar que toda la inteligencia reside exclusivamente en el LLM. La búsqueda externa, los verificadores, la memoria y la orquestación pueden contribuir sustancialmente a las capacidades del sistema. Tampoco conocemos todos los detalles de implementación de los modelos propietarios actuales. La tesis se refiere a los sistemas cuyo núcleo de decisión es un LLM autorregresivo y no presupone que toda arquitectura futura tenga que seguir este paradigma.

## 8. La reflexión de fondo

Podemos establecer una continuidad conceptual entre cuatro niveles de actividad:

- **Generar una frase** exige elegir palabras que permitan construir una continuación coherente.

- **Resolver un problema** exige elegir pasos que permitan alcanzar una solución.

- **Utilizar herramientas** exige elegir acciones que permitan obtener información o modificar el entorno.

- **Actuar como un agente** exige encadenar esas decisiones hasta alcanzar un objetivo.

En todos estos casos, el mecanismo generativo subyacente puede ser el mismo. Lo que cambia es el entrenamiento, el contexto, el objetivo y el significado operativo de los tokens generados.

La aparición de los modelos razonadores y de los agentes de inteligencia artificial no supone necesariamente el abandono del paradigma de generación del siguiente token. Supone una ampliación de sus posibilidades computacionales. Los tokens ya no sirven únicamente para construir un texto: pueden representar pasos de razonamiento, decisiones, estrategias y acciones sobre el mundo. El modelo aprende a generarlos de manera que la secuencia resultante permita alcanzar un objetivo.

**Predecir el siguiente token y decidir el siguiente paso de un razonamiento no son necesariamente dos mecanismos computacionales distintos.**

La paradoja que vertebra este artículo es que, para aprender a predecir correctamente la siguiente palabra en una variedad suficientemente amplia de situaciones, un modelo puede necesitar aprender muchísimo más que lenguaje: **cómo funciona el mundo y qué consecuencias tienen nuestras decisiones.**
