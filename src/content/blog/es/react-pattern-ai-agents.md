¿Qué diferencia a un agente de IA de un LLM tradicional?

¿El modelo? ¿La cantidad de parámetros? ¿La ventana de contexto? ¿Las herramientas a las que tiene acceso?

Parte de la respuesta está en un patrón de arquitectura sorprendentemente simple, presentado en 2022: **ReAct, por Reasoning and Acting (razonar y actuar).**

## De generar respuestas a resolver problemas

Una interacción tradicional con un LLM sigue un flujo bastante directo:

**Entrada → LLM → Salida**

Pero ¿qué pasa cuando el modelo necesita información que no tiene? ¿Cuando necesita ejecutar código, consultar una base de datos, interactuar con una API o validar su propia solución?

Ahí es donde entra ReAct.

En lugar de generar una respuesta de inmediato, el agente trabaja dentro de un ciclo de retroalimentación:

**Razonar → Actuar → Observar → Repetir**

Cada iteración aporta información nueva que influye en la siguiente decisión.

![Animación en dos paneles. En el panel superior, una llamada tradicional a un LLM pasa una sola vez de la Entrada al LLM y a la Salida. En el panel inferior, un agente ReAct recorre Razonar, Actuar y Observar tres veces. Cada Actuar llega al entorno de herramientas, código, APIs y datos, y cada Observar agrega una nueva observación al contexto del agente. Después de la tercera iteración, el agente produce una respuesta final.](/blog/react-pattern-ai-agents/react-loop-es.gif)

*Una sola llamada responde con lo que el modelo ya sabe. El ciclo suma lo que el entorno le devuelve.*

El modelo ya no se limita a generar una respuesta. Puede interactuar progresivamente con su entorno para cumplir un objetivo.

## Un prompt sorprendentemente simple

Uno de los ejemplos más interesantes es el clásico prompt de ReAct que Harrison Chase publicó en el LangChain Hub.

Su estructura define un conjunto pequeño de conceptos:

- **Question:** el objetivo del usuario.
- **Thought:** decidir qué hacer a continuación.
- **Action:** elegir una de las herramientas disponibles.
- **Action Input:** pasarle los parámetros a la herramienta.
- **Observation:** recibir el resultado de la ejecución.
- **Final Answer:** completar la tarea.

Los pasos intermedios pueden repetirse hasta que el agente determine que tiene información suficiente.

Lo interesante no es la complejidad del prompt, sino el comportamiento que surge cuando se combina con un runtime de ejecución. El modelo nunca ejecuta nada por su cuenta. Escribe texto hasta el punto donde debería aparecer una observación. El runtime corta la generación ahí, interpreta la acción pedida, la ejecuta y agrega el resultado real antes de volver a llamar al modelo.

```text
Question: ¿Pasan todos los tests en esta rama?
Thought: Necesito correr los tests.
Action: run_shell
Action Input: flutter test
Observation: 41 pasan, 1 falla
Thought: Falla un test. Ya puedo responder.
Final Answer: No. Falla 1 de 42 tests.
```

Las palabras clave quedan en inglés porque son el formato literal que el runtime busca al interpretar la salida.

![Animación de una transcripción ReAct mientras se escribe. A la izquierda, tres tarjetas para el LLM, el runtime y el entorno se iluminan por turnos. El LLM escribe las líneas Thought, Action y Action Input. La generación se detiene antes de Observation. El runtime interpreta la acción y llama a run_shell con flutter test en el entorno, que devuelve 41 pasan y 1 falla. El runtime agrega eso como la línea Observation, y el LLM escribe un último Thought y la Final Answer.](/blog/react-pattern-ai-agents/react-prompt-es.gif)

*Las líneas en ámbar vienen del modelo. La Observation la escribe el runtime, así que refleja lo que pasó de verdad.*

El LLM toma decisiones. El runtime ejecuta acciones. El entorno devuelve retroalimentación.

## Un ejemplo real: agentes de programación con IA

Imaginá que le pedís a un agente de programación con IA:

