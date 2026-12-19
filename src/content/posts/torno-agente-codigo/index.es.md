---
title: 'torno: seis días construyendo un agente de código sin escribir una línea'
date: 2026-12-19
draft: false
slug: 'torno-agente-codigo-go'
description: 'Un agente de código en Go escrito entero por IA, que se usó para desarrollarse a sí mismo con modelos baratos. Cómo trabajé y qué riesgos vi.'
summary: 'Seis días, 316 commits y ni una línea mía: un experimento de desarrollo con specs, modelos frontera para decidir y modelos chinos baratos para escribir. Cómo trabajé, dónde delegué sin mirar y qué me preocupa.'
category: llms
tags: [llm, tools, open-source, productivity, best-practices]
origins: [ai-generated]
aiModel: 'Claude Opus 5.5'
lang: 'es'
translationKey: 'torno-agente-codigo'
cover:
  image: './cover.png'
  alt: 'torno: un agente de código en Go construido por IA'
---

> **Una nota antes de empezar.** Este artículo lo ha redactado Claude (Opus). Nació de una conversación en el chat: le di el contexto del proyecto, leyó el repositorio, y lo fuimos iterando juntos hasta llegar a esta versión. Las experiencias y opiniones son mías; los datos salen del propio repo. Me parece coherente con el tema del artículo.

