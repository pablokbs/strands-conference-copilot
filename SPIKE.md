# Spike inicial

## Veredicto: VALIDATED

**Pregunta:** ¿podemos construir un tutorial progresivo de Strands que use la
agenda real de Nerdearla, funcione sin conexión después de importar los datos
y permita elegir entre Bedrock y Ollama?

## Evidencia

- Strands `1.54.0` se instaló desde cero en un virtualenv.
- El provider de Bedrock y el provider de Ollama importaron correctamente.
- El importador descargó y validó 135 sesiones reales.
- La CLI filtró sesiones por texto, fecha, track y modalidad.
- Las tools cargaron el snapshot y quedaron registradas en Strands.
- Tres pruebas deterministas pasaron correctamente.
- Una caída simulada de la API devolvió error sin sobrescribir el snapshot.

Comandos usados:

```bash
python 02-schedule-data/refresh_schedule.py
python 02-schedule-data/schedule.py stats
python -m unittest discover -s tests -v
```

## Qué funcionó

- La API entrega campos suficientes para búsquedas y planificación.
- El snapshot evita depender del HTML, CORS, Cloudflare y Wi-Fi.
- Strands permite cambiar de provider sin alterar el agent loop ni las tools.
- La progresión datos deterministas → tools → agente es pedagógicamente clara.

## Qué falló o sorprendió

- El único Ollama disponible durante la prueba fue `qwen3.5:0.8b` ejecutándose
  en CPU. Con thinking habilitado consumió el presupuesto en razonamiento y no
  respondió dentro de 90 segundos.
- Con `additional_args={"think": False}`, Strands respondió en 8 segundos.
  Sin embargo, el modelo ignoró parte del system prompt y no invocó las tools
  de agenda ante una pregunta que requería buscarlas.
- La integración con Ollama está validada; una experiencia de workshop útil
  requiere un modelo con mejor tool calling, al menos 4B y hardware apropiado.
- El endpoint de Nerdearla parece interno y no documentado. El snapshot no es
  opcional: es parte del diseño de resiliencia.
- No había un linter de Markdown instalado en el host; la validación de
  Markdown queda pendiente para una iteración posterior.

## Recomendación

Continuar con Bedrock como ruta principal. Antes de prometer Ollama en vivo,
probar `qwen3:4b` o superior con las dos tools del checkpoint 03. El próximo
checkpoint debe implementar detección determinista de conflictos y agenda
personal; el LLM debe elegir y explicar, no calcular solapamientos por intuición.
