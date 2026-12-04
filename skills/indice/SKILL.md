---
name: indice
description: "Índice de los 36 formularios de Recursos civiles: reposición, apelación, casación y queja — Demandas y solicitudes y Contestaciones y oposiciones. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Recursos civiles: reposición, apelación, casación y queja — Demandas y solicitudes y Contestaciones y oposiciones: índice de formularios

> Plugin `formularios-recursos-civiles` · 36 formularios · normativa revisada el 25-11-2026.

## Qué es

Para recurrir en el proceso civil: reposición y revisión contra resoluciones del Letrado de la Administración de Justicia, apelación y oposición o impugnación, casación tras el Real Decreto-ley 5/2023, queja, nulidad de actuaciones, aclaración y complemento de sentencia, y revisión de sentencias firmes.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-recursos-civiles:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-recursos-civiles-recursos-1`: Recursos I
- `formularios-recursos-civiles-recursos-2`: Recursos II
- `formularios-recursos-civiles-tramite-y-comunicaciones`: Escritos de trámite y Comunicaciones y cartas

### Demandas, peticiones y solicitudes iniciales (6)

| Código | Formulario | Skill |
|---|---|---|
| CIV-1307 | Demanda de revisión de sentencia firme | `demanda-revision-sentencia-firme-civ-1307` |
| CIV-1317 | Demanda de audiencia al demandado rebelde para rescindir la sentencia firme | `demanda-audiencia-demandado-rebelde-rescindir-civ-1317` |
| CIV-1328 | Demanda de revisión de sentencia firme por maquinación fraudulenta | `demanda-revision-sentencia-firme-maquinacion-civ-1328` |
| CIV-1329 | Demanda de revisión de sentencia firme por recuperación de documentos decisivos | `demanda-revision-sentencia-firme-recuperacion-civ-1329` |
| CIV-1376 | Demanda de revisión de sentencia de juicio verbal por maquinación fraudulenta | `demanda-revision-sentencia-juicio-verbal-maquinacion-civ-1376` |
| CIV-1384 | Demanda de rescisión de sentencia firme por el sucesor mortis causa del rebelde, con edictos | `demanda-rescision-sentencia-firme-sucesor-mortis-causa-civ-1384` |
### Contestaciones, oposiciones y alegaciones (30)

| Código | Formulario | Skill |
|---|---|---|
| CIV-1270 | Oposición a la apelación e impugnación de la sentencia con petición de prueba en segunda instancia | `oposicion-apelacion-e-impugnacion-sentencia-peticion-civ-1270` |
| CIV-1271 | Escrito de oposición al recurso de apelación, modelo general | `escrito-oposicion-recurso-apelacion-modelo-general-civ-1271` |
| CIV-1274 | Escrito de oposición al recurso de revisión contra un decreto por razones formales o de fondo | `escrito-oposicion-recurso-revision-contra-decreto-civ-1274` |
| CIV-1275 | Oposición al recurso de reposición contra diligencias de ordenación o decretos no definitivos | `oposicion-recurso-reposicion-contra-diligencias-civ-1275` |
| CIV-1276 | Oposición al recurso de reposición contra una providencia o un auto | `oposicion-recurso-reposicion-contra-providencia-auto-civ-1276` |
| CIV-1282 | Oposición a la apelación e impugnación de la sentencia en materia familiar (Derecho catalán) | `oposicion-apelacion-e-impugnacion-sentencia-materia-civ-1282` |
| CIV-1288 | Escrito de oposición al recurso de apelación (Derecho civil catalán) | `escrito-oposicion-recurso-apelacion-derecho-civil-civ-1288` |
| CIV-1301 | Oposición al recurso de apelación alegando su inadmisibilidad | `oposicion-recurso-apelacion-alegando-inadmisibilidad-civ-1301` |
| CIV-1319 | Oposición al incidente excepcional de nulidad de actuaciones | `oposicion-incidente-excepcional-nulidad-actuaciones-civ-1319` |
| CIV-1324 | Oposición al recurso de casación con petición de vista | `oposicion-recurso-casacion-peticion-vista-civ-1324` |
| CIV-1326 | Contestación al incidente de nulidad de actuaciones planteado por la parte contraria | `contestacion-incidente-nulidad-actuaciones-planteado-civ-1326` |
| CIV-1327 | Alegaciones de la parte sobre la nulidad de actuaciones planteada de oficio | `alegaciones-parte-sobre-nulidad-actuaciones-planteada-civ-1327` |
| CIV-1333 | Oposición al recurso de casación por infracción de norma procesal | `oposicion-recurso-casacion-infraccion-norma-procesal-civ-1333` |
| CIV-1334 | Alegaciones del recurrente en la admisión del recurso de casación (anterior al RDL 5 2023) | `alegaciones-recurrente-admision-recurso-casacion-civ-1334` |
| CIV-1336 | Contestación a la demanda de revisión de sentencia firme civil | `contestacion-demanda-revision-sentencia-firme-civil-civ-1336` |
| CIV-1338 | Oposición al recurso extraordinario por infracción procesal (régimen anterior al RDL 5 2023) | `oposicion-recurso-extraordinario-infraccion-procesal-civ-1338` |
| CIV-1349 | Oposición a la impugnación de la sentencia formulada en apelación | `oposicion-impugnacion-sentencia-formulada-apelacion-civ-1349` |
| CIV-1350 | Escrito de oposición al recurso de apelación con impugnación de la sentencia | `escrito-oposicion-recurso-apelacion-impugnacion-civ-1350` |
| CIV-1372 | Alegaciones del apelante frente a la impugnación de la resolución apelada | `alegaciones-apelante-frente-impugnacion-resolucion-civ-1372` |
| CIV-1378 | Escrito de oposición del recurrido al recurso de casación | `escrito-oposicion-recurrido-recurso-casacion-civ-1378` |
| CIV-1388 | Oposición a la apelación por motivos procesales en materia de tráfico | `oposicion-apelacion-motivos-procesales-materia-trafico-civ-1388` |
| CIV-1391 | Oposición e impugnación de la apelación de tráfico por motivos materiales y falta de consignación | `oposicion-e-impugnacion-apelacion-trafico-motivos-civ-1391` |
| CIV-2798 | Oposición a la apelación en separación o divorcio con petición de prueba en segunda instancia | `oposicion-apelacion-separacion-divorcio-peticion-civ-2798` |
| CIV-2799 | Escrito de oposición a la apelación contraria e impugnación de la sentencia de separación o divorcio | `escrito-oposicion-apelacion-contraria-e-impugnacion-civ-2799` |
| CIV-2800 | Escrito de oposición a la apelación contra la sentencia de separación o divorcio | `escrito-oposicion-apelacion-contra-sentencia-civ-2800` |
| CIV-2801 | Escrito de oposición a la apelación en separación o divorcio con aportación de documentos | `escrito-oposicion-apelacion-separacion-divorcio-civ-2801` |
| CIV-2802 | Escrito de oposición a la apelación y a la prueba en segunda instancia en separación o divorcio | `escrito-oposicion-apelacion-prueba-segunda-instancia-civ-2802` |
| CIV-2805 | Escrito de oposición a la apelación que alega su inadmisibilidad en separación o divorcio | `escrito-oposicion-apelacion-alega-inadmisibilidad-civ-2805` |
| CIV-2814 | Escrito de oposición a la apelación por infracción de normas sustantivas en proceso matrimonial | `escrito-oposicion-apelacion-infraccion-normas-civ-2814` |
| CIV-2816 | Oposición a la apelación por inadmisibilidad de documentos en procesos anteriores al 20-03-2024 | `oposicion-apelacion-inadmisibilidad-documentos-civ-2816` |
