# Clase magistral: IA + R para análisis de datos genómicos

Nov 17, 2026 · @Héctor Martínez Gregorio

## Presentación de la clase

Al terminar esta sesión de 3 horas, cada estudiante habrá analizado tres conjuntos de datos reales de artículos publicados con R, sin escribir código desde cero: la IA escribe el script y el estudiante lo pide bien, lo ejecuta, lo verifica e interpreta los resultados.

**Público:** estudiantes de posgrado en ciencias biológicas, biomédicas o agronómicas. No se requiere saber programar; sí conocer estadística básica (media, varianza, valor p).

**Idea central:** la IA es un asistente que escribe código, no un oráculo que decide. El científico sigue siendo responsable de la pregunta, del diseño y de la interpretación.

### Objetivos de aprendizaje

1. Explicar en lenguaje sencillo qué es un modelo de lenguaje grande (LLM) y por qué se equivoca.
2. Redactar prompts que produzcan scripts de R correctos y reproducibles.
3. Ejecutar, depurar y verificar un script generado por IA.
4. Realizar un análisis de expresión diferencial (microarreglos y RNA-seq) y pruebas estadísticas clásicas.
5. Reconocer los riesgos: alucinaciones, datos sensibles, p-hacking y falta de reproducibilidad.

### Agenda (180 min)

| Bloque | Tiempo | Contenido | Formato |
| --- | --- | --- | --- |
| 1 | 0–25 min | Qué es un LLM | Exposición + demostración en vivo |
| 2 | 25–50 min | Prompt engineering para científicos | Exposición + ejercicio en parejas |
| 3 | 50–65 min | Preparar R/RStudio y el ciclo IA → script → verificar | Demostración |
| 4 | 65–100 min | Práctica 1: leucemia, Golub et al. 1999 | Taller guiado |
| — | 100–110 min | Descanso | — |
| 5 | 110–145 min | Práctica 2: RNA-seq airway, Himes et al. 2014 | Taller guiado |
| 6 | 145–165 min | Práctica 3: ANOVA y regresión, Chiaretti et al. 2004 | Taller autónomo |
| 7 | 165–180 min | Depuración, ética, reproducibilidad y cierre | Discusión |

### Materiales que deben traer

