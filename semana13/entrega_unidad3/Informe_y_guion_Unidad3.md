# SCY1102 · Unidad 3 · Continuidad de Evaluación 2

La [presentación original](referencias/Plan%20de%20Proyecto%20Aseguradora%20-%20SCY1102%20%281%29.pptx) compromete la **Alternativa B**, con seis meses y un presupuesto **estimado** de $11,4 millones CLP. El problema es la variabilidad de los cargos anuales. El objetivo es identificar factores asociados y estimar el costo esperado por segmento para informar presupuesto y priorización preventiva. Los resultados de este prototipo se calculan sobre el CSV del curso. Su incorporación a decisiones reales requiere evidencia adicional y las aprobaciones del plan.

## Presentación original y evidencia

| Límina | Compromiso original | Continuidad |
|---|---|---|
| 1 | Proyecto de costos, alternativa B, horizonte e inversión estimada | Se mantiene la referencia de planificación. El costo no es ejecución presupuestaria. |
| 2 | Problema, estimación por segmento, equidad y decisión sobre presupuesto y prevención | El prototipo produce medias predichas de segmentos en prueba. Cumplimiento y uso real requieren validación. |
| 3 | 1.338 filas y comparaciones de tabaquismo, IMC y sexo | `notebook-ev1.ipynb` respalda las comparaciones descriptivas. La asociación no permite atribuir causalidad. |
| 4 | R1–R6 y prioridades | Matriz de seguimiento abajo. |
| 5 | Alcance y exclusiones, E1–E5, supuestos de representatividad y consentimiento | El prototipo conserva esas exclusiones. Los supuestos requieren evidencia. |
| 6 | F1 auditoría, F2 pipeline/modelo/dashboard, F3 equidad, F4 despliegue supervisado | Evidencia de calidad en Semana 13, prototipo de F2 y auditoría exploratoria de F3. |
| 7 | Cronograma y H1–H4 con dependencias | Se mantiene el cronograma como plan y se distinguen las puertas de aprobación de las pruebas académicas. |
| 8 | Riesgos legales, proxies, exceso de 18–19 años, drift y retraso de auditoría | Auditoría por edad y otros grupos. Autorización de datos, gobernanza de proxies, monitoreo y holguras quedan abiertos. |
| 9 | CRISP-DM, iteraciones de dos semanas, puertas H1 y H3 | Se documenta el flujo desde comprensión y preparación hasta modelado y evaluación. El despliegue sigue planificado. |
| 10 | Trazabilidad necesidad → requisito → entregable → tarea → evidencia | Matriz siguiente y archivos verificables del prototipo. |
| 11 | Alternativa B, exclusión de sexo/región y revisión humana | Exclusión implementada. Revisión humana sigue prevista. Los montos comparativos y litigios en la evaluación son estimaciones. |
| 12 | Modelo por segmento auditado, cinco entregables, consentimiento como dependencia crítica | Se puede defender el resultado técnico exploratorio. E1, la aprobación formal de E3 y la operación necesitan evidencia. |

El alcance original incluye auditoría de datos y consentimientos, estimación de costos, evaluación por subgrupos, dashboard y despliegue supervisado. Quedan fuera la cotización individual sin revisión humana, la aceptación o rechazo de afiliados, el uso de sexo o región como entradas predictivas, la recolección de datos nuevos y el diseño de programas preventivos.

## Requisitos y entregables

| Requisito | Entregable y evidencia | Estado |
|---|---|---|
| R1 · Consentimiento y anonimización según el marco indicado en el plan | E1 · evidencia técnica de calidad en Semana 13 | Pendiente acreditar procedencia, autorización, consentimiento y anonimización. Un CSV sin identificador visible no acredita esos requisitos. |
| R2 · Excluir sexo/región y auditar subgrupos | E3 · `auditoria_subgrupos.csv` y análisis en este informe | Exclusión implementada y auditoría exploratoria disponible. Aprobación, controles sobre proxies y criterios de aceptación pendientes. |
| R3 · Identificar factores asociados al costo | E2 · EDA existente y notebook predictivo | Evidencia descriptiva y prototipo documentado. La asociación y la capacidad predictiva admiten interpretaciones distintas de un efecto causal. |
| R4 · Estimar costo esperado por segmento | E2 · notebook, métricas, predicciones y `segmentos_prueba.csv` | Implementado para la prueba del prototipo. La aplicación presupuestaria requiere población y periodos comparables y volúmenes reales. |
| R5 · Dashboard de planificación y prevención | E4 · tabla de segmentos como insumo | Pendiente dashboard para cliente. Los dashboards de Semana 13 muestran tareas y avance. |
| R6 · Revisión humana de casos atípicos | E5 · diagnóstico de errores como insumo | Pendiente flujo operativo con revisión humana, criterios de escalamiento, piloto y monitoreo de drift. |

