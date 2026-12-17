########################################################################
############################## microbioma ##############################

i) Prompt para descarga 

Accede al proyecto NCBI SRA SRP326567 y descarga exclusivamente los experimentos AMPLICON (METAGENOMIC).

Descarga las lecturas crudas en formato FASTQ (.fastq.gz) y la metadata correspondiente a cada muestra en formato TSV.

Organiza los archivos en dos carpetas: metadata y fastq

Verifica que las descargas estén completas y que los identificadores de las muestras coincidan entre FASTQ y metadata. Excluye cualquier experimento que no corresponda a AMPLICON (METAGENOMIC).

Al final dame un reporte en PDF de la descarga

ii) Prompt para análisis del microbioma (mal formulado)

¿Qué pasos debemos seguir para procesar los datos descargados y obtener estadísticas descriptivas, así como información sobre el microbioma (composición y función genómica, ASVs, taxonomía, diversidad filogenética y composición del microbioma intestinal), para ello usa la metadata para “normal tissues” y “tumor tissues”?

Se debe incluir el análisis de diversidad alfa y beta, curvas de rarefacción, análisis de componentes principales (PCA), LEfSe, PICRUSt, Curvas ROC, 

Posteriormente, desarrolla un modelo de machine learning para clasificar las dos categorías: Normal y Tumor. Prueba técnicas de reducción de dimensionalidad.

Genera un documento (artefacto) que detalle el flujo de trabajo y los resultados, incluyendo curvas ROC, matrices de confusión y gráficos SHAP. Asimismo, incluye en el documento un código QR que enlace al mismo para su difusión. Explica qué modelos se utilizaron y por qué se eligieron.

iii) Prompt para el análisis 

Desarrolla un flujo de trabajo reproducible para comparar el microbioma de Normal tissues vs Tumor tissues, utilizando los datos de secuenciación y la metadata proporcionada.
1. Procesamiento: control de calidad, eliminación de quimeras, generación de ASVs, asignación taxonómica y estadísticas descriptivas.
2. Caracterización del microbioma: composición y abundancia taxonómica, diversidad alfa (Shannon, Simpson, Chao1 y Faith's PD), diversidad beta (Bray-Curtis y UniFrac), curvas de rarefacción, PCoA, análisis diferencial (ANCOM-BC2/LEfSe) y biomarcadores microbianos.
3. Análisis funcional: utilizar PICRUSt2 para inferir perfiles KO y rutas MetaCyc, identificando diferencias funcionales entre ambos grupos.
4. Machine learning: desarrollar modelos de clasificación Normal vs Tumor (Random Forest, XGBoost, SVM y LASSO). Aplicar selección de características y reducción de dimensionalidad. Evaluar mediante validación cruzada, curvas ROC/AUC, métricas de clasificación y matrices de confusión. Utilizar SHAP para identificar los principales microorganismos y funciones predictivas.
5. Integración biológica: identificar firmas microbianas y funcionales asociadas con tejido tumoral, integrando los resultados estadísticos y predictivos.
6. Entregable: generar un documento técnico con metodología, resultados, gráficos, tablas, flujo bioinformático, código reproducible, comparación y justificación de los modelos, conclusiones y limitaciones. Incorporar un código QR que enlace al documento publicado.
Prioridades: rigor estadístico, corrección FDR, prevención de data leakage, validación de modelos y reproducibilidad. Utiliza únicamente los datos disponibles, sin inventar resultados.

########################################################################
############################### RNA-seq ################################

i) Prompt para descarga 

Accede al proyecto NCBI SRA SRP326567 y descarga exclusivamente los experimentos RNA-seq.

Descarga las lecturas crudas en formato FASTQ (.fastq.gz) y la metadata correspondiente a cada muestra en formato TSV.

Organiza los archivos en dos carpetas de RNA-seq: metadata y fastq

