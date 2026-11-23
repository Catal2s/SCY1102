# SCY1102 · Entrega de Unidad 3

Prototipo académico para estimar cargos médicos por segmento y explorar su uso en la planificación presupuestaria de una aseguradora. La entrega da continuidad a la Alternativa B de Evaluación 2.

## Qué abrir para la defensa

| Archivo | Uso |
|---|---|
| [Presentación](Presentacion_Final_Unidad3_Gestion_Documental.pptx) | Defensa ejecutiva de siete diapositivas. |
| [Guion](Guion_Presentacion_Unidad3_Gestion_Documental.md) | Exposición de 10:00, reparto provisional, evidencia y preguntas. |
| [Notebook](Modelo_predictivo_Unidad3.ipynb) | Implementación ejecutada, con índice INPUT, PREPARACIÓN, MODELO, EVALUACIÓN, OUTPUT y auditoría. |
| [Bitácora](Bitacora_Gestion_Unidad3.md) | Reconstrucción documental del plan, ejecución, desviaciones, acciones y pendientes. |
| [Informe de continuidad](Informe_y_guion_Unidad3.md) | Trazabilidad de H1–H4, R1–R6, E1–E5 y resultados técnicos. Para exponer, usar el guion de gestión documental. |
| [Métricas](metricas_prueba.csv) y [validación cruzada](validacion_cruzada.csv) | Evaluación de los tres modelos y selección por MAE de validación en entrenamiento. |
| [Predicciones](predicciones_prueba.csv) y [diagnóstico](diagnostico_residuos.png) | Valores observados y predichos por fila de prueba y gráficos de diagnóstico. |
| [Segmentos](segmentos_prueba.csv) y [auditoría](auditoria_subgrupos.csv) | Medias en prueba por tabaquismo y errores exploratorios por subgrupo. |
| [Pauta](referencias/SCY1102_Pauta_Estudiante_Presentacion_Unidad3.pdf), [plan de Evaluación 2](referencias/Plan%20de%20Proyecto%20Aseguradora%20-%20SCY1102%20%281%29.pptx) y [evidencia de Semana 13](referencias/semana13/) | Fuentes de la defensa y del corte técnico. |

Para ubicar las evidencias, consulta las láminas 1–2 y el plan, las láminas 3–5 y las secciones del notebook, y la lámina 6 y la bitácora. El guion indica los respaldos de cada lámina y el cierre ejecutivo reúne el logro, los límites y la recomendación.

## Reproducir en Google Colab

1. Descarga el [insurance.csv original de la raíz](../../insurance.csv) y el [notebook](Modelo_predictivo_Unidad3.ipynb). Si usas GitHub, descarga el CSV desde su vista **Raw**. Se conserva una sola copia del dataset en el repositorio.
2. Abre [Google Colab](https://colab.research.google.com/) y usa **Archivo → Subir notebook**. Selecciona Python, CPU y un entorno con **Python 3.12**, según la comprobación de versiones del notebook.
3. Conecta la sesión y sube el CSV al directorio inicial desde el panel **Archivos**. El nombre debe ser exactamente insurance.csv. El notebook comprueba el SHA-256 del original y lee el archivo desde el directorio de ejecución.
4. Elige **Entorno de ejecución → Ejecutar todas**. Si la celda de preparación instala dependencias y pide reiniciar, reinicia la sesión sin borrarla, comprueba que el CSV siga visible y vuelve a ejecutar todo.
5. Comprueba que la última celda muestre «Validaciones completas». Las exportaciones se generan en defensa_unidad3_resultados/. En la prueba reservada de 268 filas, Random Forest obtuvo **MAE USD 2.568,35**, **RMSE USD 4.484,84** y **R² 0,8479**.

Para ejecutar en Jupyter local, utiliza Python 3.12 y las versiones comprobadas por la primera celda. Ejecuta desde la raíz del repositorio, donde está insurance.csv, o en un directorio de trabajo con una copia intacta del CSV. Las salidas se exportan a ese directorio de trabajo. El equipo reportó una ejecución satisfactoria en Colab. La verificación de empaquetado se realizó localmente con el notebook copiado y el CSV original en un directorio limpio. Los cinco CSV se reprodujeron exactamente. El PNG incluido es el original de la defensa. Al regenerarlo pueden variar detalles del renderizado.

## Indicadores en el notebook

En **Indicadores de desempeño y gestión del proyecto** puedes consultar las métricas de Random Forest calculadas al ejecutar la prueba reservada y los KPIs de las cuatro tareas técnicas de Semana 13. El único archivo obligatorio para ejecutar el notebook sigue siendo insurance.csv. Para recalcular el seguimiento en Colab, sube también [monitor_tareas.csv](referencias/semana13/monitor_tareas.csv) e [indicadores_proyecto.csv](referencias/semana13/indicadores_proyecto.csv) al directorio inicial. Si falta alguno y no hay una pareja completa en las rutas de la entrega, se muestra un resumen documental identificado.

**Referencia del MAE de validación cruzada.** Los cinco pliegues de [validacion_cruzada.csv](validacion_cruzada.csv) dan un promedio de **USD 2.560,10**, reproducido localmente. El equipo reportó **USD 2.540,98** en Colab. El notebook calcula el MAE con los pliegues de cada sesión. El orden de los grupos de igual tamaño en GroupKFold puede cambiar entre entornos; una prueba diagnóstica local confirmó que cambia la asignación de los pliegues y el MAE sin cambiar la prueba reservada. Para atribuir el valor exacto de Colab, falta comparar su CSV de validación y, si difiere, la composición de los pliegues. Las métricas de prueba verificadas se mantienen. [GroupKFold en scikit-learn 1.5.2](https://github.com/scikit-learn/scikit-learn/blob/1.5.2/sklearn/model_selection/_split.py) · [Estabilidad de argsort en NumPy](https://numpy.org/doc/2.1/reference/generated/numpy.argsort.html)

## Límites y pendientes

- La prueba reservada procede del mismo CSV. Falta validación en otra población y periodo. Los volúmenes reales por segmento y el dashboard de planificación siguen pendientes para un uso presupuestario.
- Sexo y región quedan fuera de los predictores. La auditoría de errores es exploratoria y la aprobación de equidad (H3) sigue pendiente.
- El 75 % corresponde a tres de cuatro tareas del monitoreo técnico de Semana 13. El avance global sigue **no determinado**. Las horas trabajadas figuran como **No registradas** y faltan responsables y fechas respaldados. El seguimiento se reconstruye con documentos y resultados.
- T4 requiere decidir el tratamiento de la fila repetida y documentarlo en la bitácora. Quedan pendientes los respaldos de H1, el dashboard de H2, la aprobación de H3 y la operación supervisada de H4.
- El prototipo permite comparar modelos y estimar medias de la muestra. Los datos disponibles no acreditan ahorro, despliegue ni impacto presupuestario real.
