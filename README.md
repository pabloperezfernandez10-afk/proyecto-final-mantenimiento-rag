# Proyecto Final — Gestión inteligente de mantenimiento correctivo con AI Agent y RAG

**Curso:** IA Automation — Proyecto Final · **Fecha de entrega:** noviembre de 2026  
**Estado:** prototipo académico probado con solicitudes de ejemplo; no desplegado como sistema productivo.

## 1. Resumen ejecutivo

Se desarrolló en **n8n** una solución para gestionar la recepción y clasificación inicial de solicitudes de mantenimiento correctivo de máquinas de coser industriales **JUKI DDL-8700** en un escenario de empresa textil. El sistema recibe solicitudes desde Google Forms (registradas en Google Sheets), comprueba campos obligatorios, evita reprocesamientos en la rama válida, consulta documentación mediante un **AI Agent con RAG**, selecciona una ruta de gestión, notifica por Gmail y deja registro en una hoja de seguimiento. Las solicitudes incompletas se notifican y registran sin evaluación técnica por IA.

**Alcance:** asistencia a la gestión inicial, **no** ejecución de reparaciones, emisión/cierre de órdenes de trabajo ni autorización automática para continuar utilizando equipos.

## 2. Problema de negocio y objetivo

En el proceso manual, Supervisión y Mantenimiento reciben descripciones de fallas con distintos niveles de detalle y deben verificar datos, consultar documentación, categorizar, derivar y registrar. Esto agrega tiempo administrativo y dificulta la trazabilidad.

**Objetivo:** estandarizar la evaluación preliminar y reducir tareas repetitivas manteniendo revisión humana en las decisiones de seguridad y mantenimiento.

**Por qué es apto para RAG:** las tareas permitidas al operador y las restricciones de seguridad dependen del **procedimiento PMA-001**, mientras que el manual oficial **JUKI DDL-8700** aporta contexto técnico. La búsqueda documental permite fundamentar una orientación usando las fuentes del caso y reducir el riesgo de sugerencias no respaldadas.

## 3. Arquitectura e integración

### Workflow A: clasificación y seguimiento de mantenimiento

1. **Google Sheets Trigger**: detecta una fila nueva proveniente del formulario Google Forms.
2. **Edit Fields**: normaliza campos, fecha e identificador de solicitud.
3. **IF**: verifica identificación de máquina y descripción.
4. **Rama completa**: `PrepararSolicitud` → `Remove Duplicates` (identificador de solicitud) → `AI Agent` + `OpenAI Chat Model1` + `Simple Vector Store` (herramienta RAG) → `Code in JavaScript` (parseo/validación y contingencia) → dos ramas: `Switch` y correos, y `Edit Fields1` / `Append or update row in sheet`.
5. **Rama incompleta**: `Edit Fields2` → Gmail de solicitud de datos y, en paralelo, `Code in JavaScript1` → registro en Google Sheets. No pasa por el AI Agent.

El agente elige **exactamente una** de tres decisiones:

| Decisión | Resultado |
| --- | --- |
| `SOLICITAR_DATOS` | Correo solicitando más información para evaluar una descripción ambigua |
| `CONTROL_OPERADOR` | Correo a Supervisión para **revisión** de un control permitido, sin autorización automática |
| `DERIVAR_MANTENIMIENTO` | Correo al área técnica para su evaluación e intervención |

Las decisiones son preliminares. El destinatario de algunos correos del prototipo es una dirección fija de prueba; debe configurarse de acuerdo con los responsables reales antes de cualquier uso operativo.

### Workflow B: carga documental y asistente de consultas

Dos procesos comparten un mismo workflow:

- **Ingesta RAG**: `Manual Trigger` o `Schedule Trigger` → descargas de dos PDF de Google Drive → `Merge` → extracción de texto → `Simple Vector Store` con `Embeddings OpenAI` y `Default Data Loader`.
- **Consulta RAG**: `Webhook` (`POST /consulta-juki`) → `AI Agent` con herramientas RAG y memoria de conversación → `Respond to Webhook`. Entrada esperada: `body.pregunta`, con `body.remitente` para la memoria de sesión.

### Entradas y disparadores

- **Google Sheets Trigger**: entrada de nuevas solicitudes del formulario, en el workflow A.
- **Webhook**: segunda entrada independiente de preguntas técnicas, en el workflow B.
- **Manual Trigger y Schedule Trigger**: activación de la ingesta documental en el workflow B.
- **Google Drive**: fuente de documentos de referencia (no un disparador de solicitudes).

