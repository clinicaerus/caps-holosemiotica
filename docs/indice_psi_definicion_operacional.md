# Índice Ψ: definición operacional y fórmula (especificación de investigación, versión piloto 1.0)

**Preparado para:** Samuel Carmona Aguirre · **Fecha:** 17 de octubre de 2026
**Estado:** propuesta de diseño, pendiente de revisión experta y validación empírica. Nada de lo aquí contenido ha sido validado clínicamente ni constituye instrumento de medición certificado.

---

## 1. Objeto y alcance

Este documento especifica una definición operacional y una fórmula para el índice Ψ de la capa HoloSemiotic de la ontología "CAPS Digital HoloSemiótica" ([Zenodo, DOI 10.5281/zenodo.21023177](https://zenodo.org/records/21023177)), donde figura actualmente como propiedad numérica declarada sin definición operacional. La especificación toma como referencia metodológica general el manual OECD/JRC sobre construcción de indicadores compuestos ([Handbook on Constructing Composite Indicators, 2008](https://doi.org/10.1787/9789264043466-en)); ese manual respalda principios generales de construcción (marco teórico previo, transparencia, análisis de sensibilidad) y **no valida esta rúbrica ni este procedimiento**, que son propuestas específicas pendientes de evaluación.

**Advertencia central:** la fórmula aquí propuesta cuantifica una rúbrica de observación. No demuestra que esa rúbrica mida el constructo teórico (la articulación semiótica entre holones): esa demostración es precisamente la investigación posterior que este documento planifica. Este documento es una operacionalización documental candidata de Ψ, no una definición única del índice ni una medida validada de integración holosemiótica.

## 2. Delimitación del constructo

### 2.1 Definición

> **Ψ (versión piloto)** es un índice experimental de **articulación semiótica documentada** entre niveles relevantes de un caso, durante un episodio y una ventana de observación definidos.

### 2.2 Qué mide y qué no mide

Ψ mide la calidad documentada de las relaciones de interpretación entre niveles semióticos en un caso concreto. **No mide** la salud global de la persona, su valor personal, su autonomía, ni la integración biológica real de sus procesos: mide lo que consta documentalmente como articulación, dentro de una ventana declarada. Un Ψ bajo puede reflejar ausencia o fallo de articulación, pero también insuficiencia documental (véase la regla de datos faltantes, sección 5.3).

### 2.3 Unidad elegible de observación

La unidad de observación es la **oportunidad de interpretación prevista por el protocolo**, seleccionada con independencia de que la interpretación se haya realizado o documentado satisfactoriamente. Esta regla evita la selección preferente de episodios bien documentados, que sesgaría el índice al alza. Al observar cada oportunidad, se distinguen dos estados:

- **Registro disponible** que permite observar la ausencia o el fallo de articulación: la oportunidad puede recibir puntuación baja (no cero automático).
- **Registro inaccesible o información insuficiente para juzgar:** dato faltante; la oportunidad no se puntúa (sección 5.3).

**Regla de permanencia en el cálculo:** todas las oportunidades predefinidas y evaluables permanecen en el cálculo, aunque la interpretación prevista no se produzca; se puntúan según la rúbrica (normalmente con puntuaciones bajas). Solo la evidencia inaccesible o insuficiente para juzgar se trata como dato faltante. Las interacciones ajenas al objetivo del protocolo se excluyen por alcance previamente, no según el resultado observado. **El informe de toda medición incluye, por relación, el número de oportunidades previstas, evaluables y faltantes.**

**Criterio de semiosis (registro descriptivo):** en la descripción de cada oportunidad se registra si la diferencia fue tomada como representante de algo para un intérprete (atribución de significado, no solo efecto fisiológico o mecánico). Este registro es parte del dato y responde a la cuestión abierta del marco (qué distingue una relación semiótica de una interacción meramente causal); no retira oportunidades del cálculo.

## 3. Unidades de observación

- **Caso:** un paciente (persona-sujeto holónico) con su HoloSemioticProfile.
- **Oportunidad:** episodio previsto por el protocolo en el que cabe interpretación entre niveles (una consulta, un informe susceptible de interpretación, una decisión registrable, una narrativa revisable).
- **Ventana:** período declarado de observación (p. ej., 90 días). Ψ siempre refiere a una ventana; no existe Ψ "de la persona" al margen de ventanas.
- **Relación dirigida** \(e\): par ordenado entre niveles semióticos (p. ej., Biosemiótico → Narrativo-simbólico: un resultado analítico incorporado a la narrativa del paciente). El protocolo de cada caso **predefine** el conjunto \(E\) de relaciones pertinentes y declara las excluidas por alcance, con justificación. La elección de relaciones debe preceder al examen de resultados y no favorecer una puntuación determinada.

**Nota sobre las distinciones estructurales:** los cinco niveles semióticos de la ontología (biosemiótico, lingüístico-autopoiético, cibernético-reflexivo, narrativo-simbólico, ético-legal) y los holones H-0 a H-4 no son automáticamente equivalentes ni tienen correspondencia uno a uno. El protocolo debe declarar qué relaciones entre niveles observa y por qué; no se fuerzan todos los pares posibles.

## 4. Rúbrica anclada

Cada oportunidad se puntúa con una rúbrica de tres criterios con **anclajes acumulativos** (propuesta pendiente de evaluación por panel experto). Tratar los anclajes como valores igualmente espaciados y promediables es una convención de diseño pendiente de evaluación, no una propiedad demostrada.

**C1. Identificación del signo y del intérprete**
| Anclaje | Descripción (acumulativa) |
|---|---|
| 0 | Ningún componente documentado, con registro suficiente para evaluarlo |
| 0.25 | Soporte material registrado |
| 0.5 | Lo anterior, más la identificación de qué representa (signo) |
| 0.75 | Lo anterior, más la identificación del intérprete y del propósito |
| 1.0 | Lo anterior, más el registro del sistema de procedencia del signo |

**C2. Traducción entre niveles**
| Anclaje | Descripción (acumulativa) |
|---|---|
| 0 | Sin traducción documentada, con registro suficiente para evaluarla |
| 0.25 | Traducción registrada, sin verificación del referente |
| 0.5 | Lo anterior, más la conservación verificada del referente |
| 0.75 | Lo anterior, más la explicitación del contexto |
| 1.0 | Lo anterior, más la explicitación de la regla interpretativa |

**C3. Trazabilidad de la comprobación y del efecto**
| Anclaje | Descripción (acumulativa) |
|---|---|
| 0 | Ningún componente documentado, con registro suficiente para evaluarlo |
| 0.25 | Interpretación registrada |
| 0.5 | Lo anterior, más el efecto registrado |
| 0.75 | Lo anterior, más el procedimiento de comprobación o revisión registrado |
| 1.0 | Lo anterior, más el resultado de esa comprobación y la eventual revisión registrados |

La puntuación de la oportunidad es \(q_{er} = (C_1 + C_2 + C_3)/3 \in [0,1]\). Ejemplo: una oportunidad con C1 = 0.75, C2 = 0.5, C3 = 0.25 tiene \(q = 0.5\).

### 4.1 Resultado de la revisión de la rúbrica (17 de octubre de 2026)

Revisión de calidad ejecutada sobre la versión anterior de esta especificación, con los siguientes resultados:

1. **Acumulación:** los anclajes de C1, C2 y C3 fueron reescritos como acumulativos (cada nivel incluye los anteriores), corrigiendo la versión previa en la que C3 contenía niveles no ordenados (efecto sin comprobación frente a comprobación sin efecto).
2. **Observabilidad:** cada anclaje fue reformulado para exigir únicamente contenido verificable en el registro (qué consta), no juicios sobre la persona.
3. **Distinción cero/dato faltante:** el ancla 0 de cada criterio exige expresamente "registro suficiente para evaluarlo", separándolo del dato faltante (sección 5.3).
4. **Regla de puntuación añadida:** cada criterio se puntúa estrictamente a partir de lo que consta en el registro, sin inferencias más allá de la documentación.
5. **Convención señalada:** el espaciado igual de los anclajes y su promediación en \(q\) se mantienen marcados como convención de diseño pendiente de evaluación, no como propiedad demostrada.

La revisión por panel experto independiente (fase 1 del plan de validación) sigue pendiente; esta revisión es un control de calidad interno y no la sustituye.

## 5. Fórmula

### 5.1 Articulación por relación

Para cada relación \(e \in E\) con \(n_e\) oportunidades observadas:

\[c_e = \frac{1}{n_e}\sum_{r=1}^{n_e} q_{er}\]

### 5.2 Índice compuesto

\[\Psi_{\text{piloto}} = 100 \cdot \frac{\sum_{e \in E} v_e \, c_e}{\sum_{e \in E} v_e}\]

Condiciones de definición: \(E \neq \varnothing\) (al menos una relación aplicable) y \(v_e > 0\) para todo \(e\); con ellas, el rango \([0, 100]\) queda justificado. **Los pesos iguales (\(v_e = 1\)) son una convención inicial transparente, no un resultado empírico.** El escalar Ψ nunca se publica solo: se acompaña obligatoriamente del perfil de relaciones (\(c_e\) de cada relación), el número de observaciones (\(n_e\)) y la cobertura.

### 5.3 Regla de datos faltantes y no estimabilidad

Se distinguen tres estados que no deben confundirse:

1. **Ausencia o fallo observado de articulación:** la oportunidad fue observada con registro disponible y la articulación no se produjo o falló (puntuaciones bajas). Cuenta en el cálculo.
2. **Dato faltante:** registro inaccesible o información insuficiente para juzgar la oportunidad. No cuenta como 0; se marca "no evaluable" y se registra su frecuencia.
3. **Relación excluida por alcance:** declarada y justificada en el protocolo del caso antes del examen de resultados. Excluida del conjunto \(E\) de forma explícita (nunca por renormalización silenciosa).

**Regla de suficiencia:** si alguna relación aplicable no alcanza el mínimo de oportunidades evaluables fijado por el protocolo (\(n_{\min}\), propuesto inicialmente: 2), Ψ se comunica como **"no estimable"** para esa ventana — no se recalcula excluyéndola en silencio. La suficiencia observacional se registra en una variable propia (propuesta: `suficienciaObservacional`).

### 5.4 Sobre `cierreOperacional`

Esta especificación **no operacionaliza ni modifica `cierreOperacional`**, concepto previo de la ontología cuyo significado (en la tradición autopoiética) no equivale a superar una puntuación ni a completar una evaluación. La suficiencia observacional del protocolo se registra mediante la variable distinta de la sección 5.3. No se proponen bandas clínicas ("fragmentado/integrado") ni puntos de corte: cualquier categorización exigiría calibración empírica que no existe.

## 6. Ejemplo numérico (enteramente sintético)

Caso sintético. Ventana: 90 días. Protocolo del caso: conjunto \(E\) con 5 relaciones incluidas por alcance y 1 relación excluida previamente por alcance del protocolo (exclusión documentada antes del examen de resultados, no por falta de registros).

Observaciones por relación (valores de \(q\) ya promediados por oportunidad según la rúbrica):

| Relación | Oportunidades \(q\) | \(n_e\) | \(c_e\) |
|---|---|---|---|
| Biosemiótico → Narrativo-simbólico | 0.50, 0.75, 0.50, 1.00 | 4 | 0.6875 |
| Narrativo-simbólico → Cibernético-reflexivo | 0.25, 0.50, 0.25 | 3 | 0.3333 |
| Ético-legal → Biosemiótico | 0.75, 1.00 | 2 | 0.8750 |
| Lingüístico-autopoiético → Cibernético-reflexivo | 0.50, 0.50, 0.25 | 3 | 0.4167 |
| Biosemiótico → Cibernético-reflexivo | 0.50, 0.25 | 2 | 0.3750 |

Suficiencia (\(n_{\min} = 2\)): cumplida en las cinco relaciones incluidas. Pesos iguales:

\[\Psi_{\text{piloto}} = 100 \cdot \frac{0.6875 + 0.3333 + 0.8750 + 0.4167 + 0.3750}{5} = 100 \cdot \frac{2.6875}{5} = 53.75 \approx 53.8\]

Comprobación de la suma: \(0.6875 + 0.3333 = 1.0208\); \(+ 0.8750 = 1.8958\); \(+ 0.4167 = 2.3125\); \(+ 0.3750 = 2.6875\). Dividido entre 5: \(0.5375\) → **Ψ = 53.8** (redondeado).

**Publicación del resultado (formato obligatorio):** Ψ = 53.8 · ventana 90 días · 14 oportunidades evaluables en 5 relaciones · oportunidades por relación (previstas/evaluables/faltantes): 4/4/0 · 3/3/0 · 2/2/0 · 3/3/0 · 2/2/0 · 5/5 relaciones incluidas suficientemente observadas (1 excluida previamente por alcance) · perfil de relaciones: 0.69 / 0.33 / 0.88 / 0.42 / 0.38. El ejemplo es sintético y no admite interpretación clínica alguna.

## 7. Módulo aplicado en la ontología (v3.1 del repositorio)

Con la aprobación del autor, el módulo `caps_psi_measurement_v1_0.ttl` fue añadido al repositorio de la ontología (versión v3.1). A diferencia del boceto preliminar, el módulo aplicado incorpora como datos de cada medición la ventana (inicio/fin), la procedencia del registro, la versión de fórmula, la cobertura y el número de oportunidades, además de las clases `holosem:PsiMeasurement` y `holosem:RelacionDirigida` con sus propiedades. El módulo es una **representación declarativa**: expresa la rúbrica y la fórmula en anotaciones, no las calcula ni impone restricciones numéricas; el cálculo corresponde al procedimiento descrito en esta especificación. El módulo no operacionaliza ni modifica `holosem:cierreOperacional`.

**Pruebas realizadas sobre el módulo antes de su publicación:** (i) validación de sintaxis Turtle con rdflib (96 tripletas); (ii) carga conjunta del módulo y de la ontología v3.0 (732 tripletas) en un mismo grafo, sin conflictos de nombres; (iii) verificación de que las clases y propiedades referidas del módulo existen en la ontología base. **No se ha verificado:** resolución automática de `owl:imports` por parte de herramientas externas, consistencia OWL-DL con razonadores (p. ej. HermiT) ni ejecución de la fórmula (el módulo es declarativo).

## 8. Plan de validación

Tomando como referencia general el manual OECD/JRC ([2008](https://doi.org/10.1787/9789264043466-en)) —cuyas recomendaciones verificadas son los principios de transparencia, marco teórico previo y análisis de sensibilidad—, las fases siguientes son propuestas específicas de este documento:

1. **Validez de contenido:** revisión de la rúbrica y del conjunto de relaciones por panel experto (semiótica, medicina, metodología); evaluación de si los anclajes acumulativos representan el constructo.
2. **Manual de codificación y fiabilidad:** manual de codificación; doble codificación de oportunidades por evaluadores independientes. El estadístico de acuerdo debe elegirse según el nivel de medición: para las categorías ordinales de los anclajes, un estadístico de acuerdo ordinal (p. ej. kappa ponderado); para las puntuaciones agregadas \(q\) y \(c_e\), un estadístico de acuerdo en puntuaciones continuas (p. ej. ICC). No son intercambiables; la elección es una decisión metodológica pendiente.
3. **Prueba de factibilidad:** aplicación del protocolo a un número pequeño de casos reales (con consentimiento y aprobación ética); registro de tiempos, datos faltantes y sesgos lingüísticos/contextuales.
4. **Datos faltantes y exclusiones por alcance:** auditoría de la frecuencia y motivos de los tres estados de la sección 5.3, para verificar que la exclusión por alcance no enmascara datos faltantes.
5. **Evidencia convergente externa:** contraste del perfil de relaciones con evaluaciones independientes de la calidad documental del caso (otro instrumento, otros evaluadores). Esta evidencia puede aportar convergencia, pero no demuestra integración biológica ni semiosis entre holones: el constructo delimitado es la articulación documentada.
6. **Pesos, agregación e incertidumbre:** análisis de sensibilidad a los pesos (igual frente a ponderado por expertos), al esquema de agregación y a los anclajes; análisis de incertidumbre del escalar.
7. **Naturaleza del índice:** determinar si Ψ es un índice **formativo** (las relaciones definen el constructo) o **reflectivo** (las relaciones reflejan un constructo latente). La hipótesis de trabajo es formativa; de confirmarse, no todas las pruebas psicométricas clásicas serían pertinentes. La verificación de esta hipótesis con literatura metodológica específica queda como tarea pendiente.

## 9. Límites y falsabilidad

- **Límite principal:** la fórmula cuantifica la rúbrica elegida; no demuestra que la rúbrica mida articulación semiótica entre holones. Refutación posible: si oportunidades bien documentadas no discriminan casos según criterios documentales independientes, la rúbrica falla como instrumento.
- **Riesgo de pseudoprecisión:** un escalar con dos decimales puede sugerir una precisión que la observación no tiene; por eso el escalar se publica siempre con su perfil y cobertura.
- **Convencionalidad:** pesos iguales, \(n_{\min} = 2\), el espaciado de anclajes y su promediación son convenciones iniciales; cualquier uso comparativo exige el análisis de sensibilidad previo.
- **Dependencia documental:** Ψ mide lo documentado; sistemas de registro distintos producirán valores distintos. Las comparaciones entre casos solo son legítimas con protocolos idénticos.

## Referencias

1. Nardo, M., Saisana, M., Saltelli, A., Tarantola, S., Hoffmann, A. & Giovannini, E. (2008). Handbook on Constructing Composite Indicators: Methodology and User Guide. OECD/JRC. [https://doi.org/10.1787/9789264043466-en](https://doi.org/10.1787/9789264043466-en)
2. Carmona Aguirre, S. (2026). CAPS Digital HoloSemiótica Ontology v3.0. Zenodo. [https://doi.org/10.5281/zenodo.21023177](https://doi.org/10.5281/zenodo.21023177)
3. Documento marco: Holosemiótica: propuesta de un marco holónico para el análisis de los procesos de significación en complejidad y medicina (borrador, 2026).