## Hitos y control

| Hito original | Fecha relativa del plan | Estado respaldado |
|---|---|---|
| H1 · Datos anonimizados y consentimientos verificados | Fin del mes 2 | Pendiente de acreditación. F1 precede al modelado con datos autorizados del cliente. |
| H2 · Modelo y dashboard listos para validar | Fin del mes 4 | Prototipo de modelo evaluado localmente. Falta el dashboard. El equipo reportó una ejecución satisfactoria en Colab. |
| H3 · Informe de equidad aprobado | Mitad del mes 5 | Auditoría exploratoria disponible. La puerta de aprobación sigue pendiente. F3 se solapa con F2 según el plan. |
| H4 · Despliegue con revisión humana operando | Fin del mes 6 | Planificado. F4 depende de la aprobación de H3. |

Para los nuevos materiales, usar **Semana 13 · control técnico del CSV (T1–T4)** para la actividad anteriormente llamada H1. El **H1 de Evaluación 2** queda reservado para datos anonimizados y consentimientos verificados. El 75 % amarillo corresponde al promedio de cuatro tareas de ese corte, con T4 pendiente y esfuerzo real sin registro. El 40 % rojo de la versión anterior corresponde a otra lista que incluía atípicos y codificación. Ninguna cifra es avance global de los hitos H1–H4. Para la exposición, confirmar corte, horas y fecha reales, responsables y respaldo documental. La acción propuesta conserva el original y pide decidir y registrar en la bitácora el criterio para la fila repetida.

## Resultado técnico reproducible

Se conservaron los 1.338 registros originales. Entrenamiento **1070** y prueba reservada **268**. Las coincidencias exactas permanecen en el mismo grupo durante la partición y los cinco pliegues. La selección entre lineal y bosque se hizo por MAE medio de validación en entrenamiento. La evaluación de prueba se calcula sobre las mismas filas para los tres estimadores.

| Modelo | MAE medio CV | MAE prueba | RMSE prueba | R² prueba |
|---|---:|---:|---:|---:|
| DummyRegressor | 9.287,92 | 8.579,22 | 11.518,72 | -0.0033 |
| Regresion_lineal | 4.265,08 | 4.082,83 | 5.898,10 | 0.7369 |
| Random_Forest | 2.560,10 | 2.568,35 | 4.484,84 | 0.8479 |

**Modelo seleccionado: Random_Forest.** Cuantiles 5 %, 50 % y 95 % del residuo observado − predicho: **-4.114,58**, **-1.094,97** y **11.160,64 USD**. Los residuos positivos son subestimaciones. La regresión lineal produjo cuatro predicciones negativas en prueba; se conservaron para evaluar el modelo tal como se ajustó. El bosque no produjo predicciones negativas. El [diagnóstico](diagnostico_residuos.png) permite comparar dispersión y desviaciones de la diagonal. [Predicciones por fila](predicciones_prueba.csv) · [Validación por pliegue](validacion_cruzada.csv).

### Salida para planificación

| Tabaquismo | Filas de prueba | Media observada USD | Media predicha USD | Residuo medio USD |
|---|---:|---:|---:|---:|
| no | 223 | 8.665,80 | 8.868,48 | -202,68 |
| yes | 45 | 32.940,66 | 32.989,91 | -49,25 |

El resultado ilustra cómo estimar el cargo medio de un segmento a partir de predicciones individuales. Una proyección presupuestaria requeriría los volúmenes de afiliados y validar las medias en una población y periodo relevantes. La tabla no mide ahorro, retorno ni impacto de intervenciones preventivas.

### Auditoría exploratoria

