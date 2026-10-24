# Brainstorm

## Decisiones tomadas — 2026-08-30

- La conferencia objetivo es Nerdearla Argentina 2026.
- El camino principal usa Python, Strands y Amazon Bedrock.
- Ollama se ofrece como provider alternativo, no como requisito.
- El material se organiza en checkpoints acumulativos descargables.
- La agenda se importa desde la API de Backstage de Nerdearla.
- Se versiona un snapshot para tolerar mala conectividad durante el evento.
- Los primeros tres checkpoints son: hello agent, datos y custom tools.
- La planificación personal, memoria, observabilidad y multi-agent se agregan
  después de validar el núcleo.

La primera iteración ejecutable está documentada en [SPIKE.md](SPIKE.md).

## Restricción principal

El proyecto debe poder construirse durante el workshop y empezar a usarse en
esa misma conferencia. Conviene aprovechar datos disponibles para todos:
agenda, salas, speakers, intereses y notas. Debe evitar credenciales complejas,
hardware especial e integraciones privadas o frágiles.

La tesis narrativa propuesta es:

> No vamos a construir un chatbot sobre la conferencia. Vamos a construir un
> agente que conoce la agenda, entiende tus intereses, usa herramientas y
> mantiene memoria durante todo el evento.

## Ideas candidatas

### 1. Conference Copilot: agenda personal inteligente

El participante carga el programa y describe sus intereses:

> Me interesan Kubernetes, seguridad y agentes. No quiero perderme la charla
> de Pablo y necesito una pausa para almorzar.

El agente:

- consulta sesiones mediante una tool;
- detecta superposiciones;
- arma una agenda personalizada;
- explica por qué recomienda cada charla;
- replanifica ante cancelaciones o cambios;
- exporta un archivo `.ics`.

**Conceptos de Strands:** custom tools, structured output, estado,
planificación y generación de artefactos.

**Riesgo:** sin suficiente interacción podría parecer solamente un modelo
leyendo un JSON.

### 2. Hallway Matchmaker: encontrá con quién hablar

Cada participante carga un perfil breve:

- tecnologías que usa;
- qué está aprendiendo;
- qué puede enseñar;
- qué problema quiere resolver.

El agente encuentra personas compatibles, explica el match, propone preguntas
para romper el hielo y busca momentos libres compartidos.

**Conceptos de Strands:** búsqueda semántica, tools, datos estructurados y
personalización.

**Riesgo:** necesita masa crítica de perfiles. El workshop podría crear una red
pequeña con sus propios asistentes.

### 3. Talk Scout: decidí si vale la pena entrar

El usuario fotografía o pega el título, abstract y perfil del speaker. El
agente devuelve:

- nivel estimado;
- conocimientos previos recomendados;
- temas que probablemente se cubran;
- preguntas útiles;
- compatibilidad con sus objetivos.

**Conceptos de Strands:** entrada multimodal, tools de agenda y memoria.

**Riesgo:** puede resultar demasiado corto como proyecto central.

### 4. Conference Memory: convertí notas caóticas en conocimiento

Durante una charla, el usuario escribe notas sueltas:

```text
ebpf
falco runtime security
preguntar diferencia con auditd
repo del speaker
```

El agente:

- identifica la charla;
- organiza las notas;
- separa conceptos, enlaces, herramientas y pendientes;
- relaciona ideas entre sesiones;
- genera un resumen diario;
- produce una lista de cosas para probar después del evento.

También puede responder preguntas transversales:

> ¿Qué dijeron hoy sobre observabilidad y en qué se contradijeron las charlas?

**Conceptos de Strands:** sesiones, memoria, persistencia, tools y síntesis de
múltiples documentos.

**Ventaja:** conserva valor después de que termina la conferencia.

### 5. Speaker Question Coach

El usuario explica informalmente qué quiere preguntar. El agente:

- elimina contexto innecesario;
- formula una pregunta concreta y breve;
- comprueba si el abstract ya la responde;
- adapta el nivel técnico;
- prepara una repregunta.

Ejemplo:

> Quiero preguntarle si el benchmark contempla cold starts, pero sin quedar
> como un pelotudo hostil.

**Conceptos de Strands:** prompting, contexto, personalidad y structured
output.

**Uso sugerido:** tool dentro de un proyecto mayor, no proyecto central.

### 6. Conference Quest: gamificación técnica

El agente crea misiones personalizadas:

- asistir a una charla fuera de la especialidad del usuario;
- conocer personas con conocimientos complementarios;
- encontrar una herramienta nueva;
- formular una pregunta;
- resumir una charla en tres frases.

Las misiones siguientes se adaptan según la evidencia aportada.

**Conceptos de Strands:** estado persistente, reglas, tools y decisiones
dinámicas.

**Riesgo:** puede parecer una activación promocional si la ejecución no es
sobria.

### 7. Live Conference Concierge

Un agente integral con tools como:

- `search_talks`
- `build_schedule`
- `find_free_slot`
- `save_note`
- `summarize_talk`
- `prepare_question`
- `export_calendar`

Durante el workshop empieza como buscador de agenda y progresivamente se
convierte en copiloto personal.

Demo final posible:

> Tengo libre hasta las cuatro. Buscá una charla intermedia sobre seguridad,
> decime dónde queda, preparame tres conceptos previos y agregala a mi agenda.
> Después guardá que quiero preguntarle al speaker por eBPF.

**Ventaja:** muestra un agente real y cohesivo, no una colección de snippets.

## Ranking actual

1. Conference Copilot + Conference Memory
2. Live Conference Concierge
3. Hallway Matchmaker
4. Talk Scout
5. Speaker Question Coach
6. Conference Quest

## Propuesta de dirección

Combinar **Conference Copilot** y **Conference Memory**:

- **Antes de una charla:** organiza la agenda y prepara contexto.
- **Durante:** captura y estructura notas.
- **Después:** resume, conecta ideas y genera acciones.

Nombres tentativos:

- Confy
- TalkTrack
- Conference Copilot
- Nerdearla Copilot, si el proyecto queda ligado a un evento específico

## Alcance posible para 90 minutos

### Construido en vivo

- agente básico;
- importación/consulta de agenda;
- recomendación personalizada;
- captura y organización de notas;
- sesión y estado.

### Código preparado previamente

- importador del programa;
- dataset de ejemplo;
- interfaz CLI o web mínima;
- scripts de instalación y verificación.

### Bonus

- exportación `.ics`;
- Question Coach;
- memoria entre charlas;
- dos agentes: planificador y curador de notas;
- observabilidad y evaluación.

## Decisiones abiertas

- ¿CLI, TUI o web?
- ¿Programa real de la conferencia o dataset ficticio compatible?
- ¿Cómo obtener/importar la agenda oficial?
- ¿Persistencia en JSON, SQLite o una session store de Strands?
- ¿Bedrock obligatorio o provider alternativo para quienes no tengan AWS?
- ¿Proyecto genérico o personalizado para una conferencia concreta?
- ¿El workshop incluye multi-agent o queda como demo final?
- ¿Qué parte debe seguir funcionando sin conexión estable a internet?

## Próximo paso sugerido

Elegir una conferencia y conseguir su agenda en un formato procesable. Después
hacer un spike con tres operaciones:

1. buscar charlas;
2. recomendar una agenda sin solapamientos;
3. guardar y recuperar notas asociadas a una charla.

Si ese flujo es útil y visual, construir el workshop y el video sobre la misma
aplicación.
