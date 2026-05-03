# Casos de uso clínicos y de investigación

Flujos concretos que puedes replicar. Los tres primeros son **flujos reales** que uso en mi práctica. Los dos últimos son **propuestas** que aún no he probado pero el MCP las permite.

---

## 1. Revisión sistemática: deduplicar y curar antes del cribado

**Contexto real**: revisión sistemática sobre prompting en ORL registrada en PROSPERO. Búsquedas en PubMed, Embase, Cochrane y Web of Science → cientos de referencias con duplicados entre bases.

**Flujo:**

1. Importas todos los `.ris` de cada base a una colección de Zotero (una sub-colección por fuente)
2. En Claude:
   > "En mi colección 'RS_Prompting_ORL', busca duplicados y propón los pares a fusionar"
3. Claude usa `zotero_find_duplicates` y te lista los candidatos con sus claves de ítem
4. Tras revisar, le pides:
   > "Fusiona los duplicados confirmados de esta lista: [...]"
5. Para cribado por título/abstract, le pides que extraiga título + abstract + año de toda la colección a un CSV o tabla, listo para Rayyan o el flujo de cribado que uses

**Por qué importa**: la deduplicación entre bases es la parte más tediosa y propensa a error humano de una RS. Hacerla con un asistente que conoce tu biblioteca ahorra horas y reduce duplicados perdidos.

---

## 2. Dirección de TFM/TFG: control de calidad bibliográfico

**Contexto real**: dirección de TFM sobre amiloidosis cardiaca por transtirretina (ATTR-CM). El estudiante envía un borrador con 60+ referencias.

**Flujo:**

1. El estudiante comparte la colección de Zotero contigo (o exporta y tú la importas)
2. En Claude:
   > "Revisa la colección 'TFM_ATTR_Belen' y comprueba si hay artículos retractados"
3. Claude usa `scite_check_retractions` y te marca cualquier referencia problemática
4. A continuación:
   > "De las referencias de esta colección, ¿cuáles están publicadas en revistas con bajo factor de impacto o predatory journals? ¿Cuáles son citas auto-citadas del mismo grupo de investigación?"
5. El estudiante recibe feedback estructurado y específico antes del depósito

**Por qué importa**: revisar 60 referencias a mano es inviable. Saber si alguna está retractada antes de la defensa pública es crítico — y la mayoría de tutores no lo comprobamos por falta de tiempo.

---

## 3. Recuperar lo que ya leíste: búsqueda semántica en tu propia biblioteca

**Contexto real**: tras 5+ años usando Zotero, mi biblioteca tiene >1500 ítems. Recuerdo "leí algo sobre infiltración intratimpánica con corticoide en sordera súbita refractaria" pero no el autor ni el año.

**Flujo:**

1. En Claude:
   > "Busca semánticamente en mi biblioteca artículos sobre rescate intratimpánico con corticoide en sordera súbita que no responde a tratamiento sistémico"
2. Claude usa `zotero_semantic_search` (basada en embeddings, no en texto literal) y te devuelve los 5-10 candidatos más relevantes con autores, año y un fragmento del abstract
3. Le pides el fulltext del que más te interese:
   > "Dame el texto completo del segundo resultado y resume las dosis y vía de administración que reportan"

**Por qué importa**: la búsqueda por palabra clave en Zotero exige recordar el término exacto. La semántica encuentra el artículo aunque tu pregunta esté formulada de otra forma. Especialmente útil cuando lo importaste hace meses y no recuerdas cómo lo etiquetaste.

---

## 4. **[Propuesta — sin probar]** Brújula bibliográfica para residentes y estudiantes

**Idea**: convertir tu biblioteca curada en un asistente de consulta para tu equipo.

**Flujo propuesto:**

1. El residente/estudiante abre Claude y pregunta:
   > "¿Qué tenemos en la biblioteca del servicio sobre [pregunta clínica concreta]? Resume las recomendaciones principales y dame las referencias."
2. Claude busca semánticamente en tu biblioteca (compartida como grupo de Zotero), recupera los artículos relevantes, lee fulltexts y resume
3. El residente recibe una respuesta basada **exclusivamente** en literatura ya validada por su servicio, no en la web abierta

**Por qué tendría valor**: la búsqueda en abierto (Google, ChatGPT genérico) devuelve calidad heterogénea. Una biblioteca curada por adjuntos con experiencia es un filtro de calidad enorme — y normalmente está infrautilizada porque los residentes no saben qué hay dentro. Esto convierte la biblioteca compartida en un copiloto formativo.

**Limitación a explorar**: la búsqueda semántica del MCP indexa tu biblioteca personal por defecto; habría que verificar el flujo con grupos compartidos y permisos.

---

## 5. **[Propuesta — sin probar]** Síntesis de tus propias anotaciones como borrador de discusión

**Idea**: cuando lees PDFs en Zotero subrayas y anotas. Esas anotaciones son oro y casi nadie las usa después.

**Flujo propuesto:**

1. Tienes una colección con los 15-20 artículos clave de un manuscrito en preparación, todos anotados a mano por ti
2. En Claude:
   > "Extrae todas mis anotaciones y notas de la colección 'manuscrito_X' y agrúpalas por tema. Devuélveme un esquema de discusión basado **solo** en lo que yo subrayé, citando cada punto con la referencia correspondiente."
3. Claude usa `zotero_get_annotations` + `zotero_get_notes` sobre cada ítem y te entrega un borrador estructurado con citas
4. Reescribes encima — pero ya partes de un esqueleto que respeta lo que tú consideraste importante al leer

**Por qué tendría valor**: invertir el flujo habitual. En vez de escribir y luego buscar referencias, partes de tu propio rastro de lectura crítica. La discusión que sale es genuinamente tuya, no una síntesis genérica de los abstracts.

**Limitación a explorar**: requiere haber sido constante anotando en Zotero. Si subrayas en otro PDF reader fuera de Zotero, no se recupera.

---

## ¿Tienes otro caso de uso?

Si encuentras un flujo que merece la pena, abre un issue o un PR en este repositorio. La idea es que crezca con el uso real.