- Laptop con [R](https://cran.r-project.org) (versión 4.3 o superior) y [RStudio](https://posit.co/download/rstudio-desktop/) o Positron instalados.
- Una cuenta gratuita en al menos una IA: ChatGPT, Claude, Gemini o Copilot.
- Los paquetes de la sección de preparación instalados **antes** de la clase (la descarga de Bioconductor tarda 10–20 min).

## Módulo 1 — Qué es un LLM (25 min)

Un LLM es un programa que predice la siguiente palabra (token) más probable a partir del texto previo; no busca la verdad, busca lo plausible. Este módulo sigue el enfoque de MIT 6.S191 (Introduction to Deep Learning), Stanford CS324 (Large Language Models) y la charla "Intro to Large Language Models" de Andrej Karpathy.

### 1.1 La idea en cinco conceptos

| Concepto | Explicación para el aula | Analogía biológica |
| --- | --- | --- |
| Token | Fragmento de texto (\~¾ de palabra). El modelo lee y escribe tokens. | Un codón: unidad mínima de lectura |
| Entrenamiento | El modelo leyó billones de tokens (web, libros, código de GitHub) y ajustó sus parámetros para predecir el siguiente. | Selección: se conservan los parámetros que predicen mejor |
| Transformer y atención | Arquitectura (Vaswani et al., 2017) que pondera qué palabras previas importan para la siguiente. | Elementos reguladores que actúan a distancia sobre un gen |
| Ventana de contexto | Cantidad de texto que el modelo "ve" a la vez en una conversación. Lo que queda fuera, lo olvida. | Memoria de trabajo |
| Ajuste con retroalimentación humana (RLHF) | Fase final donde personas califican respuestas para que el modelo sea útil y siga instrucciones. | Domesticación de una especie silvestre |

### 1.2 Por qué sirve para R

- R tiene millones de scripts públicos (CRAN, Bioconductor, GitHub, Stack Overflow): el modelo ha visto muchos ejemplos de DESeq2, limma o ggplot2.
- El código se puede **verificar ejecutándolo**: si falla, el error es una pista objetiva. Esto no ocurre con un texto de discusión.

### 1.3 Por qué se equivoca (lo más importante de la clase)

- **Alucinaciones:** inventa funciones, argumentos, paquetes o referencias que suenan bien. Ejemplo típico: un argumento que no existe en `DESeq()`.
- **Desactualización:** su conocimiento tiene fecha de corte; las versiones de paquetes cambian.
- **Complacencia:** tiende a darte la razón. Si preguntas "¿es significativo, verdad?", buscará decir que sí.
- **No ve tus datos** a menos que se los muestres; supone nombres de columnas.
- **Errores estadísticos silenciosos:** un script puede correr sin errores y estar mal (p. ej., t-test sin corregir 3,000 comparaciones).

### 1.4 Demostración en vivo (5 min)

Escriba en la IA, frente al grupo: `¿Qué hace el argumento autoCorrect de la función DESeq()?` Muchas IAs inventan una respuesta convincente. Luego ejecute `?DESeq` en R y muestre que ese argumento no existe. Mensaje: **la documentación y la ejecución mandan, no la IA**.

### 1.5 Qué IA usar

| Herramienta | Ventaja para esta clase | Precaución |
| --- | --- | --- |
| ChatGPT (OpenAI) | Puede ejecutar código y leer archivos en su entorno de análisis | Ejecuta Python, no R, en su sandbox |
| Claude (Anthropic) | Explicaciones largas y código bien comentado; lee archivos adjuntos | Verificar versiones de paquetes |
| Gemini (Google) | Integrado con Google Drive y Colab | Igual que las demás: verificar |
| GitHub Copilot / asistentes en RStudio o Positron | Sugiere código dentro del editor | Menos explicación; ideal cuando ya hay un script |
|  |  |  |

Cualquiera sirve: la habilidad que se enseña es **cómo pedir y cómo verificar**, y esa se transfiere entre herramientas.

## Módulo 2 — Prompts para científicos (25 min)

Un buen prompt para análisis de datos tiene siete partes; con ellas la IA deja de adivinar. El esquema adapta las guías de MIT Sloan Teaching & Learning Technologies ("Effective Prompts for AI") y de Harvard University Information Technology sobre IA generativa: dar contexto, ser específico, pedir un formato e iterar.

### 2.1 Anatomía: el método R-C-D-T-F-R-V

| Parte | Qué decir | Ejemplo |
| --- | --- | --- |
| **R**ol | Quién debe ser la IA | "Actúa como bioinformático experto en R y Bioconductor y como profesor paciente." |
| **C**ontexto | Quién eres y para qué | "Soy estudiante de posgrado en biología, no sé programar." |
| **D**atos | Estructura real de los datos | Pegar la salida de `str()`, `head()` o `dim()`; nombre del paquete y del paper |
| **T**area | Pregunta biológica y análisis concreto | "Comparar expresión entre ALL y AML con t de Welch y corregir por FDR." |
| **F**ormato | Cómo quieres la respuesta | "Un solo script, por pasos numerados, con un comentario en español en cada línea." |
| **R**estricciones | Límites | "Usa solo paquetes de CRAN o Bioconductor; fija `set.seed(123)`; no inventes funciones." |
| **V**erificación | Cómo comprobarlo | "Indica qué salida debo esperar en cada paso y cómo sé si es correcta." |

### 2.2 Prompt malo vs. prompt bueno

Malo: `Hazme un análisis de expresión génica en R.`

La IA no sabe qué datos, qué diseño ni qué prueba. Inventará un archivo `datos.csv` y columnas que no existen.

Bueno (copiar y adaptar):

```
Actúa como bioinformático experto en R/Bioconductor y como profesor paciente.
Soy estudiante de posgrado en biología y no sé programar.

DATOS: uso el objeto `golub` del paquete multtest (Golub et al., 1999, Science).
Es una matriz de 3051 genes x 38 pacientes; `golub.cl` vale 0 = ALL (27) y 1 = AML (11).

TAREA: identificar genes diferencialmente expresados entre ALL y AML.
1) prueba t de Welch por gen, 2) corrección de Benjamini-Hochberg,
3) tabla de los 20 genes con menor FDR, 4) PCA coloreado por grupo.

FORMATO: un solo script de R por pasos numerados, con comentarios en español.
RESTRICCIONES: solo CRAN/Bioconductor, set.seed(123), no inventes argumentos.
VERIFICACIÓN: dime qué debo ver después de cada paso y cómo interpretarlo.
```

### 2.3 Cinco técnicas que mejoran el resultado

1. **Mostrar los datos:** pegar `str(objeto)` evita la mitad de los errores.
2. **Pedir pasos pequeños:** "Dame solo el paso 1"; ejecutar; luego pedir el paso 2.
3. **Pedir que pregunte:** "Antes de escribir código, hazme las preguntas que necesites sobre mi diseño experimental."
4. **Pedir alternativas y supuestos:** "¿Qué supuestos tiene esta prueba y cómo los verifico en mis datos?"
5. **Pedir que se critique:** "Revisa tu script como si fueras un revisor de la revista. ¿Qué está mal o es débil?"

### 2.4 Ejercicio en parejas (8 min)

Cada pareja escribe un prompt malo y uno bueno para la misma pregunta: "¿Cambia la expresión de un gen tras un tratamiento?". Comparan las respuestas de la IA y marcan en cuál aparecieron supuestos inventados.

## Módulo 3 — Preparar R y el ciclo de trabajo con IA (15 min)

Todo análisis con IA sigue el mismo ciclo: explorar los datos, pedir un paso, ejecutarlo, corregir con el error exacto y verificar contra lo esperado. Los datos de las tres prácticas vienen dentro de paquetes de Bioconductor, así que no hay que descargar archivos.

&#91;embedded content: ciclo de trabajo con IA · 6 pasos, 2 bucles de corrección\]

Un error de ejecución regresa a la IA con el mensaje exacto; un resultado que no coincide con lo esperado regresa al prompt. Solo lo verificado se interpreta.

### 3.1 Instalación (hacer antes de clase)

Copie esto en la consola de RStudio y presione Enter:

```r
install.packages(c("BiocManager", "ggplot2", "ggrepel", "pheatmap"))
BiocManager::install(c("multtest", "airway", "DESeq2", "ALL"))

# Verificación: si no aparece ningún error, todo está listo
library(DESeq2); library(airway); library(multtest); library(ALL)
sessionInfo()
```

Si aparece un error, ese es el primer ejercicio con IA: copie el mensaje completo y pídale a la IA que lo explique.

### 3.2 Los conjuntos de datos

| Práctica | Artículo | Paquete y objeto | Tamaño | Pregunta |
| --- | --- | --- | --- | --- |
| 1 | [Golub et al. 1999, Science](https://doi.org/10.1126/science.286.5439.531) | `multtest::golub` | 3,051 genes × 38 pacientes (27 ALL, 11 AML) | ¿Qué genes distinguen dos leucemias? |
| 2 | [Himes et al. 2014, PLoS ONE](https://doi.org/10.1371/journal.pone.0099625) | `airway::airway` | 63,677 genes × 8 muestras (4 líneas celulares × 2 tratamientos) | ¿Qué genes responden a dexametasona en músculo liso de vía aérea? |
| 3 | [Chiaretti et al. 2004, Blood](https://doi.org/10.1182/blood-2003-09-3243) | `ALL::ALL` | 12,625 sondas × 128 pacientes con datos clínicos | ¿Difiere la expresión de ABL1 entre subtipos moleculares? |

### 3.3 Reglas de oro del ciclo

1. **Explore antes de pedir.** Ejecute `str()`, `dim()` y `head()` y pegue la salida en el prompt.
2. **Un paso a la vez.** Ejecute cada bloque y mire el resultado antes de seguir.
3. **Pegue el error completo**, no lo resuma. Incluya la línea de código que lo produjo y `sessionInfo()` si es de paquetes.
4. **Verifique con hechos externos:** dimensiones, genes conocidos del paper, número de muestras por grupo.
5. **Guarde todo en un script `.R` o un documento Quarto**, no solo en la consola. Lo que no está en el script no es reproducible.

### 3.4 Prompt de arranque para cualquier dataset

```
Tengo este objeto en R. Esta es la salida de str() y dim():
[PEGAR AQUÍ]
Explícame en lenguaje sencillo qué contiene, qué son filas y columnas,
y qué variables definen los grupos experimentales. No escribas análisis todavía.
```

## Práctica 1 — Leucemia ALL vs. AML con microarreglos (35 min)

Con 3,051 genes, 1,078 salen con p < 0.05 sin corregir, pero solo 695 sobreviven a la corrección FDR y 103 a Bonferroni: esa diferencia es la lección estadística central de la práctica. Datos: Golub et al. (1999), el artículo que inauguró la clasificación de cáncer por expresión génica.

### Paso 1 — Cargar y explorar

Ejecute:

```r
library(multtest)
data(golub)
dim(golub); table(golub.cl); head(golub.gnames)
```

Prompt a la IA: use el **prompt de arranque (3.4)** pegando esa salida.

**Punto de control:** 3051 filas, 38 columnas; `golub.cl` tiene 27 ceros (ALL) y 11 unos (AML).

### Paso 2 — Prueba t por gen y corrección múltiple

Use el **prompt bueno de la sección 2.2**. Añada al final:

```
Explícame también por qué no basta con p < 0.05 cuando hago 3051 pruebas,
y compara el número de genes significativos sin corrección, con FDR (BH) y con Bonferroni.
```

### Paso 3 — PCA

```
Ahora haz un PCA de las 38 muestras (las muestras son las columnas),
escalando los genes, y grafícalo con ggplot2 coloreado por ALL/AML.
Dime qué porcentaje de varianza explica cada componente.
```

### Script de referencia (para el docente)

Probado en R 4.6 con multtest de Bioconductor:

```r
library(multtest); library(ggplot2)
data(golub)
grupo <- factor(golub.cl, levels = c(0, 1), labels = c("ALL", "AML"))

# 1) t de Welch por gen
p   <- apply(golub, 1, function(x) t.test(x[grupo == "ALL"], x[grupo == "AML"])$p.value)
dif <- rowMeans(golub[, grupo == "AML"]) - rowMeans(golub[, grupo == "ALL"])

# 2) Corrección por pruebas múltiples
fdr <- p.adjust(p, method = "BH")
c(sin_correccion = sum(p < 0.05), FDR = sum(fdr < 0.05),
  Bonferroni = sum(p.adjust(p, "bonferroni") < 0.05))

res <- data.frame(sonda = golub.gnames[, 3], gen = golub.gnames[, 2],
                  dif = dif, p = p, fdr = fdr)
res <- res[order(res$fdr), ]
head(res, 20)

# 3) PCA: muestras en filas
pca <- prcomp(t(golub), scale. = TRUE)
summary(pca)$importance[2, 1:3]
df <- data.frame(PC1 = pca$x[, 1], PC2 = pca$x[, 2], grupo = grupo)
ggplot(df, aes(PC1, PC2, color = grupo)) + geom_point(size = 3) + theme_minimal()
```

### Resultados esperados (para verificar lo que dio la IA)

| Verificación | Valor esperado |
| --- | --- |
| Genes con p < 0.05 | 1,078 |
| Genes con FDR < 0.05 | 695 |
| Genes con Bonferroni < 0.05 | 103 |
| Gen más significativo | X95735\_at (Zyxin), FDR ≈ 8.5 × 10⁻⁹, mayor en AML |
| Varianza explicada PC1 / PC2 | 15.6 % / 9.4 % |

Zyxin aparece también entre los genes informativos del artículo original: si la IA lo encuentra, es una señal de que el análisis va bien.

### Preguntas para discutir

1. Si hubiéramos reportado los 1,078 genes, ¿cuántos falsos positivos esperaríamos solo por azar? (Respuesta: 3051 × 0.05 ≈ 153.)
2. ¿Por qué la IA eligió t de Welch y no t de Student? ¿Qué supuesto cambia?
3. Pida a la IA: "¿Qué limitaciones tiene usar 38 pacientes para 3051 genes?" y evalúe su respuesta.

## Práctica 2 — RNA-seq: respuesta a dexametasona (35 min)

La dexametasona cambia significativamente 4,081 genes (FDR < 0.05) en células de músculo liso de vía aérea, y los genes clásicos de respuesta a glucocorticoides (FKBP5, KLF15, DUSP1, CRISPLD2) aparecen arriba. Datos: Himes et al. (2014); el flujo sigue el vignette oficial de DESeq2 ([Love, Huber y Anders 2014](https://doi.org/10.1186/s13059-014-0550-8)) y los talleres de RNA-seq del [Harvard Chan Bioinformatics Core](https://hbctraining.github.io).

### Concepto clave antes de pedir el script

RNA-seq produce **conteos** (números enteros), no intensidades continuas: por eso no se usa t-test sino un modelo binomial negativo. Además, cada línea celular se midió con y sin tratamiento: es un **diseño pareado**, y el modelo debe incluir la línea celular (`~ cell + dex`). Si la IA propone `~ dex` solo, está ignorando el diseño; es un buen error para discutir.

### Paso 1 — Explorar

```r
library(airway); data(airway)
airway
colData(airway)
```

**Punto de control:** 63,677 genes × 8 muestras; 4 líneas celulares (N61311, N052611, N080611, N061011), cada una `trt` y `untrt`.

### Paso 2 — El prompt

```
Actúa como bioinformático experto en RNA-seq y Bioconductor y explícame como a un biólogo.

DATOS: objeto `airway` (RangedSummarizedExperiment) del paquete airway,
Himes et al. 2014, PLoS ONE. Esta es la salida de colData(airway):
[PEGAR AQUÍ]
Cada línea celular (columna cell) se midió sin tratar (untrt) y con dexametasona (trt).

TAREA con DESeq2, por pasos numerados:
1) poner untrt como referencia; 2) crear el DESeqDataSet con un diseño que
controle el efecto de la línea celular; 3) filtrar genes poco expresados;
4) correr DESeq y resumir resultados con alpha = 0.05; 5) PCA con vst;
6) volcano plot con ggplot2; 7) heatmap de los 30 genes más significativos;
8) guardar la tabla de resultados en CSV.

FORMATO: un script con comentarios en español. Explica qué es log2FoldChange y padj.
RESTRICCIONES: no inventes argumentos; si no estás seguro de una función, dilo.
VERIFICACIÓN: dime qué debo esperar en el PCA y cómo sé si el diseño es correcto.
```

### Script de referencia (para el docente)

Probado en R 4.6 con DESeq2 y airway 1.32:

```r
library(airway); library(DESeq2); library(ggplot2); library(ggrepel); library(pheatmap)
data(airway)
airway$dex <- relevel(airway$dex, ref = "untrt")

# 1) Objeto DESeq2: diseño pareado por línea celular
dds <- DESeqDataSet(airway, design = ~ cell + dex)
dds <- dds[rowSums(counts(dds) >= 10) >= 4, ]   # filtro de genes poco expresados

# 2) Expresión diferencial
dds <- DESeq(dds)
res <- results(dds, contrast = c("dex", "trt", "untrt"), alpha = 0.05)
summary(res)

# 3) Control de calidad: PCA sobre datos transformados
vsd <- vst(dds, blind = FALSE)
plotPCA(vsd, intgroup = c("dex", "cell"))

# 4) Volcano plot
df <- as.data.frame(res); df$gen <- rownames(df)
df$sig <- !is.na(df$padj) & df$padj < 0.05 & abs(df$log2FoldChange) > 1
marcar <- c(ENSG00000096060 = "FKBP5", ENSG00000103196 = "CRISPLD2",
            ENSG00000163884 = "KLF15", ENSG00000120129 = "DUSP1")
df$etiqueta <- marcar[df$gen]
ggplot(df, aes(log2FoldChange, -log10(pvalue), color = sig)) +
  geom_point(alpha = 0.4, size = 1) +
  geom_text_repel(aes(label = etiqueta), color = "black", na.rm = TRUE) +
  scale_color_manual(values = c("grey60", "firebrick")) + theme_minimal()

# 5) Heatmap de los 30 genes más significativos
top <- head(order(res$padj), 30)
mat <- assay(vsd)[top, ]; mat <- mat - rowMeans(mat)
pheatmap(mat, annotation_col = as.data.frame(colData(vsd)[, c("dex", "cell")]))

# 6) Guardar resultados
write.csv(as.data.frame(res[order(res$padj), ]), "airway_DESeq2_resultados.csv")
```

### Resultados esperados

| Verificación | Valor esperado |
| --- | --- |
| Genes tras el filtro | 16,139 |
| Genes con padj < 0.05 | 2,190 suben, 1,891 bajan |
| padj < 0.05 y \|log2FC\| > 1 | 951 |
| PCA | PC1 (48 %) separa tratamiento; PC2 (24 %) separa líneas celulares |
| FKBP5 / KLF15 / CRISPLD2 | log2FC ≈ 4.0 / 4.5 / 2.6 (todos suben) |

Un log2FC de 4 significa que el gen se expresa 2⁴ = 16 veces más con dexametasona. CRISPLD2 es el gen que Himes et al. destacaron por su relación con el asma.

### Preguntas para discutir

1. Corra el modelo con `~ dex` en lugar de `~ cell + dex`. ¿Cuántos genes significativos pierde? ¿Por qué?
2. Pida a la IA: "¿Por qué algunos padj son NA?" y verifique su respuesta en `?results` (filtrado independiente).
3. ¿Qué dice el PCA: es mayor la variación por tratamiento o por donante?

## Práctica 3 — Estadística clásica con datos clínicos (20 min, autónoma)

La expresión de ABL1 es unas 2 veces mayor (log2 ≈ +1.05) en pacientes con la fusión BCR/ABL que en los demás subtipos (ANOVA p = 7 × 10⁻¹⁴), y el resultado se mantiene con pruebas que no asumen normalidad ni varianzas iguales. Datos: 128 pacientes con leucemia linfoblástica aguda de Chiaretti et al. (2004), con edad, sexo y subtipo molecular.

Esta práctica la hacen los estudiantes solos: solo reciben la pregunta y el prompt. El objetivo es que la IA proponga las pruebas y que ellos **verifiquen los supuestos**.

### El prompt

```
Actúa como bioestadístico y profesor. Uso el ExpressionSet `ALL` del paquete ALL
(Chiaretti et al. 2004, Blood). pData(ALL) tiene las columnas BT (tipo celular),
mol.biol (subtipo molecular), age y sex. La sonda de ABL1 es "1636_g_at".

PREGUNTA: ¿difiere la expresión de ABL1 entre los subtipos BCR/ABL, NEG,
ALL1/AF4 y E2A/PBX1 en pacientes con leucemia de células B?

TAREA: 1) preparar los datos; 2) boxplot; 3) ANOVA y Tukey;
4) verificar supuestos y proponer alternativas si no se cumplen;
5) regresión lineal ajustando por edad y sexo; 6) probar si el subtipo se asocia con el sexo.

ANTES de escribir código, explícame qué prueba usarás en cada paso y por qué.
Después, dame el script con comentarios en español.
```

### Script de referencia (para el docente)

```r
library(ALL); library(ggplot2)
data(ALL)
pd <- pData(ALL)

# 1) Solo leucemias de células B y los 4 subtipos con n >= 5
b <- grepl("^B", pd$BT)
d <- pd[b, c("age", "sex", "mol.biol")]
d <- d[d$mol.biol %in% c("BCR/ABL", "NEG", "ALL1/AF4", "E2A/PBX1"), ]
d$mol <- droplevels(d$mol.biol)
d$ABL1 <- exprs(ALL)["1636_g_at", rownames(d)]   # sonda de ABL1 (hgu95av2)
table(d$mol)

# 2) Visualizar
ggplot(d, aes(mol, ABL1, fill = mol)) + geom_boxplot(alpha = 0.5) +
  geom_jitter(width = 0.15) + theme_minimal()

# 3) ANOVA y comparaciones post hoc
fit <- aov(ABL1 ~ mol, data = d)
summary(fit)
TukeyHSD(fit)

# 4) Supuestos
shapiro.test(residuals(fit))          # normalidad de residuos
bartlett.test(ABL1 ~ mol, data = d)   # homogeneidad de varianzas
oneway.test(ABL1 ~ mol, data = d)     # ANOVA de Welch (no asume varianzas iguales)
kruskal.test(ABL1 ~ mol, data = d)    # alternativa no paramétrica

# 5) Regresión lineal ajustando por edad y sexo
modelo <- lm(ABL1 ~ mol + age + sex, data = d)
summary(modelo)
par(mfrow = c(2, 2)); plot(modelo)

# 6) Variables categóricas: ¿se asocia el subtipo con el sexo?
tab <- table(d$mol, d$sex); tab
chisq.test(tab)
fisher.test(tab)
```

### Resultados esperados

| Prueba | Resultado | Interpretación |
| --- | --- | --- |
| Tamaño por grupo | BCR/ABL 37, NEG 42, ALL1/AF4 10, E2A/PBX1 5 | Grupos desbalanceados |
| ANOVA | F = 31.1, p = 6.9 × 10⁻¹⁴ | Al menos un grupo difiere |
| Tukey | Solo BCR/ABL difiere de los otros tres (p < 0.003) | BCR/ABL tiene más ABL1 |
| Shapiro-Wilk (residuos) | p = 0.15 | Normalidad aceptable |
| Bartlett | p = 0.020 | Varianzas distintas: usar Welch |
| ANOVA de Welch | F = 29.0, p = 3.0 × 10⁻⁸ | La conclusión se mantiene |
| Kruskal-Wallis | χ² = 46.0, p = 5.8 × 10⁻¹⁰ | La conclusión se mantiene |
| Regresión (n = 90) | BCR/ABL +1.05 (p = 1.4 × 10⁻⁷); sexo M +0.35 (p = 0.002); edad p = 0.057 | Efecto robusto al ajustar |
| χ² subtipo × sexo | p = 0.45, con advertencia | Celdas pequeñas: usar Fisher (p = 0.47) |

### Preguntas para discutir

1. La sonda mide ABL1, pero el gen de fusión BCR-ABL1 incluye parte de ABL1. ¿Es esto un descubrimiento o un resultado esperado por la biología? (Un buen control positivo.)
2. La regresión usa 90 de 94 pacientes. Pida a la IA que encuentre por qué (valores faltantes en edad o sexo).
3. El efecto del sexo es significativo. ¿Lo reportarías? ¿Cuántas pruebas hiciste en total en esta práctica? (Discusión sobre p-hacking.)

## Depuración, verificación, ética y reproducibilidad (15 min)

Un script que corre sin errores no es un script correcto: la verificación es trabajo del científico, no de la IA.

### Errores frecuentes y qué decirle a la IA

| Error en R | Causa típica | Prompt de corrección |
| --- | --- | --- |
| `there is no package called 'X'` | Paquete no instalado | "¿El paquete X está en CRAN o en Bioconductor? Dame el comando exacto para instalarlo." |
| `could not find function "X"` | Falta `library()` o la función no existe | "¿En qué paquete está X? Si no existe, reemplaza por una función real." |
| `unused argument (X)` | Argumento inventado o de otra versión | "Revisa la documentación de la función; tengo esta versión: \[pegar packageVersion()\]." |
| `object 'X' not found` | Nombre de columna u objeto supuesto | "Este es mi str(): \[pegar\]. Usa los nombres reales." |
| `subscript out of bounds` | Fila/columna inexistente | "Mi objeto tiene estas dimensiones: \[pegar dim()\]." |
| Corre, pero el resultado es raro | Error lógico o estadístico | "Explícame línea por línea qué hace este código y qué supuestos hace." |

### Lista de verificación antes de creer un resultado

- [ ] Las dimensiones y el número de muestras por grupo coinciden con el artículo.
- [ ] El grupo de referencia (control) es el correcto.
- [ ] El diseño incluye los factores pareados o de lote.
- [ ] Se corrigió por pruebas múltiples.
- [ ] Se verificaron los supuestos de la prueba.
- [ ] Un control positivo conocido aparece (Zyxin, FKBP5, ABL1).
- [ ] Cada función desconocida se comprobó con `?funcion`.
- [ ] El script corre de principio a fin en una sesión nueva de R.

### Ética y políticas

- **Datos sensibles:** no suba datos de pacientes identificables a una IA pública. Comparta solo la estructura (`str()`, nombres de columnas) o datos simulados.
- **Autoría:** las recomendaciones del ICMJE y las políticas de Nature y Science indican que una IA no puede ser autora; su uso se declara en Métodos.
- **Responsabilidad:** usted firma el análisis. "Lo dijo la IA" no es una justificación metodológica.
- **P-hacking asistido:** pedir a la IA "otra prueba" hasta obtener p < 0.05 sigue siendo p-hacking. Defina el análisis antes de ver los resultados.

### Reproducibilidad

1. Guarde el análisis en un documento [Quarto](https://quarto.org) (`.qmd`): código, resultados y texto juntos.
2. Incluya `set.seed()` y `sessionInfo()` al final.
3. Para proyectos largos use `renv` para congelar las versiones de paquetes.
4. Guarde los prompts que usó junto al script: son parte de los métodos.

Ejemplo de declaración en Métodos: *"El código de R fue redactado con asistencia de \[IA, versión, fecha\] y fue revisado, ejecutado y verificado por los autores. Los scripts y prompts están disponibles en \[repositorio\]."*

## Evaluación, tarea y referencias

La tarea evalúa el proceso (prompts y verificación) tanto como el resultado, porque esa es la habilidad que se transfiere.

### Tarea (entrega en una semana)

Analice el RNA-seq de *Drosophila* de [Brooks et al. 2011, Genome Research](https://doi.org/10.1101/gr.108662.110) (paquete `pasilla` de Bioconductor): efecto del silenciamiento del gen *pasilla* con DESeq2. Entregue un documento Quarto renderizado con:

1. Los prompts usados, en orden.
2. El script final que corre de principio a fin.
3. Volcano plot, PCA y tabla de los 20 genes principales.
4. Un error que la IA cometió y cómo lo detectó.
5. Media página de interpretación biológica.

### Rúbrica (100 puntos)

| Criterio | Puntos | Excelente cuando… |
| --- | --- | --- |
| Calidad de los prompts | 25 | Usan las 7 partes R-C-D-T-F-R-V e incluyen la estructura real de los datos |
| Corrección del análisis | 25 | Diseño correcto (incluye `type` como covariable), FDR, referencia bien definida |
| Verificación | 20 | Lista de verificación completa y un error de la IA documentado |
| Interpretación | 20 | Conclusiones biológicas prudentes, sin exagerar la evidencia |
| Reproducibilidad | 10 | Quarto renderiza sin errores; incluye `sessionInfo()` |

### Referencias

**Artículos de los datos**

- Golub TR et al. (1999). Molecular classification of cancer: class discovery and class prediction by gene expression monitoring. *Science* 286:531–537. [doi](https://doi.org/10.1126/science.286.5439.531)
- Himes BE et al. (2014). RNA-Seq transcriptome profiling identifies CRISPLD2 as a glucocorticoid responsive gene that modulates cytokine function in airway smooth muscle cells. *PLoS ONE* 9:e99625. [doi](https://doi.org/10.1371/journal.pone.0099625)
- Chiaretti S et al. (2004). Gene expression profile of adult T-cell acute lymphocytic leukemia identifies distinct subsets of patients with different response to therapy and survival. *Blood* 103:2771–2778. [doi](https://doi.org/10.1182/blood-2003-09-3243)
- Brooks AN et al. (2011). Conservation of an RNA regulatory map between *Drosophila* and mammals. *Genome Research* 21:193–202. [doi](https://doi.org/10.1101/gr.108662.110)

**Métodos y software**

- Love MI, Huber W, Anders S (2014). Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. *Genome Biology* 15:550. [doi](https://doi.org/10.1186/s13059-014-0550-8)
- Benjamini Y, Hochberg Y (1995). Controlling the false discovery rate. *J. R. Stat. Soc. B* 57:289–300.
- Paquetes de Bioconductor: [DESeq2](https://bioconductor.org/packages/DESeq2), [airway](https://bioconductor.org/packages/airway), [multtest](https://bioconductor.org/packages/multtest), [ALL](https://bioconductor.org/packages/ALL), [pasilla](https://bioconductor.org/packages/pasilla).

**Cursos y guías sobre LLMs y prompts**

- MIT 6.S191, Introduction to Deep Learning: [introtodeeplearning.com](http://introtodeeplearning.com)
- Stanford CS324, Large Language Models: [stanford-cs324.github.io](https://stanford-cs324.github.io/winter2022/)
- Harvard CS50's Introduction to Artificial Intelligence with Python: [cs50.harvard.edu/ai](https://cs50.harvard.edu/ai/)
- MIT Sloan Teaching & Learning Technologies, Effective Prompts for AI: [mitsloanedtech.mit.edu](https://mitsloanedtech.mit.edu/ai/basics/effective-prompts/)
- Harvard Chan Bioinformatics Core, talleres de RNA-seq: [hbctraining.github.io](https://hbctraining.github.io)
- UC Santa Cruz Genome Browser, para ubicar genes y anotaciones: [genome.ucsc.edu](https://genome.ucsc.edu)
- Vaswani A et al. (2017). Attention Is All You Need. [arXiv:1706.03762](https://arxiv.org/abs/1706.03762)
- Karpathy A (2023). Intro to Large Language Models (conferencia, YouTube).

Los resultados esperados de las tres prácticas se obtuvieron ejecutando los scripts de referencia en R 4.6.1 (noviembre 2026). Los enlaces a cursos se citaron de memoria: conviene abrirlos antes de compartir el documento.
