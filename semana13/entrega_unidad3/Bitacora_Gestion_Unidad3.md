# Bitácora de gestión · SCY1102 Unidad 3

## Alcance documental

El equipo confirma que trabajó con documentos, notebooks y archivos de análisis, sin Jira, Trello ni otra herramienta formal. Esta bitácora se elaboró para la defensa y reconstruye el estado a partir del plan, el Word y los CSV de Semana 13 y las salidas de Unidad 3. Las referencias anteriores a un tablero correspondían a una propuesta de seguimiento. Los plazos de H1–H4 son relativos al plan. Las fechas efectivas están **pendientes de confirmar** y las marcas de modificación de archivos no se usan como fechas de ejecución. [Evaluación 2, láminas 5–9](referencias/Plan%20de%20Proyecto%20Aseguradora%20-%20SCY1102%20%281%29.pptx) · [Pauta de Unidad 3](referencias/SCY1102_Pauta_Estudiante_Presentacion_Unidad3.pdf)

## Plan frente a ejecución

| Hito original | Condición y plazo de Evaluación 2 | Ejecución demostrada | Estado |
|---|---|---|---|
| H1 | Fin del mes 2. Datos anonimizados y consentimientos verificados. | Perfilado de filas, columnas y nulos; detección de una ocurrencia duplicada y preparación de un candidato. [Calidad](referencias/semana13/evidencia_calidad.csv) · [Notebook, INPUT](Modelo_predictivo_Unidad3.ipynb) | Pendiente. Falta acreditar procedencia, consentimiento y anonimización para E1. |
| H2 | Fin del mes 4. Modelo y dashboard listos para validar. | Prototipo E2 documentado y evaluado; medias estimadas por segmento. [Notebook, MODELO, EVALUACIÓN y OUTPUT](Modelo_predictivo_Unidad3.ipynb) · [Métricas](metricas_prueba.csv) · [Segmentos](segmentos_prueba.csv) | Parcial. Falta E4, el dashboard de planificación; los gráficos de avance de Semana 13 son de monitoreo técnico. |
| H3 | Mitad del mes 5. Informe de equidad aprobado como puerta de control. | Auditoría exploratoria E3. Sexo y región se excluyeron como predictores y se conservaron para revisar errores. [Notebook, auditoría](Modelo_predictivo_Unidad3.ipynb) · [Subgrupos](auditoria_subgrupos.csv) | Parcial. Quedan pendientes los criterios, la validación y la aprobación. |
| H4 | Fin del mes 6. Despliegue con revisión humana operando. | Predicciones y gráfico de residuos disponibles como insumos técnicos. [Predicciones](predicciones_prueba.csv) · [Residuos](diagnostico_residuos.png) | Planificado. E5 sigue pendiente, incluidos piloto, revisión humana operativa y monitoreo. |

La Alternativa B mantiene su horizonte planificado de seis meses y presupuesto estimado de CLP $11,4 millones. **Avance global: no determinado.** El cierre se evalúa contra las condiciones de cada hito. [Informe de continuidad](Informe_y_guion_Unidad3.md)

## Actividades y evidencias

| Actividad | Resultado | Evidencia |
|---|---|---|
| Semana 13 · T1 | Perfilado del original: 1.338 filas, 7 columnas, cero nulos. | [Word, apartados 1–4](referencias/semana13/Microactividad_Insurance_Completada.docx) · [Calidad](referencias/semana13/evidencia_calidad.csv) · Notebook, INPUT. |
| Semana 13 · T2 | Detección de una ocurrencia duplicada exacta. | [Monitor](referencias/semana13/monitor_tareas.csv) · Notebook, INPUT. |
| Semana 13 · T3 | Candidato de 1.337 filas y definición de X/y para ese corte. En Unidad 3 se usó el original, con coincidencias agrupadas y cuatro predictores. | [Registro del candidato](referencias/semana13/evidencia_calidad.csv) · [Monitor](referencias/semana13/monitor_tareas.csv) · Notebook, PREPARACIÓN. |
| Semana 13 · T4 | Tratamiento de la fila repetida y aprobación pendientes. | [Indicadores](referencias/semana13/indicadores_proyecto.csv) · Word, apartados 4–7. |
| Unidad 3 · Modelo y prueba | Tres modelos, cinco pliegues sobre entrenamiento y 268 filas reservadas. El bosque se seleccionó por MAE de validación. En prueba: MAE USD 2.568,35, RMSE USD 4.484,84 y R² 0,8479. El equipo reportó que completó la ejecución en Colab. | [Notebook ejecutado](Modelo_predictivo_Unidad3.ipynb), MODELO y EVALUACIÓN · [Validación cruzada](validacion_cruzada.csv) · [Métricas](metricas_prueba.csv). |
| Unidad 3 · Salida y auditoría | Medias estimadas por tabaquismo en prueba y evaluación exploratoria del error en subgrupos. | Notebook, OUTPUT y auditoría · [Segmentos](segmentos_prueba.csv) · [Subgrupos](auditoria_subgrupos.csv). |

El **75 %** es el promedio del monitoreo técnico de cuatro tareas de Semana 13 (100, 100, 100 y 0). T4 sigue pendiente. El monitor usa “H1” para ese control técnico; aquí H1 conserva el sentido de Evaluación 2. El [40 % de la versión anterior](../README.md) corresponde a otra lista de tareas.

## Desviaciones y acciones propuestas

| Desviación o brecha | Causa | Impacto verificable | Acción propuesta |
|---|---|---|---|
| Una ocurrencia duplicada exacta frente al criterio provisional de cero duplicados. | Sin confirmar. El archivo carece de ID para determinar el origen de la coincidencia. | El CSV de 1.337 filas sigue como candidato y T4 está abierto. Para la prueba del modelo se conservaron y agruparon las coincidencias. | Conservar el original, acordar la regla y documentar la decisión y su evidencia en esta bitácora cuando existan. |
| Brecha entre el plan y los respaldos de cierre de H1–H4. | Las causas de calendario o esfuerzo no están documentadas. | Hay resultados técnicos y entregables pendientes. El avance global sigue sin determinar. | Revisar cada condición del plan y anexar respaldo antes de declarar el cierre. |
| Comparación real de esfuerzo y calendario incompleta. | **Horas trabajadas: No registradas.** Las horas planificadas de la revisión son didácticas. Las fechas efectivas no están confirmadas. | No se puede calcular la desviación real del esfuerzo ni sustentar una desviación de calendario. | Incorporar solo datos respaldados. Identificar como prospectivo cualquier registro que se inicie a partir de ahora. |

## Información pendiente del equipo

- Confirmar responsables y fechas efectivas cuando exista respaldo. Informar si se pueden acreditar horas trabajadas y una línea base comparable.
- Acordar el tratamiento de la coincidencia de T4, quién valida y qué documento respalda la decisión.
- Reunir los respaldos de H1; definir dashboard, población, periodo y volúmenes para H2; acordar criterios y acreditar la aprobación de H3; documentar el piloto y monitoreo de H4.
