# Resumen cohesivo de la capacitacion

## Proposito

La capacitacion se centro en el uso practico de inteligencia artificial en
procesos empresariales. El objetivo fue entregar criterio operativo para
identificar oportunidades reales, evaluar riesgos, entender integraciones y
disenar pilotos viables.

La idea central es simple:

```text
La IA genera valor cuando se conecta con procesos, datos, plataformas y
controles reales.
```

## Temas cubiertos

### 1. IA generativa en el trabajo

La IA generativa permite producir, transformar y analizar contenido a partir de
instrucciones. En una empresa, sus usos mas comunes son:

- Resumir documentos, correos o conversaciones.
- Convertir informacion desordenada en datos estructurados.
- Redactar borradores de mensajes, reportes o respuestas.
- Clasificar tickets, leads o solicitudes.
- Detectar inconsistencias.
- Proponer acciones siguientes.
- Crear documentacion y apoyar desarrollo de software.

La IA no reemplaza los sistemas existentes. Funciona mejor como capa de apoyo
sobre procesos, datos y herramientas ya disponibles.

### 2. Automatizacion tradicional vs IA

Una automatizacion tradicional es adecuada cuando existen reglas claras y datos
estructurados.

La IA es mas util cuando el trabajo requiere interpretar lenguaje, contexto,
documentos o conversaciones.

Regla practica:

```text
Reglas claras + datos estructurados = automatizacion tradicional.
Texto ambiguo + contexto + interpretacion = IA.
```

### 3. Uso responsable

La IA puede equivocarse, inventar informacion o sonar segura aunque no tenga
suficiente contexto. Por eso, los casos sensibles necesitan supervision,
permisos, registro y criterios de aprobacion.

Principios clave:

- No usar herramientas no autorizadas con datos sensibles.
- Verificar respuestas que impacten decisiones importantes.
- Mantener humanos en decisiones legales, financieras, crediticias o de alto
  impacto.
- Registrar contexto, recomendacion, aprobacion y accion ejecutada.
- Separar sugerencia de decision.

### 4. Prompting y contexto

Un buen prompt debe incluir rol, contexto, tarea, formato esperado y
restricciones.

Ejemplo de estructura:

```text
Rol:
Contexto:
Tarea:
Formato:
Restricciones:
```

El mayor salto de calidad no viene de pedir "mejor IA", sino de dar mejor
contexto y exigir respuestas verificables.

### 5. Integracion con plataformas empresariales

La IA no entra magicamente a sistemas cerrados. Se integra mediante las puertas
que cada plataforma permite:

- APIs.
- Webhooks.
- Conectores.
- Power Automate o Salesforce Flow.
- Copilots nativos.
- Exportaciones controladas.
- Capas de orquestacion.

Antes de proponer un caso de uso, se debe responder:

- Que datos necesita?
- Donde viven esos datos?
- Hay permisos?
- Existe API, conector o webhook?
- Que riesgo existe si la IA se equivoca?
- Debe aprobar una persona?
- Como se mide el impacto?

## Demo conceptual: aplicacion con RAG, Convex, React y LangChain

La demostracion ayuda a explicar como una aplicacion empresarial puede pasar de
"chatbot" a una solucion con flujo operativo.

Mapa conceptual:

```text
Usuario -> React -> Convex -> RAG / tools -> OpenAI -> respuesta o accion
```

Roles:

- React: interfaz de usuario.
- Convex: backend, datos, funciones, archivos, permisos y RAG.
- OpenAI: modelo para embeddings, respuestas e interpretacion.
- RAG: conocimiento documental recuperado desde archivos o base de conocimiento.
- Tools/APIs: datos vivos y acciones reales.
- LangChain: orquestacion avanzada cuando hay muchas fuentes, pasos o
  integraciones.
- Agente: capa que combina instrucciones, conocimiento, herramientas y limites.

Punto importante:

```text
RAG sirve para conocimiento documental.
Los datos vivos requieren APIs, herramientas o integraciones.
```

## Casos empresariales discutidos

| Caso | Dolor principal | Donde entra IA | Nivel recomendado |
| --- | --- | --- | --- |
| Seguimiento con aseguradoras | Correos dispersos y seguimiento manual | Resumen, estado, mensaje sugerido | Piloto con aprobacion humana |
| Plataforma de creditos | Reglas complejas y desarrollo exigente | Specs, pruebas, QA, documentacion | IA para SDLC, no para decision final |
| Contact center | Conversaciones y campanas con poco analisis | Resumen, prioridad, QA, recomendaciones | Analisis y apoyo, no ejecucion sin control |
| Salesforce y WhatsApp | Leads con poco contexto | Extraccion, resumen, segmentacion | Enriquecimiento de leads |
| WordPress y marketing | Necesidad de variantes creativas | Copy, CTAs, conceptos y analitica | Kit creativo con revision |
| Fabric y Power BI | Reportes repetitivos y documentacion pobre | SQL, DAX, data quality, insights | Asistente para analistas |

## Criterio de priorizacion

Priorizar pilotos con:

```text
Alto valor.
Bajo o medio riesgo.
Datos disponibles.
Integracion viable.
Humano en el loop.
Medicion clara.
```

## Cierre conceptual

La IA no debe implementarse por moda tecnica. Debe implementarse donde reduce
friccion, mejora calidad, acelera trabajo o permite usar mejor la informacion
existente.

Los mejores casos combinan:

```text
Proceso claro.
Datos disponibles.
Integracion viable.
Control humano adecuado.
```

