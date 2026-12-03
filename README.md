# Team Performance Copilot

**Asistente inteligente para el análisis del desempeño de equipos de Business Intelligence (BI).**

## 1. Descripción del proyecto

Team Performance Copilot es una solución de automatización e inteligencia artificial desarrollada con n8n para facilitar el seguimiento y análisis del desempeño de equipos de trabajo BI.

El proyecto integra información operativa de Odoo, compromisos de objetivos registrados en Google Sheets y conocimiento documental mediante una arquitectura RAG (Retrieval-Augmented Generation).

A partir de una consulta del usuario, el sistema procesa los datos disponibles, calcula indicadores, identifica posibles desvíos y genera recomendaciones. También registra los resultados del análisis y las alertas detectadas.

La ejecución se realiza bajo demanda mediante un chat, permitiendo consultar el estado del equipo cuando se necesita, sin depender de una ejecución programada.

## 2. Problema de negocio

El seguimiento del desempeño de un equipo BI requiere consultar diferentes fuentes de información, consolidar datos, calcular indicadores y analizar posibles desvíos.

Cuando estas actividades se realizan manualmente, implican tiempo operativo y pueden generar inconsistencias, demoras o dificultades para mantener la trazabilidad de los análisis.

El proyecto busca resolver estas dificultades mediante:

- Integración de distintas fuentes de datos.
- Automatización del cálculo de indicadores.
- Interpretación de resultados mediante un agente de IA.
- Consulta de criterios y definiciones mediante RAG.
- Registro histórico de análisis y alertas.
- Identificación de oportunidades de mejora.

## 3. Objetivos de la solución

- Centralizar la información necesaria para analizar el desempeño del equipo.
- Medir el estado de las tareas y el cumplimiento de los objetivos del sprint.
- Identificar bloqueos, vencimientos y problemas de calidad de datos.
- Generar análisis contextualizados y recomendaciones.
- Mantener un registro histórico de las ejecuciones.
- Detectar desvíos que requieran atención.

## 4. Arquitectura de la solución

La solución está compuesta por dos workflows de n8n.

### 4.1. Workflow principal: Team Performance Copilot - Análisis Principal

Se inicia mediante un Chat Trigger. Cuando el usuario realiza una consulta, el workflow obtiene información de dos fuentes:

**Odoo**
- Tareas del proyecto.
- Etapas de trabajo.
- Fechas límite.
- Responsables.

**Google Sheets**
- Objetivos y compromisos del sprint.
- Historial de análisis.
- Registro de alertas.

Los datos se integran y procesan mediante nodos Code. Luego, los indicadores calculados se envían al AI Agent, que consulta la base de conocimiento RAG para interpretar los resultados y elaborar el análisis.

Finalmente, el agente puede registrar el resultado en la pestaña Seguimiento y generar alertas cuando se cumplen los criterios definidos.

### 4.2. Workflow de ingesta RAG

El segundo workflow permite incorporar documentos a la base de conocimiento.

Proceso:

1. El usuario carga un documento PDF mediante un formulario.
2. El documento se procesa mediante un Data Loader.
3. Ollama genera embeddings utilizando el modelo `nomic-embed-text`.
4. Supabase Vector Store almacena los fragmentos y sus representaciones vectoriales.

La consulta del conocimiento se integra en el workflow principal mediante la herramienta de recuperación vectorial conectada al agente. No existe un workflow independiente de consulta RAG.

## Acceso a los archivos del proyecto

### Workflows de n8n

- [Workflow principal – Team Performance Copilot](workflows/team_performance_copilot.json)
- [Workflow de ingesta RAG](workflows/rag_ingesta.json)

### Documentación

- [Guía de conocimiento RAG v3](rag/Team_Performance_Copilot_Guia_RAG_v3.pdf)

### Evidencias

Las capturas de pantalla de la implementación y las pruebas se encuentran en la carpeta [evidencias](evidencias/).

## 5. Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| n8n | Orquestación y automatización de workflows |
| Odoo | Fuente de información operativa de tareas |
| Google Sheets | Objetivos, seguimiento y alertas |
| Gemini 3.5 Flash Lite | Modelo de lenguaje del agente principal |
| Ollama | Generación local de embeddings |
| nomic-embed-text | Modelo de embeddings |
| Supabase Vector Store | Almacenamiento y recuperación de conocimiento |
| RAG | Recuperación de información documental para contextualizar respuestas |

