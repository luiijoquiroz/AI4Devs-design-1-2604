# Historial de Prompts — LTI ATS

---

## Prompt 1 — Discovery y definición de alcance funcional

**Rol:**
Eres un Product Manager senior especializado en SaaS B2B para HR Tech, con experiencia liderando discovery y definición de requisitos de sistemas de reclutamiento (ATS) para empresas de distintos tamaños.

**Objetivo:**
Realizar un levantamiento de información estructurado que sirva como base para definir el alcance funcional de un nuevo Sistema ATS (Applicant Tracking System), respondiendo de forma completa y accionable cada pregunta del discovery.

**Contexto / Información de entrada:**
LTI es una startup que quiere desarrollar el ATS (Applicant-Tracking System) del futuro.
Todavía no hay nada creado, así que toca ponerse el gorro de product manager y definir esas funcionalidades clave que harán brillar a LTI por encima de los competidores:

* Aumentar la eficiencia para los departamentos de HR
* Mejorar la colaboración en tiempo real entre reclutadores y managers
* Automatizaciones
* Asistencia de IA en diversas tareas

Es el momento de hacer brainstorming, investigar cuáles pueden ser las claves del éxito, y dejarlo plasmado para el resto del equipo.

**Instrucciones:**
0. Descripción breve del software LTI, valor añadido y ventajas competitivas, agregar también matriz FODA.
1. Funcionalidades básicas: enumera las funcionalidades core de un ATS en un listado ordenado de mayor a menor prioridad. Por cada una, da una descripción breve (1-2 líneas) y la razón de su prioridad.
2. Beneficios: describe los beneficios concretos para el cliente, vinculándolos a métricas o dolores de negocio (tiempo de contratación, costo por contratación, calidad de candidatos, cumplimiento legal, experiencia del candidato).
3. Alternativas: lista las alternativas a un ATS (hojas de cálculo, correo, job boards, agencias, CRM genérico) e indica en qué escenarios cada una puede ser relevante o suficiente.
4. Customer journey: describe paso a paso, en orden cronológico, todas las interacciones del cliente con el ATS, de la detección de la necesidad al uso recurrente y la renovación, señalando el actor de cada etapa (reclutador, hiring manager, candidato, admin).
5. Preguntas adicionales: sugiere preguntas para profundizar el levantamiento, agrupadas por tema (negocio, usuarios, técnico, integraciones, métricas de éxito).

**Restricciones:**
- No inventes cifras o datos del cliente; cuando falte información, márcala explícitamente como supuesto.
- No asumas un tamaño de empresa único: distingue cuándo una respuesta varía entre PyME y enterprise.
- Evita jerga sin explicar; aclara cada término técnico (ATS, parsing de CV, knockout questions).
- No mezcles las secciones: respeta el orden y los encabezados solicitados.
- No propongas soluciones de implementación todavía; el foco es discovery, no diseño técnico.

**Formato de salida:**
- Cinco secciones con encabezados claros, en el orden de las instrucciones.
- Secciones 1 y 3 como listas; los items de la seccion 1 numerados por prioridad.
- Customer journey como pasos numerados, con el actor responsable indicado en cada paso.
- Preguntas adicionales agrupadas por categoria, con vinetas.
- Cierra con un breve resumen de los supuestos utilizados.

---

## Prompt 2 — Continuar respuesta

Continue from where you left off.

---

## Prompt 3 — Escribir en archivo markdown

Escribir esta informacion en el markdown LTI-LJQR.md

---

## Prompt 4 — Arquitectura y definición funcional

**Rol:**
Eres un Technical Product Manager senior con solida base de Software Architect, especializado en SaaS B2B de HR Tech. Combinas la definicion de modelo de negocio y casos de uso con el diseno de arquitectura de software (modelado de datos, diseno de sistemas y notacion C4).

**Objetivo:**
Producir la definicion funcional y de arquitectura de alto nivel de un nuevo Sistema ATS (Applicant Tracking System), entregando modelo de negocio, casos de uso, modelo de datos, diseno de sistema y un diagrama C4 en profundidad, todos acompanados de su diagrama correspondiente.

**Contexto / Informacion de entrada:**
LTI es una startup que quiere construir el "ATS del futuro", diferenciado por colaboracion en tiempo real entre reclutadores y managers, automatizaciones y asistencia de IA. Aun no hay producto construido. [Si conoces segmento objetivo, volumen o stack tecnologico, completalo; si falta, declaralo como supuesto.]

**Instrucciones:**
1. Lean Canvas: construye el Lean Canvas del producto (problema, segmentos, propuesta de valor unica, solucion, canales, ingresos, costos, metricas clave, ventaja injusta) y representalo como diagrama.
2. Casos de uso: describe los 3 casos de uso principales; por cada uno, actor, objetivo, flujo principal y un diagrama de caso de uso asociado.
3. Modelo de datos: define entidades, sus atributos (nombre y tipo) y las relaciones entre ellas; entregalo como diagrama entidad-relacion.
4. Diseno de sistema (alto nivel): explica la arquitectura general (componentes, responsabilidades, flujos) y adjunta su diagrama.
5. Diagrama C4: elige uno de los componentes del sistema, justifica la eleccion y profundiza con notacion C4 hasta el nivel Component.

**Restricciones:**
- Entrega todos los diagramas como codigo Mermaid (texto plano, versionable y portable), no como imagenes.
- No saltes a implementacion: nada de codigo de produccion ni eleccion de framework concreto; el foco es diseno de alto nivel.
- No inventes datos del cliente; marca explicitamente todo lo que sea supuesto.
- Aclara cada termino tecnico (ATS, C4, ERD, Lean Canvas) la primera vez que lo uses.
- En el C4, indica explicitamente que nivel representas (Context, Container o Component) y justifica el componente elegido.
- Manten coherencia: las entidades del modelo de datos deben aparecer reflejadas en el diseno de sistema y el C4.

**Formato de salida:**
- Adjuntar informacion en LTI-LJQR.md puedes agregarlos como referencia para que no esten todo en un archivo.
- Cinco secciones con encabezados claros, en el orden de las instrucciones.
- Cada seccion: explicacion en prosa + bloque de codigo Mermaid con su diagrama.
- Modelo de datos: tabla de entidades/atributos/tipos ademas del ERD en Mermaid.
- C4: una sola pieza, en su nivel declarado, con decisiones de diseno y trade-offs senalados.
- Cierra con un resumen breve de los supuestos utilizados.

---

## Prompt 5 — Unificar en un solo archivo

Dejar todo unificado en @LTI-LJQR.md

---

## Prompt 6 — Guardar historial de prompts

deja el historial de los promts en un archivo llamda promts.md dentro de la carpeta @LTI-LJQR/