*Arreglá los tests unitarios que fallan en mi aplicación Flutter.*

Un agente estilo ReAct podría seguir este flujo de ejecución:

**Iteración 1**
- Razonar: identificar los tests que fallan.
- Actuar: ejecutar `flutter test`.
- Observar: falla un test del repositorio.

**Iteración 2**
- Razonar: investigar la implementación afectada.
- Actuar: leer el repositorio y sus dependencias.
- Observar: identificar una operación asincrónica potencialmente incorrecta.

**Iteración 3**
- Razonar: aplicar una posible solución.
- Actuar: modificar el código fuente.
- Observar: el cambio queda aplicado.

**Iteración 4**
- Razonar: validar la solución.
- Actuar: volver a ejecutar los tests.
- Observar: pasan todos los tests.

Ahora el agente puede informar los cambios y los resultados de la validación.

![Animación de cuatro iteraciones. La iteración 1 ejecuta flutter test y falla un test del repositorio. La iteración 2 abre transaction_repository.dart y resalta un forEach cuyos callbacks async de guardado nadie espera. La iteración 3 reemplaza ese ciclo por await Future.forEach. La iteración 4 vuelve a ejecutar flutter test y pasan los 42 tests. Al final, el agente informa un archivo modificado y 42 de 42 tests en verde.](/blog/react-pattern-ai-agents/coding-agent-es.gif)

*Cada iteración se contrasta con el espacio de trabajo real antes de la siguiente decisión.*

Esta es una traza de ejecución ilustrativa, no una transcripción del razonamiento privado del modelo. El bug es uno conocido: `Iterable.forEach` descarta los futures que devuelven sus callbacks async, así que nadie espera los guardados. Si querés el detalle, lo expliqué en [¿Qué se ejecuta después? Futures, microtareas y el bucle de eventos de Flutter](/blog/flutter-futures-and-the-event-loop?lng=es).

La diferencia importante es que el agente no se limita a predecir una solución. Pone a prueba sus supuestos contra un entorno externo.

## ReAct y el ecosistema actual de IA

El patrón original ayuda a entender cómo encajan varios conceptos actuales de la ingeniería de IA.

| Concepto | Responsabilidad |
|---|---|
| ReAct | Toma de decisiones iterativa |
| Tool calling | Solicitudes de acción estructuradas |
| MCP | Acceso estandarizado a herramientas y contexto |
| Skills | Conocimiento procedimental especializado |
| Reglas | Instrucciones de comportamiento y restricciones |
| Hooks | Ejecución y validación programática |
| Memoria | Retención de información relevante |
| Subagentes | Delegación de tareas especializadas |
| Agent harness | Ejecución, coordinación y gestión del ciclo de vida |

![Animación del anillo Razonar, Actuar, Observar con un pulso que lo recorre. Los conceptos aparecen de a uno y se conectan con el paso que influyen. Reglas, Skills y Memoria se conectan con Razonar. Tool calling, MCP y Subagentes se conectan con Actuar. Hooks se conecta con Observar. Al final, un marco punteado con la etiqueta Agent harness rodea todo.](/blog/react-pattern-ai-agents/agent-ecosystem-es.gif)

*Una forma de ubicarlos: la mayoría de estos conceptos refuerza un paso del ciclo, y el harness ejecuta el conjunto.*

Estos conceptos se complementan en lugar de competir.

Es posible que los agentes actuales ya no dependan del prompt ReAct original basado en texto. El tool calling nativo, las salidas estructuradas, los modelos de razonamiento y los frameworks de orquestación ofrecen mecanismos más sofisticados.

Sin embargo, la idea de fondo sigue vigente:

**Tomar una decisión, ejecutar una acción, evaluar el resultado y adaptarse.**

## Los desafíos de construir agentes listos para producción

Implementar un ciclo de retroalimentación es relativamente sencillo.

Hacerlo confiable es un problema de ingeniería completamente distinto.