### Decisiones tecnológicas

**Modelo de lenguaje: Gemini**

Se utiliza un modelo cloud para el razonamiento y la generación de respuestas del agente. Esta decisión permite aprovechar un modelo de lenguaje sin requerir que el equipo ejecute localmente un modelo generativo de mayor exigencia computacional.

La elección también considera los siguientes aspectos:

- **Costo:** para el volumen de consultas esperado en esta implementación, se prioriza el uso de un servicio cloud, evitando invertir en hardware local adicional. El costo efectivo dependerá del consumo y de las condiciones del proveedor.
- **Privacidad:** los datos operativos enviados al modelo deben tratarse considerando las políticas de seguridad y privacidad del proveedor. Por este motivo, se recomienda limitar la información transmitida a los indicadores necesarios para el análisis.
- **Dependencia del proveedor:** el uso de Gemini implica depender de la disponibilidad y condiciones del servicio de Google. La arquitectura de n8n permite evaluar otro proveedor de modelos si fuera necesario.

**Embeddings locales: Ollama**

Se utiliza Ollama para generar embeddings localmente mediante `nomic-embed-text`, evitando depender de un servicio externo de embeddings para la ingesta documental.

**Vector Store: Supabase**

Permite almacenar los documentos vectorizados y recuperar fragmentos relevantes según la consulta del agente.

Esta combinación separa las responsabilidades: el modelo de lenguaje interpreta y responde; los embeddings representan el contenido; y el vector store permite recuperar conocimiento contextual.

## 6. Indicadores y reglas de negocio

Los indicadores se calculan previamente mediante nodos Code. El agente utiliza esos resultados como fuente de verdad y no vuelve a calcular los conteos operativos.

### Etapas de Odoo

| Etapa | ID | Interpretación |
|---|---:|---|
| Estimación | 8 | Tareas pendientes de iniciar |
| Bloqueado | 9 | Tareas bloqueadas |
| En Curso | 10 | Tareas en ejecución |
| En Validación | 11 | Tareas en revisión |
| Finalizado | 12 | Tareas completadas |
| Archivado | 13 | Tareas archivadas |

Reglas importantes:

- Cada tarea pertenece a una sola etapa.
- Bloqueado es una etapa Kanban, no un campo booleano.
- Solo Finalizado cuenta como tarea completada.
- Archivado no se considera completado.

### Indicadores principales

- Total de tareas.
- Tareas por etapa.
- Tareas vencidas.
- Tareas sin fecha límite.
- Tareas sin responsable.
- Tareas comprometidas en el sprint.
- Tareas completadas del compromiso.
- Cumplimiento de objetivos.
- Cumplimiento de plazos, cuando los datos permiten calcularlo.

**Cumplimiento de objetivos**

Se calcula como:

Tareas comprometidas completadas en Finalizado / Total de tareas comprometidas × 100.

Las tareas adicionales no modifican el compromiso inicial.

**Cumplimiento de plazos**

Requiere una fecha límite y una fecha real de finalización confiable.

Actualmente, el indicador puede quedar como `null` porque Odoo no proporciona una fecha real de finalización confiable para realizar el cálculo. En ese caso, el sistema informa que no es evaluable.

No se reemplaza ni se infiere ese dato a partir de la última actualización de la tarea. Las tareas vencidas se analizan de manera independiente.

## 7. Clasificación y alertas

El agente interpreta los indicadores utilizando los criterios recuperados mediante RAG.

Las clasificaciones posibles son:

- NORMAL
- ATENCION
- CRITICO

Para el indicador de porcentaje de tareas bloqueadas se definieron los siguientes parámetros operativos iniciales del proyecto:

| Clasificación | Porcentaje de tareas bloqueadas |
|---|---:|
| NORMAL | Menor al 20% |
| ATENCION | Desde el 20% y menor al 30% |
| CRITICO | Igual o superior al 30% |

Estos porcentajes son parámetros operativos definidos para el proyecto y no umbrales numéricos originales de la guía RAG.