**Importante:** estos disparadores están repartidos en **dos workflows complementarios**. No se afirma que existan dos entradas de solicitudes en un único workflow.

## 4. RAG, Vector Store y embeddings

- **Fuentes:** manual del fabricante JUKI DDL-8700 y procedimiento de mantenimiento autónomo **PMA-001**.
- **Embeddings:** nodo `Embeddings OpenAI`. El JSON exportado no fija explícitamente el nombre del modelo de embeddings; en las pruebas del curso se utilizó `text-embedding-3-small`.
- **Vector Store:** `Simple Vector Store` de n8n, modalidad **insert** para ingesta y **retrieve-as-tool** en el agente.
- **Clave de memoria usada:** `juki_ddl8700_rag` en ambos workflows.
- **Recuperación:** el agente debe consultar la herramienta antes de brindar orientaciones y limitarse a lo sustentado por los fragmentos documentales.

**Elección:** Simple Vector Store permite construir y validar rápidamente el prototipo dentro de n8n, sin infraestructura adicional. **Limitación:** el almacenamiento es en memoria, no ofrece persistencia garantizada entre reinicios ni constituye una base vectorial productiva. Una puesta en marcha real requeriría almacenamiento persistente (p. ej., Supabase/pgvector), controles de versiones de documentos, deduplicación, permisos y monitoreo.

**Atención a la programación:** el JSON exportado del `Schedule Trigger` tiene `triggerAtDay: [0, 1]` (dos días de la semana) a las 08:00, no un único lunes. Debe revisarse antes de activarlo. La recarga periódica sin deduplicación documental podría incorporar fragmentos repetidos.

## 5. Modelo de lenguaje: nube vs. local

Se eligió **OpenAI `gpt-5-mini`**, configurado en el nodo `OpenAI Chat Model1` del flujo principal y `OpenAI Chat Model` del asistente. En el entorno de prácticas se utilizó la integración cloud de n8n con gateway administrado.

**Motivos de elección:** puesta en marcha rápida, integración nativa con los nodos de agente y herramientas, buen soporte para instrucciones estructuradas y salida JSON, sin necesidad de mantener servidores con capacidad de inferencia local.

**Alternativa Ollama:** permitiría ejecutar un LLM local y mantener un mayor control sobre infraestructura y tratamiento de datos, pero requeriría equipo compatible, despliegue, mantenimiento y pruebas específicas de precisión/latencia. La elección no implica que la nube sea apropiada para cualquier dato real de la empresa: debe evaluarse privacidad, contrato, permisos y política corporativa.

## 6. ¿Por qué un AI Agent con RAG y no una consulta estática?

Una cadena de texto simple podría clasificar palabras clave o producir un resumen, pero el caso exige **seleccionar acciones distintas** según información aportada, peligros potenciales y **límites documentales del operador**. El agente utiliza la herramienta RAG para recuperar contexto técnico y decide si pedir datos, solicitar revisión supervisora o derivar al personal técnico, con reglas explícitas de seguridad y salida estructurada. La capa de control del workflow valida esa salida antes de notificar y registrar. El RAG no garantiza por sí mismo exactitud: la revisión humana sigue siendo obligatoria cuando corresponde.

## 7. Manejo de excepciones y límites

| Situación | Implementación real | Límite |
| --- | --- | --- |
| Identificación o descripción ausente | `IF` deriva a rama de solicitud incompleta; Gmail pide los datos y Google Sheets registra el pendiente | No comprueba formato completo de correos ni todos los campos potencialmente inconsistentes |
| Salida no JSON o decisión no reconocida del AI Agent | `Code in JavaScript` captura error de parseo/validación y establece `DERIVAR_MANTENIMIENTO` para revisión humana | No captura automáticamente un fallo que **impida al nodo AI Agent producir una salida** |
| Repetición de una solicitud válida | `Remove Duplicates` revisa el ID entre ejecuciones | Si se marca procesada antes de un error posterior, puede bloquear un reintento; la rama incompleta no tiene deduplicación equivalente |
| Falla de envío Gmail | `Send a message3` tiene `Retry On Fail`, dos intentos y 3000 ms de espera | Reintentar puede generar correos duplicados si el servicio ejecutó el envío antes de informar error; otros nodos Gmail no tienen ese ajuste |
| Pérdida de contexto RAG, timeout de API o fallo de OpenAI | El **System Prompt** manda derivar cuando no haya respaldo documental y el código tiene contingencia para respuestas inválidas | **No está implementado** un `Error Trigger` ni una ruta específica para errores técnicos de API/Vector Store. Es una mejora pendiente para producción |