¿Qué pasa cuando un agente ejecuta la misma acción una y otra vez? ¿Cuando una herramienta devuelve información incorrecta? ¿Cuando el agente consume demasiados tokens? ¿Cuando decide realizar una operación irreversible?

Los agentes listos para producción necesitan mecanismos adicionales:

- Límites máximos de iteraciones.
- Presupuestos de tokens y de ejecución.
- Permisos de herramientas y validación de entradas.
- Puntos de control con aprobación humana.
- Estrategias de recuperación ante errores.
- Observabilidad y trazas de ejecución.
- Validación determinística siempre que sea posible.

![Animación de cinco acciones propuestas que pasan por cuatro controles: permisos, validación de entrada, aprobación humana, y ejecutar más verificar. Leer un archivo pasa. Escribir en una ruta fuera del proyecto queda rechazado por la validación de entrada. Un git push forzado espera aprobación humana y la persona lo rechaza. Correr los tests se ejecuta e informa código de salida 1. Volver a correr los mismos tests sin cambios se marca como acción repetida, y el límite de iteraciones corta el ciclo. Los medidores de iteraciones y de tokens se llenan, y un panel de traza registra cada paso.](/blog/react-pattern-ai-agents/guardrails-es.gif)

*Ninguna de estas decisiones depende de que el modelo se porte bien. Se aplican alrededor de él.*

Un prompt puede guiar el comportamiento de un agente, pero no puede reemplazar las salvaguardas de la arquitectura.

## Un cambio de paradigma en la ingeniería de software

El software tradicional suele ejecutar flujos de control definidos explícitamente por los desarrolladores.

El software agéntico introduce la posibilidad de elegir partes de ese flujo de control de forma dinámica, en tiempo de ejecución.

En lugar de definir cada camino de ejecución posible, los ingenieros definen objetivos, capacidades, restricciones y mecanismos de validación.

![Animación que compara dos paneles a lo largo de dos ejecuciones. A la izquierda, el software tradicional sigue un diagrama de flujo: una solicitud llega a un control de validez y toma la rama sí hacia Guardar o la rama no hacia Mostrar error, ambas escritas de antemano. A la derecha, un agente con el objetivo de que pasen los tests elige una secuencia distinta de capacidades en cada ejecución, como correr tests, leer código, editar código y buscar documentación, siempre dentro de un límite punteado de restricciones. En la segunda ejecución, un intento de hacer push a main queda bloqueado en el límite, y las dos ejecuciones tienen que pasar la validación antes de llegar a Listo.](/blog/react-pattern-ai-agents/control-flow-es.gif)

*El camino cambia entre ejecuciones. El objetivo, el límite y la validación no.*

El sistema resultante puede adaptar su estrategia de ejecución según los resultados intermedios.

Esto cambia qué tenemos que diseñar, probar, monitorear y mantener.

El desafío ya no consiste solo en escribir software que realice una tarea. También consiste en construir sistemas capaces de decidir cómo realizar esa tarea dentro de límites controlados.

## Reflexiones finales

ReAct demuestra que el poder de un agente de IA no viene exclusivamente de la inteligencia del modelo subyacente.

También viene de la arquitectura que lo rodea.

Un modelo capaz, con herramientas mal diseñadas, retroalimentación insuficiente y validación débil, puede producir resultados poco confiables.

Un agente bien diseñado combina razonamiento, ejecución, observación y control.

Quizás una de las preguntas más importantes para quienes trabajamos en ingeniería de IA no sea:

**¿Cómo hacemos que nuestros modelos sean más inteligentes?**

Sino:

**¿Cómo construimos mejores sistemas alrededor de su inteligencia?**

### Para seguir leyendo

- [ReAct: Synergizing Reasoning and Acting in Language Models (paper original)](https://arxiv.org/abs/2210.03629)
- [El clásico prompt ReAct en el LangChain Hub](https://smith.langchain.com/hub/hwchase17/react/d15fe3c4?tab=0)
- [Building Effective Agents (Anthropic)](https://www.anthropic.com/research/building-effective-agents)