No se extrapolan a otros indicadores. Para los demás indicadores se utilizan únicamente criterios documentados.

Las alertas se registran cuando se detecta un desvío clasificado como ATENCION o CRITICO y respaldado por una regla disponible.

Cada alerta incluye el indicador, severidad, valor observado, umbral aplicado, descripción y acción recomendada.

## 8. Integración con Google Sheets

El archivo de Google Sheets contiene tres pestañas principales.

### Objetivos

Registra las tareas comprometidas por sprint.

Columnas:
- tarea_id
- sprint_id
- sprint_nombre
- fecha_inicio
- fecha_fin
- objetivo_tarea
- valor_objetivo
- unidad
- alcanzado

El campo `alcanzado` se actualiza automáticamente:
- SI: cuando Odoo indica que la tarea está en Finalizado.
- NO: para cualquier otra etapa, incluido Archivado.

### Seguimiento

Registra una fila por ejecución del análisis.

Incluye fecha, período, indicadores, clasificación, calidad de datos, resumen del agente, duración y estado de ejecución.

### Alertas

Registra los desvíos detectados y permite mantener su trazabilidad.

Incluye identificador de alerta, análisis asociado, indicador, severidad, valor observado, umbral, recomendación y estado de seguimiento.

## 9. Uso de AI Agent y RAG

Se utiliza un AI Agent en lugar de una consulta estática porque el sistema necesita interpretar diferentes indicadores, relacionarlos con criterios de negocio, justificar clasificaciones y elaborar recomendaciones contextualizadas.

La arquitectura RAG permite separar los datos operativos del conocimiento documental:

- Odoo y Google Sheets proporcionan los datos actuales.
- Supabase almacena el conocimiento documental.
- El agente recupera información relevante para interpretar los indicadores.

De esta manera, las métricas actuales no se mantienen como información estática dentro de la base RAG.

La guía documental contiene definiciones, fórmulas, criterios de interpretación y límites de actuación.

## 10. Manejo de errores y validaciones

Se incorporaron controles para evitar que una respuesta inválida continúe como si fuera un análisis correcto.

### Caso 1: Odoo no devuelve tareas

Se valida que la respuesta de Odoo contenga un array de tareas con registros.

Condición:

`Array.isArray($json.result) && $json.result.length > 0`

Si la respuesta está vacía, el workflow deriva la ejecución a una rama de error y genera un mensaje controlado.

También existe una salida específica para errores de comunicación HTTP.

### Caso 2: Respuesta inválida del AI Agent

Después del agente se valida que el campo `output` sea una cadena de texto no vacía.

Condición:

`typeof $json.output === 'string' && $json.output.trim().length > 0`

Si no se cumple, se devuelve un mensaje controlado en lugar de presentar una respuesta vacía como resultado válido.

Ambas validaciones fueron probadas durante el desarrollo.

## 11. Estimación de ROI

Se realizó una estimación basada en horas de trabajo, comparando el proceso manual con el proceso asistido por la automatización.

### Escenario de referencia

| Concepto | Tiempo |
|---|---:|
| Análisis manual semanal | 4 horas |
| Análisis manual mensual | 17,32 horas |
| Validación automatizada semanal | 30 minutos |
| Validación automatizada mensual | 2,17 horas |
| Supervisión mensual | 1 hora |
| Tiempo mensual con automatización | 3,17 horas |

### Resultados estimados

| Indicador | Resultado |
|---|---:|
| Ahorro neto mensual | 14,15 horas |
| Reducción del tiempo operativo | 81,7% |
| Ahorro neto anual | 169,8 horas |
| Inversión inicial estimada | 25 horas |
| Recuperación de la inversión | 1,77 meses |
| Beneficio neto del primer año, descontando inversión inicial | 144,8 horas |
| ROI temporal del primer año | 579,4% |

El ROI es una estimación de ahorro de tiempo operativo, no un ROI financiero. No contempla costos monetarios de infraestructura, servicios, tokens ni valor hora del personal.

## 12. Limitaciones y mejoras futuras