Verifica que las descargas estén completas y que los identificadores de las muestras coincidan entre FASTQ y metadata. Excluye cualquier experimento que no corresponda a RNA-seq.

Al final dame un reporte en PDF de la descarga

ii) Prompt para el análisis 

Desarrolla un pipeline bioinformático integral, reproducible y estadísticamente riguroso para comparar muestras de tejido tumoral (Tumor) vs tejido normal (Normal), utilizando exclusivamente los archivos de secuenciación y la metadata descargada para RNA-seq, crea una nueva carpeta que se llama RNAseq_analysis para guardar los resultados

El análisis debe incluir:

1. Control de calidad y procesamiento: FastQC, MultiQC, fastp, alineamiento con STAR/HISAT2, cuantificación con featureCounts/Salmon, filtrado y normalización, según el formato de los datos.

2. Análisis exploratorio: distribución de expresión, PCA, UMAP, clustering jerárquico, correlación entre muestras, detección de outliers y evaluación de efectos de lote.

3. Expresión diferencial: DESeq2, edgeR y limma-voom; identificación de genes upregulated/downregulated; log2FC, p-value y FDR; volcano plots, MA plots y heatmaps de los genes diferencialmente expresados.

4. Análisis funcional: GO, KEGG, Reactome, WikiPathways, Hallmark, GSEA, ORA, GSVA y ssGSEA. Identificar procesos oncogénicos, proliferación, apoptosis, ciclo celular, EMT, angiogénesis, metabolismo, inflamación y respuesta inmune.

5. Biología de sistemas: WGCNA, redes PPI mediante STRING, identificación de genes hub, módulos de coexpresión y factores de transcripción relevantes.

6. Microambiente tumoral: estimación de infiltración inmunológica y composición celular mediante CIBERSORTx, xCell, MCP-counter y ESTIMATE, cuando los datos lo permitan.

7. Machine learning: desarrollar modelos Random Forest, XGBoost, SVM, LASSO y Elastic Net para clasificación Tumor vs Normal. Aplicar selección de características, validación cruzada, optimización de hiperparámetros, ROC-AUC, PR-AUC, F1-score, sensibilidad, especificidad, matrices de confusión y SHAP.

8. Deep learning: evaluar MLP, autoencoders y VAE para clasificación y reducción de dimensionalidad. Ajustar arquitecturas y regularización según el tamaño de la cohorte, evitando sobreajuste.

9. Biomarcadores: identificar y priorizar firmas transcriptómicas y genes candidatos mediante integración de expresión diferencial, enriquecimiento funcional, redes moleculares y modelos predictivos. Evaluar su capacidad discriminativa y reproducibilidad.

10. Visualizaciones científicas: generar PCA, UMAP, volcano plots, heatmaps, dendrogramas, dotplots, GSEA plots, redes PPI, gráficos de expresión, curvas ROC, matrices de confusión, SHAP plots y comparaciones de modelos.

11. Integración biológica: identificar genes, firmas moleculares, rutas y mecanismos asociados con el fenotipo tumoral. Contrastar los resultados estadísticos, funcionales y predictivos.

12. **Entregables:** generar un informe científico completo con introducción, metodología, resultados, discusión, conclusiones, limitaciones, tablas, figuras publicables, código documentado, pipeline reproducible, README y entorno computacional.

Prioridades metodológicas: rigor estadístico, corrección FDR (Benjamini-Hochberg), control de factores de confusión, prevención de data leakage, validación cruzada anidada cuando sea viable, control del sobreajuste, reproducibilidad y justificación de cada método.

Antes de comenzar, inspecciona los archivos, identifica el tipo de RNA-seq, el número de muestras y el diseño experimental (pareado/no pareado). Adapta el análisis a los datos disponibles. No fuerces métodos incompatibles con el tamaño muestral ni inventes resultados, genes, estadísticas o conclusiones. Diferencia claramente resultados observados, inferencias computacionales e hipótesis biológicas.


Dame un reporte final en  PDF