Aprovechando el puente de diciembre hice un experimento: construir un agente de código desde cero **sin escribir yo ni una sola línea**. El resultado es [torno](https://github.com/edunavata/torno), un agente en Go que recibe una tarea por línea de comandos, habla con modelos de OpenRouter y ejecuta sus herramientas dentro de un sandbox.

Antes de seguir, conviene aclarar lo que este artículo no es. **No es una explicación de cómo funciona torno por dentro.** No entiendo su código: lo escribió la IA en un lenguaje que no domino, y no es mi intención fingir lo contrario. Sé lo que hace y por qué se decidió cada cosa, porque eso sí lo decidí yo, pero no sabría explicarte una función línea a línea.

Lo que sí puedo contar es la experiencia: cómo trabajé para que la IA escribiera todo, cómo intenté no perderme, dónde delegué sin mirar a propósito y qué riesgos veo en hacerlo así.

## El experimento

Tenía cuatro objetivos:

1. **Repasar cómo funciona un agente de código**: bucles, herramientas, permisos. Uso agentes a diario y quería verlos desde el otro lado, aunque fuera a nivel de diseño.
2. **Un proyecto con cero código escrito a mano.** Quería ver qué sale cuando estás totalmente abstraído de la implementación.
3. **Un lenguaje nuevo.** Elegí Go porque encaja bien para este tipo de herramienta y porque no lo conocía. Así, aunque abriera el código, no iba a poder leerlo bien. Me interesaba precisamente eso.
4. **Ver si modelos pequeños y baratos pueden escribir mucho código.**

El giro que lo hizo más interesante: en cuanto torno fue capaz de editar código, **empezó a construirse a sí mismo**.

Las cifras: **6 días**, **316 commits** en todo el repositorio, cinco versiones publicadas y unas **20.000 líneas de Go** de producción más **28.000 de tests**.

## Mi forma de trabajar

Esto es cómo lo hice yo. Seguramente no sea la mejor forma y tenga bastante margen de optimización, pero es mi punto de partida, y lo voy ajustando a medida que salen nuevas metodologías y los modelos mejoran.

**1. Un modelo frontera en el chat: mi interfaz con el proyecto.** Aquí paso la mayor parte del tiempo. Con Opus hago brainstorming, filtro ideas, profundizo en cuestiones técnicas que no domino y, sobre todo, tomo decisiones. Al empezar estudiamos qué hacen los agentes de referencia (Claude Code, Codex, OpenCode, Crush...) con una regla: no inventar. Si todos coinciden en algo, se copia; si difieren, se elige y se documenta por qué. Del chat salen el diseño, los hitos y los planes.

**2. Claude Code con Opus como orquestador, cuando hace falta.** Recibe el plan, lo convierte en un plan de implementación y reparte: qué hace Sonnet, qué hace torno y qué se puede paralelizar.

**3. Sonnet para las specs y lo complicado.** A partir del plan, Sonnet escribe las specs de cada tarea y se queda con las tareas más difíciles que le asigna Opus.

**4. torno con DeepSeek V4.1 Flash para el grueso.** Con una spec bien acotada, un modelo chino que cuesta céntimos por tarea implementa la mayor parte del código. Para los mensajes de commit, un modelo gratuito (Nemotron).

**5. Opus puntualmente para revisar.** En cuestiones concretas como la seguridad, o cuando quiero pulir mucho una parte y decido dedicarle deliberadamente más recursos para conseguir un resultado mejor.

Las specs no son un "haz X". Empiezan con las rutas que se pueden tocar, en un formato que un script puede comprobar. Este es el inicio real de la spec que añadió la detección de trampas:

```
paths: scripts/run-task.sh scripts/task-trailers.sh scripts/scripts_test.go scripts/*_test.sh docs/workflow.md
T232 scripts: cheat detection in run-task.sh
```

Después vienen el qué, el cómo, qué queda fuera de alcance y cuándo se considera terminada, siempre con la misma coletilla: cuando `make check` pase y la spec esté cubierta, resume y para.

Cada tarea corre en su propio **worktree de git**. Para paralelizar agentes, hoy lo considero obligatorio: cada tarea en su rama y su directorio, sin pisarse, y una **buena CI** que valide antes de integrar en `main`. Sin eso, varios agentes a la vez en el mismo directorio es pedir problemas.

Desde el 8 de diciembre, cada commit hecho por torno lleva en el mensaje el modelo, los turnos y el coste de la ejecución. Esa parte la puedo medir. Las cifras de esta tabla son solo de esas ejecuciones de torno, no de todo el proyecto:

| Métrica | Valor |
| --- | --- |
| Ejecuciones de torno con registro | 47 |
| Coste total de esas ejecuciones | **3,13 $** |
| Coste mediano por tarea | 0,05 $ |
| Tarea más cara | 0,29 $ (un visor de sesiones completo) |
| Verificación en verde al terminar | 45 de 47 |

La "verificación en verde" es el `make check` de todo el repositorio, ejecutado dentro del sandbox, junto con las comprobaciones de rutas y de trampas que explico más abajo.

Hay que ser honesto con dos cosas. La primera, el reparto: antes del 8 de diciembre no hay registro, así que no puedo decir qué porcentaje escribió cada modelo. El núcleo inicial es de Sonnet; la última fase la hizo casi entera DeepSeek a través de torno, con Sonnet para lo delicado. La segunda, el coste: esos 3 dólares son solo una parte pequeña. Lo que costó de verdad lo cuento en la siguiente sección.

Lo más llamativo para mí fue que los modelos baratos cumplieron. **Lo caro, en tiempo, no era escribir código, era escribir la spec.**

## Lo que costó de verdad

Todo lo que pasó por OpenRouter del 5 al 9 de diciembre suma **45,85 $**:

| Concepto | Coste |
| --- | --- |
| DeepSeek V4.1 Flash (desarrollo y evaluaciones) | 22,08 $ |
| Claude Sonnet 5.5 a través de torno | 12,54 $ |
| Otros modelos que evalué o probé (GLM, Gemini, Qwen, Kimi, MiniMax...) | 11,23 $ |

A eso hay que sumar mi suscripción de Claude, que es donde trabajaron Opus y Sonnet en el chat y en Claude Code. La agoté, y por eso aparece Sonnet en OpenRouter: quería probar torno con un modelo frontera y ya no me quedaba uso en la suscripción.

El dato que más me sorprendió al desglosarlo: **la mayor parte de lo que gasté en DeepSeek no fue implementar, fue evaluar**. El 8 y el 9 de diciembre son los únicos días con registro por tarea: DeepSeek costó 13,28 $, y las tareas de implementación registradas suman 3,13 $. Aunque hubiera alguna ejecución de desarrollo sin registro, la evaluación se lleva la mayoría.

Ahí es donde más esfuerzo pondría para mejorar. Las evaluaciones son necesarias (sin ellas no habría elegido bien el modelo ni habría descubierto que el evaluador fallaba), pero tienen que ser más eficientes para que cada dólar que se invierte en ellas se rentabilice: menos repeticiones donde no aportan y escenarios que discriminen de verdad.

## Mi experiencia con cada modelo

Con los modelos pequeños me llevé una sorpresa para bien en implementación. Con tareas acotadas, DeepSeek cerraba trabajo real del proyecto. No lo elegí por reputación: lo comparé con el evaluador que incluye torno, que lanza el agente sobre repositorios de prueba y lo corrige con tests ocultos.

En una primera prueba pequeña (3 escenarios, 3 pasadas por modelo) DeepSeek y GLM empataron a 8 de 9, Gemini 3 Flash se quedó en 4 de 9 a cinco veces el coste y Qwen3 Coder Next no aprobó ninguno. Con 9 ejecuciones un empate no dice nada, así que repetí entre los dos finalistas con 15 escenarios y 3 repeticiones cada uno:

| Modelo | Aprobados | Coste por tarea resuelta |
| --- | --- | --- |
| DeepSeek V4.1 Flash | 40/45 (89%) | 0,032 $ |
| GLM 5.3 Flash | 24/45 (53%) | 0,038 $ |

Aquí sí hay una diferencia clara: DeepSeek resuelve más y, por tarea resuelta, sale más barato.

Donde no rinden es en **seguridad**. Ahí los modelos pequeños se quedan cortos, y Sonnet rinde bien pero también comete errores. Mi recomendación, por lo que he visto: cualquier código que toque seguridad debería pasar al menos una vez por una revisión de Opus (o del mejor modelo que tengas a mano).

Lo digo con un ejemplo de este proyecto: los agujeros de seguridad que cuento más abajo los encontraron revisiones de Sonnet y de Opus, no los modelos pequeños que escribían el código.

El problema es que **las revisiones son caras**. Revisar bien implica leer mucho contexto con el modelo más caro, y eso se nota mucho más que los céntimos de la implementación. Cómo ahorrar ahí lo tengo pendiente; sospecho que pasa por un harness mejor, que decida qué revisar y con qué profundidad en lugar de hacerlo yo a ojo.

## Dónde delegué sin mirar

Esto fue deliberado. Si reviso cada diff, el cuello de botella soy yo, y la ventaja de los modelos baratos (que puedes lanzar muchas tareas por poco dinero) desaparece.

Así que delegué por completo:

- **Todo el código Go y los tests.** No los he leído.
- **Los detalles de implementación.** El orquestador los decidía siguiendo la práctica estándar y los dejaba anotados.
- **La documentación técnica**: arquitectura, contrato de la CLI y documentación de evaluación.

Y me reservé lo que no quería que se decidiera sin mí: **arquitectura, semántica de seguridad, formatos que persisten, dependencias, alcance y coste**. El proyecto tiene un registro con 99 decisiones, cada una con contexto, alternativas y motivo. **31 llevan mi nombre**; las demás las tomó el orquestador y yo solo las leí.

Lo importante no es la proporción, sino cuáles son esas 31: seguridad y sandbox, configuración, coste, alcance y proceso. Es decir, justo las categorías que me había reservado. El reparto funcionó como lo diseñé: el orquestador no se quedó con decisiones que tocaban a mí, y yo no me metí en ninguna línea de código.

## Cómo intenté no perderme

Delegar el código no significa perder el control del proyecto. Lo que hice fue cambiar dónde ejerzo ese control.

**1. Leer el porqué, no el código.** Mi interfaz con torno no es el código: son el registro de decisiones, el documento de diseño y la arquitectura. Si no entiendo una decisión, pregunto hasta entenderla; si no entiendo una función, la dejo estar.

**2. Unos pilares que filtran todo.** torno tiene cinco: seguro sin supervisión, coste mínimo por tarea verificada, medible, pequeño y entendible, y un contrato estable para scripts. La regla es que una funcionalidad que no refuerce un pilar no entra. Esto frenó muchas ideas, mías y de los modelos.

**3. Comprobaciones mecánicas, no mi lectura.** Si no reviso el código, algo tiene que revisarlo por mí:

- La verificación (`make check`) decide si una tarea está terminada, no lo que diga el modelo.
- Si un modelo modifica un test que su spec no menciona, la tarea falla automáticamente como posible trampa. Un modelo barato bajo presión puede intentar "arreglar" el test en lugar del código.
- Si toca ficheros fuera de las rutas de la spec, se detecta.

Lo medí después, sobre las 127 specs archivadas que tenían una línea `paths:`. De esas 127 tareas, **8 escribieron fuera de sus rutas**. Ninguna era una trampa. Cinco eran specs demasiado estrechas (normalmente faltaba el fichero de tests del paquete que se tocaba) y las otras tres tocaban documentación o la lista de tareas, que la spec no incluía. Es decir, el fallo estaba casi siempre en la spec, no en el modelo.

**4. Medir antes de opinar.** Ninguna optimización entraba sin demostrar en el evaluador que mejoraba algo. Así elegí los modelos, en lugar de fiarme de la reputación.

## Los riesgos

Ahora la parte que más me interesa contar, porque es la que no sale en las demos.

**Firmo código que no entiendo.** El sandbox de torno tuvo agujeros que yo no habría visto. Uno: protegía en solo lectura ciertos ficheros sensibles (`CLAUDE.md`, los workflows de GitHub Actions...), pero solo si ya existían. Un comando podía crearlos, y después otra herramienta los ejecutaría en mi máquina. Otro: la verificación (`make check`) ejecutaba fuera del sandbox los tests que el propio modelo había escrito, con red y con mis permisos. Ambos se arreglaron, pero los encontraron revisiones de Sonnet y Opus, no yo. En un proyecto personal es asumible; en uno real, no.

**El verde que no es verde.** La verificación automática es mi sustituto de leer el código, así que si miente no me entero. Y mintió dos veces:

- Quise medir cuántos turnos gastaba el modelo después de tener ya los tests en verde. En las sesiones del evaluador que analicé, **138 de 253 "primeros verdes" eran falsos**: `go test` diciendo "no test files" contaba como éxito. Corregí la regla antes de seguir midiendo. Esto no afecta al 45 de 47 de antes: aquella verificación corre los tests de todo el repositorio, no de un paquete suelto.
- Probé tres mejoras del agente. Al revisar los 37 fallos de la ejecución de referencia, **21 eran culpa del propio evaluador**: unos escenarios exigían un formato literal que el enunciado no pedía. Estaba juzgando al agente con un instrumento roto. Casi ninguno de los escenarios afectados estaba en la comparación de modelos.

**Iterar sin resolución.** Ya con el evaluador arreglado, ninguna de las tres mejoras mostró ganancia, y una lo empeoró. Con 19 escenarios, el instrumento no distingue cambios tan pequeños, así que decidí congelar torno en lugar de seguir ajustando el prompt a ciegas. Con IA es muy fácil seguir iterando indefinidamente porque cada vuelta es barata; parar requiere una regla explícita.

**El coste se mueve a ti.** Mi tiempo no se fue en el código: se fue en specs, en decisiones y en orquestar a mano (lanzar, mirar, cerrar). No ver qué tareas están corriendo ni qué pasa dentro de ellas fue lo más frustrante de todo el experimento.

**El alcance se estira.** Uno de los pilares era "legible en una tarde". A las 16.000 líneas ya no se sostenía y lo cambiamos por "pequeño y entendible". Cuando escribir código cuesta céntimos, crecer es tan fácil que el tamaño deja de frenarte solo.

## Lo que me pararía a entender si fuera un proyecto real

Si torno dejara de ser un experimento y otras personas fueran a depender de él, hay partes que no delegaría sin entenderlas a fondo:

- **El sandbox.** Es la frontera de seguridad real: el agente ejecuta comandos sin pedir permiso porque el sandbox los contiene. Si falla, todo lo demás da igual. Y ya demostró que puede tener agujeros sutiles.
- **La evaluación.** Decide qué modelos uso y si un cambio mejora algo. Ya me engañó dos veces; un instrumento en el que no confías no sirve de nada.
- **Los permisos y cuándo se para el agente.** Qué puede hacer sin preguntar y qué hace cuando se atasca. Es lo que separa un agente desatendido útil de uno que quema dinero o rompe cosas.

El resto (el cliente HTTP, el formato de las sesiones, la salida por terminal) lo seguiría delegando sin problema. Si se rompe, se nota enseguida y no hace daño.

## Conclusiones

El experimento salió bien. torno funciona con modelos baratos y se usó para construirse a sí mismo. Mezclar modelos frontera para decidir y revisar con modelos baratos para escribir funciona si la tarea está bien acotada.

Del primer objetivo, entender cómo funciona un agente, me llevo el diseño, no el código. Un agente de código es un bucle sencillo (llamar al modelo, ejecutar herramientas, repetir) rodeado de decisiones difíciles: cuándo pararlo si nadie mira, qué puede hacer sin preguntar y dónde está la frontera real. En torno esa frontera es el sandbox; las reglas de permisos solo sirven para preguntar menos. Eso lo decidí yo, y es lo que más me ha servido para entender los agentes que uso a diario.

Lo que me llevo es más sobre el proceso que sobre el agente:

- **Puedes no leer el código si sabes qué controlas en su lugar.** En mi caso: decisiones, specs y comprobaciones automáticas.
- **Esas comprobaciones pasan a ser lo crítico.** Si delegas en ellas, tienes que vigilarlas más que al código.
- **Delegar sin mirar es una decisión, no una dejadez.** Funciona si eliges qué partes no vas a mirar y cuáles sí.
- **Lo barato es escribir; lo caro es decidir, revisar y medir.** Las evaluaciones y las revisiones son donde me queda más por optimizar.

Desarrollo con IA desde 2023, y mi percepción, sin datos que la respalden, es que hace uno o dos años no habría podido hacer este experimento de esta forma.

Lo siguiente es resolver lo que más me dolió: orquestar tareas a mano y el coste de revisar y evaluar. Probablemente con un harness propio. Pero eso es otro artículo.

El código está en [GitHub](https://github.com/edunavata/torno) con licencia MIT. Si te interesa el porqué de cada decisión, empieza por `docs/decisions.md`.