| Dimensión | Grupo | Filas CSV | Filas prueba | MAE | Residuo medio |
|---|---|---:|---:|---:|---:|
| sex | female | 662 | 129 | 2.817,34 | 733,14 |
| sex | male | 676 | 139 | 2.337,26 | -1.021,49 |
| region | northeast | 324 | 64 | 2.484,12 | 768,69 |
| region | northwest | 325 | 67 | 1.822,62 | -855,52 |
| region | southeast | 364 | 77 | 3.123,93 | -21,66 |
| region | southwest | 325 | 60 | 2.777,91 | -627,02 |
| tramo_edad | 18–19 | 137 | 22 | 3.636,61 | 1.887,10 |
| tramo_edad | 20–39 | 537 | 107 | 2.475,07 | -397,77 |
| tramo_edad | 40–59 | 550 | 113 | 2.436,18 | -517,37 |
| tramo_edad | 60+ | 114 | 26 | 2.622,73 | 465,16 |
| tramo_imc | <=30 | 633 | 117 | 2.481,22 | 260,76 |
| tramo_imc | >30 | 705 | 151 | 2.635,85 | -516,04 |
| smoker | no | 1064 | 223 | 2.678,79 | -202,68 |
| smoker | yes | 274 | 45 | 2.021,04 | -49,25 |

La tabla de [subgrupos](auditoria_subgrupos.csv) incluye RMSE. Con menos de 20 filas se muestran solo recuentos. La concentración de edades jóvenes, la ausencia de un marco muestral, fechas e identificadores y el tamaño de los grupos limitan la generalización. Las diferencias de error son señales para revisar junto con distribución de cargos y tamaño del grupo. Excluir sexo y región no demuestra ausencia de discriminación. Edad, IMC y tabaquismo siguen siendo relevantes para revisar efectos indirectos. Las intersecciones y estabilidad temporal requieren datos y criterios adicionales.

## Defensa de 10 minutos

El [guion de gestión documental](Guion_Presentacion_Unidad3_Gestion_Documental.md) contiene la versión para exponer.

Usar el notebook como respaldo puntual de las afirmaciones. Todos los integrantes deben conocer la parte técnica, la gestión y la decisión de negocio.

| Sección de la pauta | Tiempo | Evidencia y explicación |
|---|---:|---|
| 1 · Problema, objetivo y decisión | 1:00 | Presentar la variabilidad de cargos y la decisión de presupuestar por segmentos. Mostrar el contexto y la Alternativa B como plan. |
| 2 → Arquitectura y flujo | 1:10 | Diagrama CSV → preparación agrupada → modelos → prueba → promedios por segmento. Ubicar las etapas en el notebook. |
| 3 · Implementación en Colab | 1:20 | Mostrar la lista de predictores, el pipeline y la separación de prueba. Explicar exclusión de sexo/región y agrupamiento de coincidencias. |
| 4 · Resultado técnico | 1:50 | Mostrar MAE, RMSE, R² y gráfico observado frente a predicho. Explicar selección por CV y una limitación de la prueba. |
| 5 · Resultado, insight y valor | 1:25 | Mostrar medias predichas y observadas por tabaquismo. Explicar cómo los volúmenes reales convertirían esa información en insumo presupuestario. |
| 6 · Gestión | 2:00 | Mostrar H1–H4 y el corte técnico confirmado, el pendiente de deduplicación, su impacto, la acción y las puertas de aprobación. |
| 7 · Cierre ejecutivo | 1:15 | Resumir el prototipo, la limitación de representatividad y el próximo paso: acreditar datos y acordar criterios de validación con el cliente. |
| **Total** | **10:00** | |

## Antes de preparar la presentación final

1. Conservar el respaldo de la ejecución satisfactoria en Colab reportada por el equipo.
2. Confirmar fuentes y permisos de uso, evidencia de consentimiento y anonimización, población/periodo objetivo y criterios de aprobación de equidad. Solicitar al equipo la evidencia real en lugar de inferirla del CSV.
3. Confirmar alcance y fecha del corte de gestión, horas planificadas y ejecutadas disponibles, responsables, decisión sobre la coincidencia exacta y respaldo documental en la bitácora.
4. Acordar qué segmentos y volúmenes utiliza la aseguradora, el alcance de E4 y la revisión humana de E5. Preparar las siete líminas, ensayar y validar que todos puedan localizar evidencia.

**Verificación local:** ejecución secuencial con Python, salidas almacenadas en el notebook, comprobación de esquema y hash, separación de filas y grupos, métricas recalculadas a partir de las predicciones exportadas, control de grupos pequeños y validez del formato notebook. El equipo reportó una ejecución satisfactoria en Google Colab.
