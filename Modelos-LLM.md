# Tabla comparativa de modelos LLM

| Modelo | Tipo | Proveedor | Coste relativo* | Fortalezas | Limitaciones | Usos ideales |
|---|---|---|---:|---|---|---|
| GPT-4.1 x0 | Frontera | OpenAI | Bajo (x0) | Procesamiento general, calidad decente | Muy básico para tareas complejas | Chat simple, pruebas |
| GPT-4o x0 | Frontera | OpenAI | Bajo (x0) | Interacciones multimodales | No competitivo vs generación moderna | Automatizaciones ligeras |
| GPT-5-mini x0 | Ligero | OpenAI | Bajo (x0) | Económico y rápido | Menor razonamiento profundo | Aplicaciones de alto volumen |
| Claude Haiku 4.5 x0.33 | Ligero | Anthropic | Muy bajo (x0.33) | Muy barato para flujos altos | Menor profundidad | Chat alto volumen, QA simple |
| Claude Opus 4.5 x3 | Frontera | Anthropic | Alto (x3) | Razonamiento complejo y agentes | Coste alto por token | Investigación profunda |
| Claude Opus 4.6 x3 | Frontera | Anthropic | Alto (x3) | Razonamiento top y contexto grande | Coste premium | Planificación avanzada |
| Claude Sonnet 4 x1 | Medio | Anthropic | Medio(x1) | Medio | No tan potente como Opus | Tareas generales |
| Claude Sonnet 4.5 x1 | Medio | Anthropic | Medio(x1) | Gran equilibrio calidad/coste | Profundidad menor que Opus | Código y planificación |
| Claude Sonnet 4.6 x1 | Medio | Anthropic | Medio(x1) | Potente y más barato que Opus | Menos potencia máxima | Uso general y agentes |
| Gemini 2.5 Pro x1 | Frontera | Google | Medio(x1) | Buen contexto y multimodalidad | Latencia variable | Docs grandes, contextos largos |
| Gemini 3 Flash x0.33 | Ligero | Google | Muy bajo (x0.33) | Super rápido | Menor potencia lógica | Interfaces de alta velocidad |
| Gemini 3 Pro x1 | Frontera | Google | Medio(x1) | Excelente rendimiento general | Coste medio | Tareas generales avanzadas |
| Gemini 3.1 Pro x1 | Frontera | Google | Medio(x1) | Mejoras en razonamiento/velocidad | Todavía medio coste | Integración en agentes |
| GPT-5.1 x1 | Frontera | OpenAI | Medio(x1) | Generación potente | Coste API estándar | Contenido avanzado |
| GPT-5.1-Codex x1 | Frontera | OpenAI | Medio(x1) | Codificación precisa | Coste medio | Generación de código |
| GPT-5.1-Codex-Max x1 | Frontera | OpenAI | Medio(x1) | Máximo rendimiento de Codex | Coste medio | Proyectos de software |
| GPT-5.1-Codex-Mini x0.33 | Ligero | OpenAI | Muy bajo (x0.33) | Codificación económica | Rendimiento menor | Automatizaciones de código |
| GPT-5.2 x1 | Frontera | OpenAI | Medio(x1) | Potente capacidades generales | Coste medio | NLP avanzado |
| GPT-5.2-Codex x1 | Frontera | OpenAI | Medio(x1) | Codificación fuerte | Coste medio | Sistemas de desarrollo |
| GPT-5.3-Codex x1 | Frontera | OpenAI | Medio(x1) | Codificación líder | Coste medio | Desarrollo, automatización |
| Grok Code Fast 1 x0.25 | Ligero | xAI | Muy bajo (x0.25) | Code rápido y barato | Potencia limitada | Code snippets y QA |

# Comparacion GPT-5.3-Codex y Claude Opus 4-6

| Característica                           | GPT‑5.3‑Codex                        | Claude Opus 4.6                              |
| ---------------------------------------- | ------------------------------------ | -------------------------------------------- |
| Tipo                                     | Frontera, especializado en código    | Frontera, razonamiento/planning              |
| Proveedor                                | OpenAI                               | Anthropic                                    |
| Coste relativo estimado                  | Medio(x1)                          | Alto (x3)                                   |
| Rendimiento en codificación              | Excelente, optimizado a fines de dev | Bueno, pero no especializado                 |
| Rendimiento en planificación / reasoning | Alto, pero no top                    | Muy alto, punta en planificación             |
| Context window                           | Amplio (~400K tokens usual)          | Muy amplio (hasta ~1M en beta) |
| Latencia / velocidad                     | Buena                                | Más lento por coste y razonamiento           |
| Escalabilidad                            | Alta y coste moderado                | Potente pero caro                            |
| Recomendado para…                        | Automatización de código, copilots   | Agentes complejos, workflows, planificación  |