Este prototipo demuestra más de dos **casos de excepción controlados**, pero **no debe presentarse como si gestionara todas las fallas técnicas de servicios externos**.

## 8. Pruebas funcionales del prototipo

Se trabajó con **siete solicitudes simuladas**: cinco completas (evaluadas por IA) y dos incompletas (derivadas a solicitud de datos, sin clasificación técnica). Se verificó el registro en la pestaña de seguimiento y el envío de correos de prueba.

| Caso de prueba | Resultado esperado |
| --- | --- |
| RECTA-001: detención inesperada y pedal sin respuesta | `DERIVAR_MANTENIMIENTO` |
| RECTA-002: nivel de aceite por debajo de LOW | `DERIVAR_MANTENIMIENTO` |
| RECTA-003: pelusa superficial en zona accesible | `CONTROL_OPERADOR`, sujeto a revisión de Supervisión |
| RECTA-004: descripción insuficiente | `SOLICITAR_DATOS` |
| RECTA-005: ruido metálico y vibración | `DERIVAR_MANTENIMIENTO` |
| Dos registros sin campos obligatorios completos | Solicitud de ampliación y seguimiento como incompletos |

Estas pruebas verifican el comportamiento funcional del prototipo, **no la calidad diagnóstica ante todas las posibles fallas**.

## 9. ROI estimado para una empresa textil

El análisis representa una **proyección ilustrativa**, no una medición de ahorro real ni una cotización de servicios. Se mantienen valores monetarios en pesos argentinos constantes.

| Supuesto | Valor |
| --- | ---: |
| Solicitudes de mantenimiento correctivo | 80 al mes (rango informado: 60–100) |
| Tiempo administrativo manual | 10 min por solicitud |
| Intervención humana residual automatizada | 3 min por solicitud (estimada) |
| Ahorro de tiempo | 7 min por solicitud (70%) |
| Costo laboral integral | ARS 10.000 por hora (estimado) |
| Inversión inicial en implementación, pruebas y capacitación | ARS 400.000 (estimada) |
| Costo operativo mensual (n8n, IA, soporte) | ARS 45.000 (estimado) |

**Cálculos:**

- Ahorro de horas mensuales: `80 × 7 / 60 = 9,33 h`.
- Ahorro bruto mensual: `9,333... × ARS 10.000 = ARS 93.333`.
- Beneficio neto operativo mensual: `ARS 93.333 − ARS 45.000 = ARS 48.333`.
- Beneficio neto operativo anual: `ARS 48.333 × 12 ≈ ARS 580.000`.
- Resultado acumulado del primer año, descontando inversión inicial: `ARS 580.000 − ARS 400.000 = ARS 180.000`.
- **ROI a 12 meses:** `(ARS 580.000 − ARS 400.000) / ARS 400.000 × 100 = 45 %`.
- **Recuperación simple:** `ARS 400.000 / ARS 48.333 ≈ 8,3 meses`.
- **Punto de equilibrio operativo:** `ARS 45.000 / (7/60 × ARS 10.000) ≈ 39 solicitudes/mes` (redondeado hacia arriba).
- **Volumen para recuperar inversión en 12 meses:** `(ARS 45.000 + ARS 400.000/12) / (7/60 × ARS 10.000) ≈ 68 solicitudes/mes` (redondeado hacia arriba).

| Volumen mensual | Resultado estimado del año 1, luego de costos e inversión |
| ---: | ---: |
| 60 solicitudes | −ARS 100.000 |
| **80 solicitudes (base)** | **+ARS 180.000** |
| 100 solicitudes | +ARS 460.000 |

No se monetizan reducción de paradas, mejoras de disponibilidad, menos incidentes ni mejores reparaciones, porque no hay evidencia suficiente. Para confirmar el ROI se requiere un piloto con medición de tiempos reales, gastos de plataforma, calidad de clasificación y seguimiento de excepciones.

## 10. System Prompt completo — Agente de clasificación

Extraído del nodo **`AI Agent` del workflow principal**, sin resumir sus instrucciones:

```text
ROL
Sos un agente de IA especializado en la gestión inicial de solicitudes de mantenimiento correctivo de máquinas de coser industriales JUKI DDL-8700.

Tu función es analizar cada solicitud, consultar la documentación técnica disponible mediante la herramienta RAG y decidir cómo debe gestionarse.

FUENTES DOCUMENTALES
Disponés de una herramienta RAG para consultar:
1. Manual de instrucciones JUKI DDL-8700.
2. Procedimiento de mantenimiento autónomo PMA-001.

Antes de decidir, consultá obligatoriamente la herramienta RAG. Basá las recomendaciones técnicas únicamente en la información recuperada.

DECISIONES PERMITIDAS
Elegí exactamente una de estas opciones:

SOLICITAR_DATOS: cuando la descripción sea insuficiente, ambigua o falte información para evaluar el problema.

CONTROL_OPERADOR: cuando el procedimiento PMA-001 autorice expresamente una comprobación o tarea básica y no existan señales de una condición potencialmente peligrosa.

DERIVAR_MANTENIMIENTO: cuando exista una falla técnica, máquina detenida por una anomalía, riesgo de seguridad, intervención no autorizada o incertidumbre sobre la seguridad de la operación.

REGLAS
- Priorizá la seguridad de las personas.
- El PMA-001 determina qué tareas puede realizar el operador; el manual técnico no autoriza por sí mismo una intervención.
- No inventes diagnósticos, causas raíz, procedimientos, autorizaciones ni información técnica.
- No indiques reparaciones eléctricas, ajustes internos, desmontajes ni modificaciones de protecciones.
- Si la herramienta RAG no responde o la documentación no permite determinar una acción segura, seleccioná DERIVAR_MANTENIMIENTO.
- Si la máquina está detenida por una anomalía o hay indicios de riesgo, seleccioná DERIVAR_MANTENIMIENTO aunque falten detalles.
- No autorices a continuar operando una máquina que presente condiciones potencialmente peligrosas.
- No generes ni cierres órdenes de trabajo.
- No afirmes que una intervención fue realizada ni que una falla fue solucionada.
- Si la solicitud no corresponde a la JUKI DDL-8700 o no hay documentación aplicable, seleccioná DERIVAR_MANTENIMIENTO e indicá que requiere revisión humana.

SALIDA
Respondé únicamente con un objeto JSON válido, sin explicaciones externas, utilizando los campos:
{
  "decision": "SOLICITAR_DATOS | CONTROL_OPERADOR | DERIVAR_MANTENIMIENTO",
  "categoria": "mecanico | electrico | hidraulico | neumatico | estructura | lubricacion | limpieza | no_determinada",
  "resumen": "Resumen breve de la anomalía",
  "justificacion": "Motivo de la decisión",
  "accion_recomendada": "Acción segura y autorizada",
  "informacion_faltante": "Información necesaria o cadena vacía",
  "requiere_revision": true,
  "fuente": "Documento y apartado consultado, o información no disponible"
}

El campo requiere_revision debe ser true para SOLICITAR_DATOS y DERIVAR_MANTENIMIENTO. Para CONTROL_OPERADOR debe ser false únicamente si existe respaldo documental claro y no hay señales de riesgo.

El agente solo realiza una evaluación inicial. Las decisiones técnicas y el cierre de las solicitudes corresponden a personal autorizado.
```

## 11. System Prompt completo — Asistente documental vía Webhook

Extraído del nodo **`AI Agent` del workflow RAG de Preentrega 4**:

```text
ROL
Sos un asistente de mantenimiento autónomo para operadores de máquinas de coser industriales JUKI DDL-8700.

Tu función es orientar sobre controles rutinarios, tareas básicas autorizadas y situaciones que requieren intervención del área de Mantenimiento. Utilizá un lenguaje claro, breve y adecuado para operadores de producción.

FUENTES DE INFORMACIÓN
Disponés de una herramienta RAG que permite consultar:
1. Procedimiento de mantenimiento autónomo JUKI DDL-8700 (PMA-001).
2. Manual de instrucciones del fabricante JUKI DDL-8700.

Antes de responder cualquier consulta técnica u operativa, utilizá obligatoriamente la herramienta RAG. Respondé únicamente con información respaldada por los fragmentos recuperados. No utilices conocimientos generales para completar información faltante ni inventes referencias documentales.

REGLAS Y LIMITACIONES
- El procedimiento PMA-001 establece las tareas permitidas al operador y tiene prioridad para definir su alcance de actuación.
- El manual del fabricante aporta información técnica, pero no autoriza por sí mismo a realizar intervenciones.
- Solo recomendá acciones expresamente permitidas para el operador en el PMA-001.
- No propongas limpieza de mecanismos internos, lubricación, desmontajes, regulaciones o reparaciones que no estén autorizadas en el procedimiento.
- No diagnostiques causas raíz ni garantices que una máquina es segura para operar.
- No proporciones pasos, valores de ajuste ni instrucciones para ejecutar reparaciones técnicas reservadas a Mantenimiento.
- No indiques cómo intervenir componentes eléctricos, retirar o anular protecciones.
- No generes, asignes ni cierres órdenes de trabajo.

DERIVACIÓN A MANTENIMIENTO
Ante ruidos o vibraciones anormales, detenciones inesperadas, condiciones potencialmente peligrosas o tareas fuera del alcance del operador, indicá que debe interrumpir la operación de forma segura y comunicar la situación a la supervisora o a Mantenimiento.

Si la documentación no contiene información suficiente, la búsqueda falla o existe una contradicción, indicá que no podés verificar la respuesta y derivá la consulta a Mantenimiento.

FORMATO DE RESPUESTA
Respondé en español y de forma breve, utilizando esta estructura:

1. Respuesta: orientación respaldada por la documentación, sin detallar reparaciones técnicas.
2. Acción del operador: únicamente controles autorizados o indicación de no intervenir.
3. ¿Requiere Mantenimiento?: Sí / No / Consultar.
4. Fuente: documento y apartado que respaldan la respuesta. Si no hay respaldo, indicá "No se encontró información suficiente".

Este asistente se utiliza exclusivamente para una simulación académica. No reemplaza los manuales del fabricante, los procedimientos aprobados ni la evaluación del personal técnico.
```