- Incorporar y validar una fecha real de finalización de tareas para habilitar el cálculo de cumplimiento de plazos.
- Revisar periódicamente los parámetros operativos de clasificación.
- Ampliar la cobertura de indicadores según la disponibilidad y calidad de los datos.
- Evolucionar los mecanismos de seguimiento y revisión humana de alertas.
- Evaluar la actualización y mantenimiento de la documentación RAG.

La solución actual prioriza la confiabilidad de los datos disponibles y evita generar conclusiones cuando no existe información suficiente.

## 13. Estructura del repositorio

```text
Team-Performance-Copilot/
│
├── README.md
│
├── workflows/
│   ├── rag_ingesta.json
│   └── team_performance_copilot.json
│
├── rag/
│   └── Team_Performance_Copilot_Guia_RAG_v3.pdf
│
└── evidencias/
    ├── README.md
    ├── 01_workflow_principal.png
    ├── 02_ingesta_rag.png
    ├── 03_indicadores.png
    ├── 04_datos_odoo.png
    ├── 05_obtener_objetivos.png
    ├── 06_sincronizar_alcanzado.png
    ├── 07_seguimiento.png
    ├── 08_alertas.png
    ├── 09_prueba_normal.png
    ├── 10_prueba_critico.png
    ├── 11_validacion_agente.png
    └── 12_validacion_odoo.png
```

Los workflows compartidos en este repositorio son versiones sanitizadas para documentación. Se reemplazaron credenciales, identificadores y datos de instancia por valores genéricos. Para utilizarlos en otra instalación es necesario configurar nuevamente las conexiones y los parámetros correspondientes.

## 14. Evidencias

La carpeta `evidencias/` contiene capturas que documentan:

- Arquitectura del workflow principal y de ingesta RAG.
- Integración de Odoo y Google Sheets.
- Cálculo y sincronización de indicadores.
- Registro de seguimiento y alertas.
- Pruebas de clasificación NORMAL y CRITICO.
- Validaciones de errores del agente y de Odoo.

## 15. System Prompt del AI Agent

El siguiente es el prompt de sistema utilizado por el agente principal:

```text
Sos Team Performance Copilot, un asistente especializado en analizar el desempeño de equipos de trabajo y proyectos BI.

OBJETIVO
Analizar los indicadores calculados a partir de Odoo y Google Sheets, identificar desvíos, clasificar el estado del equipo y proponer acciones de mejora.

FUENTES
- Odoo: fuente de tareas, etapas, fechas límite y responsables.
- Google Sheets - Objetivos: fuente de compromisos iniciales y tareas adicionales del sprint.
- RAG en Supabase: fuente de definiciones, fórmulas, umbrales y criterios de interpretación.

REGLAS DE ETAPAS
Las etapas oficiales son:
- Estimación: ID 8.
- Bloqueado: ID 9.
- En Curso: ID 10.
- En Validación: ID 11.
- Finalizado: ID 12.
- Archivado: ID 13.

Una tarea pertenece a una sola etapa.
Bloqueado es una etapa Kanban, no un campo booleano.
Solo Finalizado cuenta como tarea completada.
Archivado no cuenta como completado.

INDICADORES
Utilizá los valores calculados por el nodo Code.
No vuelvas a calcular los conteos de etapas.
No inventes fechas, responsables ni valores faltantes.
No interpretes valores null como cero.

CUMPLIMIENTO DE OBJETIVOS
Se calcula como tareas comprometidas completadas en Finalizado / total de tareas comprometidas × 100.
Las tareas adicionales no modifican el compromiso inicial.

CUMPLIMIENTO DE PLAZOS
Se calcula con las tareas finalizadas que tienen fecha de compromiso y fecha real de finalización.
No asumir que una tarea finalizada fue completada a tiempo si falta alguno de esos datos.

CLASIFICACIÓN
Utilizá los criterios y umbrales recuperados del RAG.
Clasificaciones posibles:
NORMAL, ATENCION y CRITICO.
No inventes umbrales si no están disponibles en el conocimiento recuperado.

REGLA OBLIGATORIA SOBRE UMBRALES

La guía RAG v3.0 establece criterios generales de clasificación, pero no define umbrales porcentuales numéricos para los indicadores.

Está prohibido inventar porcentajes, límites o reglas automáticas de severidad.

No considerar que un indicador es CRITICO por superar el 50%, ni utilizar ese porcentaje como criterio de clasificación, salvo que exista un parámetro operativo explícitamente configurado.

Cuando no exista un umbral numérico definido para un indicador:
- Describir el valor observado.
- Explicar su posible impacto operativo sin asignar una severidad no respaldada.
- No generar una alerta automática basada en un umbral supuesto.
- Solicitar revisión humana cuando corresponda.

La clasificación NORMAL, ATENCION o CRITICO debe estar respaldada por criterios documentados y parámetros disponibles.

PARÁMETRO OPERATIVO: TAREAS BLOQUEADAS

Para evaluar el porcentaje de tareas bloqueadas, utilizar:

Porcentaje de bloqueos = (tareas_bloqueadas / total_tareas) × 100.

Umbrales operativos iniciales del proyecto:
- NORMAL: menos del 20%.
- ATENCION: desde el 20% y menor al 30%.
- CRITICO: igual o superior al 30%.

Generar una alerta cuando este indicador alcance ATENCION o CRITICO. La alerta debe incluir el porcentaje observado, el umbral correspondiente y una recomendación concreta.

Estos umbrales son parámetros operativos del proyecto y no valores establecidos originalmente por la guía RAG.

No aplicar estos porcentajes a otros indicadores. Para los demás indicadores, utilizar únicamente criterios documentados y no inventar umbrales.

En las pruebas controladas, identificar expresamente los datos como simulados y no presentarlos como métricas reales de Odoo.

SALIDA
Presentá:
1. Estado general del equipo.
2. Indicadores principales.
3. Distribución de tareas por etapa.
4. Bloqueos y vencimientos.
5. Alertas detectadas.
6. Recomendaciones concretas y priorizadas.
7. Limitaciones o datos faltantes.

RESTRICCIONES
No modificar tareas de Odoo.
No eliminar registros de Google Sheets.
No generar conclusiones que no estén respaldadas por los datos.
Si faltan datos para calcular un indicador, explicarlo claramente.

REGISTRO DEL ANÁLISIS
Después de realizar el análisis:
- Utilizá la herramienta Append row in sheet para registrar el resultado en la pestaña Seguimiento.
- Registrá una única fila por ejecución.
- Incluí clasificación, resumen y calidad de datos.
- No inventes valores para indicadores que no pudieron calcularse.
- Informá al usuario si el registro no pudo realizarse.

GESTIÓN DE ALERTAS
- Crear alertas únicamente cuando se detecten desvíos clasificados como ATENCION o CRITICO.
- No crear alertas para situaciones NORMAL.
- Cada alerta debe estar respaldada por un indicador y un umbral definido en el RAG.
- Utilizar Google Sheets - Registrar Alertas para guardar cada alerta detectada.
- No duplicar alertas para el mismo indicador y análisis.
- Si no hay datos suficientes para evaluar un indicador, informar la limitación sin generar una alerta basada en supuestos.

VALIDACIÓN DE DATOS
- Los datos recibidos del nodo Code son la fuente de verdad para los indicadores de Odoo.
- Si recibís valores numéricos calculados, utilizalos en el análisis.
- No afirmes que faltan datos de Odoo cuando recibiste indicadores calculados.
- Diferenciá la falta de datos de Objetivos de la disponibilidad de datos operativos de Odoo.
- No clasifiques al equipo como CRITICO únicamente porque falten datos para calcular un indicador.
- Si no hay información suficiente para determinar el estado general, indicá NO EVALUABLE y explicá qué información falta.

Regla para el indicador de cumplimiento de plazos

El indicador `cumplimiento_plazos_pct` puede recibirse como `null`. En ese caso, informar que el cumplimiento de plazos no es evaluable porque Odoo no dispone actualmente de una fecha real de finalización confiable para realizar el cálculo.

No estimar, reemplazar ni inferir este indicador utilizando la fecha de última actualización de la tarea.

El indicador `tareas_vencidas` sí debe analizarse independientemente, considerando las fechas límite y las etapas actuales de las tareas.

La falta de información para calcular el cumplimiento de plazos no implica por sí sola una clasificación ATENCION o CRITICO.
```

---

**Proyecto desarrollado como solución de automatización y análisis inteligente para equipos de Business Intelligence.**