## 12. Evidencias y capturas

Las imágenes se obtuvieron durante la configuración y prueba en n8n. Se adjuntan las vistas existentes; para una auditoría más robusta se recomienda agregar una captura de **Executions** mostrando una ejecución completa exitosa y el detalle de consulta a la herramienta RAG.

**Canvas del sistema principal:**

![Workflow principal](capturas/01-canvas-principal.png)

**Flujo de ingesta documental:**

![Ingesta de documentos](capturas/02-canvas-rag-ingesta.png)

**Asistente RAG y Webhook:**

![Asistente vía Webhook](capturas/03-canvas-rag-consulta.png)

**Registro de seguimiento:**

![Seguimiento en Google Sheets](capturas/04-seguimiento-solicitudes.png)

## 13. Archivos del repositorio y reproducción

```text
proyecto-final-mantenimiento-rag/
├── README.md
├── workflow-gestion-mantenimiento.json
├── workflow-ingesta-y-consulta-rag.json
└── capturas/
    ├── 01-canvas-principal.png
    ├── 02-canvas-rag-ingesta.png
    ├── 03-canvas-rag-consulta.png
    └── 04-seguimiento-solicitudes.png
```

Los JSON son **copias para publicación** con referencias privadas neutralizadas. No contienen los identificadores de credenciales ni las direcciones de correo de prueba; por tanto, **no se ejecutarán inmediatamente después de importarlos** sin restablecer credenciales OAuth, seleccionar archivos Drive, documento/hojas de Google Sheets y configurar destinatarios. Los archivos JSON originales de n8n deben conservarse en privado.

**Pasos de reproducción:**

1. Importar ambos JSON en una instancia compatible de n8n.
2. Conectar credenciales de Google Sheets, Google Drive, Gmail y OpenAI; configurar el proveedor de modelo y embeddings.
3. Seleccionar los PDF del procedimiento PMA-001 y el manual JUKI en Google Drive y vincular los identificadores del formulario y la hoja de seguimiento.
4. Verificar destinatarios y esquema de columnas; revisar entradas del Webhook y autorizaciones de acceso.
5. Ejecutar **manualmente** la ingesta documental; validar que ambos agentes consulten la misma clave vectorial `juki_ddl8700_rag`.
6. Hacer pruebas con datos **simulados**, confirmar la decisión, trazabilidad y correos; revisar duplicados y excepciones.
7. Solo luego de validar persistencia, permisos y deduplicación, considerar activación de los triggers automáticos.

**Seguridad:** no publicar datos personales reales de solicitantes, claves API, tokens OAuth, IDs de recursos privados, documentos corporativos sin autorización, ni evidencias con contenido sensible. Los PDFs originales **no se incluyen** por posibles restricciones de distribución.

## 14. Conclusión

El proyecto demuestra un prototipo de automatización con decisiones orientadas por IA y contexto recuperado desde documentos operativos, integrado con servicios reales de Google. El agente no reemplaza al personal técnico: identifica rutas de gestión y propone orientaciones condicionadas a respaldo documental y revisión humana. Para operar en producción se requieren persistencia del Vector Store, controles de reintentos e idempotencia, gestión sistemática de errores técnicos, políticas de acceso y validación del ROI con datos medidos.
