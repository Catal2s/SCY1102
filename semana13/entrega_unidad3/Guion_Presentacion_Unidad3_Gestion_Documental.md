# Guion de defensa · SCY1102 Unidad 3

**Duración total:** 10:00. **Distribución provisional:** Benjamín Martínez, láminas 1–2 y 7 (3:25); Cristóbal González, láminas 3–4 (3:10); Javier Cataldo, láminas 5–6 (3:25). Confirmar el reparto en el ensayo. Todos deben abrir las cinco secciones del Colab, explicar la decisión presupuestaria y responder sobre gestión, técnica y equidad.

## 1 · Estimar cargos para planificar por segmento · 1:00

**Explicación oral.** La aseguradora enfrenta cargos anuales que varían entre afiliados. En Evaluación 2 elegimos estimar los cargos y obtener promedios por segmento para apoyar la planificación. La Alternativa B tenía un horizonte de seis meses y un presupuesto estimado de CLP $11,4 millones. Presentamos el resultado técnico disponible y el paso que falta para usarlo en presupuesto.

**Evidencia.** Evaluación 2, láminas 1–2 y 4–5; [Colab, OUTPUT](Modelo_predictivo_Unidad3.ipynb) y [tabla de segmentos](segmentos_prueba.csv).

## 2 · Del dataset a la predicción · 1:10

**Explicación oral.** El CSV pasa por controles de calidad y una división agrupada. Entrenamos tres pipelines, evaluamos en prueba y resumimos predicciones por segmento. CRISP-DM orienta la comprensión, preparación, modelado y evaluación. El plan complementa el método con ciclos de dos semanas y puertas H1 y H3. El despliegue supervisado de H4 sigue planificado.

**Evidencia.** Evaluación 2, láminas 6–9; índice del Colab con INPUT, PREPARACIÓN, MODELO, EVALUACIÓN y OUTPUT.

## 3 · Cómo reservamos el conjunto de prueba · 1:20

**Explicación oral.** Usamos las 1.338 filas originales: 1.070 para entrenar y 268 para probar. El modelo usa edad, IMC, hijos y tabaquismo para predecir cargos. Sexo y región se conservan para el análisis por subgrupos. La semilla es 42. Las filas idénticas permanecen juntas tanto al separar la prueba como en cada uno de los cinco pliegues. La codificación de tabaquismo se ajusta dentro del pipeline de cada pliegue. Podemos abrir la sección MODELO para mostrar esa verificación.

**Evidencia.** Colab, INPUT (hash y calidad), PREPARACIÓN (filas y grupos) y MODELO (pipeline, cinco pliegues y aseveraciones).

## 4 · Random Forest obtuvo el menor error · 1:50

**Explicación oral.** Primero elegimos el modelo; después medimos su rendimiento final. Dividimos el entrenamiento en cinco pliegues y fuimos alternando el bloque que se dejaba para validar. DummyRegressor es nuestra referencia. Entre la regresión lineal y Random Forest, el bosque tuvo el menor MAE medio de validación: USD 2.560,10. La prueba de 268 filas quedó reservada para el final.

En esa prueba, el MAE de USD 2.568,35 significa que la predicción se apartó de lo observado unos USD 2.568 en promedio, contando cualquier dirección. El RMSE de USD 4.484,84 penaliza más los errores grandes. El R² de 0,8479 compara el error cuadrático con el de predecir la media de la propia prueba; no es un porcentaje de aciertos.

En el gráfico, ambos ejes están en miles de USD. La diagonal marca una predicción perfecta. Debajo de la línea, el modelo se queda corto. Por ejemplo, el mayor cargo de la prueba fue de unos USD 58.571 y el bosque predijo cerca de USD 42.194. Ese caso muestra por qué el promedio esconde errores importantes. Es una muestra del curso y aún falta validarla en otro periodo o población.

**Evidencia.** Colab, MODELO y EVALUACIÓN; [validación cruzada](validacion_cruzada.csv), [métricas de prueba](metricas_prueba.csv), [predicciones](predicciones_prueba.csv) y [diagnóstico completo](diagnostico_residuos.png). El gráfico de la lámina se redibujó con las 268 filas de predicciones exportadas, con ejes en miles de USD.

## 5 · De la predicción al presupuesto · 1:25

**Explicación oral.** El resultado de hoy son las medias predichas en la prueba: USD 8.868,48 para los 223 no fumadores y USD 32.989,91 para los 45 fumadores. Compárenlas con las barras observadas de esas mismas filas.

¿Qué interpretamos? En esta muestra, el segmento fumador tiene cargos medios mayores. Eso describe una diferencia entre grupos, sin estimar qué cambiaría si alguien dejara de fumar.

¿Para qué sirve? Si validamos esas medias en la población y el periodo objetivo y conseguimos los volúmenes reales de afiliados, podemos combinarlos para construir escenarios de presupuesto. Por ahora tenemos un resultado técnico por segmento. El presupuesto operativo queda pendiente.

**Evidencia.** Colab, OUTPUT y [segmentos_prueba.csv](segmentos_prueba.csv).

## 6 · Estado del plan y decisiones pendientes · 2:00

**Explicación oral.** El seguimiento se apoyó en documentos, notebooks y archivos de análisis. Para esta defensa cruzamos el plan de Evaluación 2 con el Word y los CSV de Semana 13 y con las salidas del modelo. La bitácora reúne hoy esas evidencias y las decisiones que siguen abiertas.

En H1 demostramos el perfilado y falta acreditar los datos y consentimientos. En H2 tenemos el prototipo evaluado y falta el dashboard. En H3 hay una auditoría exploratoria y falta su aprobación. El piloto y monitoreo de H4 siguen planificados.

El 75 % corresponde a tres de cuatro tareas técnicas de Semana 13. T4 sigue pendiente y el avance global no está determinado. Detectamos una ocurrencia duplicada exacta. Sin identificador, su causa queda abierta y las 1.337 filas siguen como versión candidata. Proponemos conservar el CSV original, acordar la regla y anotarla en la bitácora cuando se decida. Las horas trabajadas no se registraron, así que la desviación real del esfuerzo no se puede calcular. Los responsables y las fechas efectivas quedan pendientes de confirmar.

**Evidencia.** [Bitácora documental](Bitacora_Gestion_Unidad3.md), Evaluación 2, láminas 5–9, [Word de revisión](referencias/semana13/Microactividad_Insurance_Completada.docx), [monitor](referencias/semana13/monitor_tareas.csv), [indicadores](referencias/semana13/indicadores_proyecto.csv) y notebook, INPUT, PREPARACIÓN, EVALUACIÓN y auditoría.

## 7 · Validar antes de usar en presupuesto · 1:15

**Explicación oral.** Tenemos un prototipo reproducible que supera la referencia y entrega estimaciones por segmento. La limitación principal es que la muestra y su periodo no se han validado para la población objetivo. Recomendamos usar el resultado para explorar escenarios. El siguiente paso es acreditar la procedencia y permisos, acordar población y periodo, y fijar criterios de evaluación global y por subgrupos antes de considerar un piloto.

**Evidencia.** Colab, EVALUACIÓN, OUTPUT y auditoría; [informe de continuidad](Informe_y_guion_Unidad3.md); Evaluación 2, láminas 7–9 y 12.

## Posibles preguntas del profesor

| Pregunta | Respuesta fundamentada |
|---|---|
| ¿Por qué eligieron Random Forest? | Tuvo el menor MAE medio entre los dos modelos candidatos en cinco pliegues sobre entrenamiento. La prueba reservada se usó después para comparar desempeño. Abrir MODELO y EVALUACIÓN. |
| ¿En qué se diferencian MAE, RMSE y R²? | MAE es el error absoluto medio en USD. RMSE también está en USD y da más peso a errores grandes. R² compara el error cuadrático contra la variabilidad respecto de la media de la prueba. Ninguna métrica expresa ahorro. |
| ¿Qué evita la fuga de información? | El pipeline ajusta la codificación en los datos de ajuste de cada pliegue. Los grupos de filas exactas no cruzan particiones ni pliegues. Los datos de prueba se reservan para evaluar. Sin ID o fechas no podemos comprobar independencia por persona ni validación temporal. |
| ¿Por qué no eliminaron la fila repetida? | Una coincidencia exacta no acredita que sea la misma persona. Se conservó el original y se agruparon las coincidencias para la prueba. La regla definitiva queda pendiente del equipo. |
| ¿Excluir sexo y región garantiza equidad? | La exclusión limita su uso directo. El error aún varía por grupo. En la prueba, el bosque subestimó en promedio USD 733,14 en female y sobreestimó USD 1.021,49 en male. El MAE de southeast supera al de northwest. Son comparaciones exploratorias, sin controlar la mezcla ni demostrar causas. Mostrar la [auditoría](auditoria_subgrupos.csv). |
| ¿La diferencia por tabaquismo demuestra causalidad? | Las medias por segmento son observaciones y predicciones de una muestra. Para medir un efecto preventivo se requeriría otro diseño y evidencia. |
| ¿Cómo usarían la estimación para presupuesto? | Validar las medias por segmento en el periodo y población objetivo, combinarlas con volúmenes reales y comparar escenarios. No tenemos evidencia de ahorro ni de impacto presupuestario real. |
| ¿Cómo realizaron el seguimiento del proyecto si no utilizaron Jira o Trello? | Usamos documentos, notebooks y archivos de análisis. Cruzamos el plan de Evaluación 2 con el Word y los CSV de Semana 13 y las salidas del modelo para identificar qué se hizo y qué sigue pendiente. La bitácora es una reconstrucción para la defensa. Permite localizar evidencia técnica, pero no atribuir horas, fechas ni responsables sin respaldo. |
| ¿Qué significa el 75 % y por qué aparece un 40 %? | El 75 % corresponde a tres de cuatro tareas técnicas de la revisión. El 40 % pertenece a otra lista en la versión anterior. H1–H4 se reportan según evidencia específica y no se infiere un avance global. |
| ¿El modelo está listo para producción? | Hay un prototipo probado en Colab según la ejecución reportada por el equipo. Faltan las puertas de datos y equidad, dashboard, validación externa y operación supervisada. |
| ¿Por qué un R² de 0,8479 puede convivir con una subestimación grande? | Es un resumen global del error cuadrático. En la fila de mayor cargo de la prueba, el observado fue aproximadamente USD 58.571 frente a USD 42.194 predichos. Mostrar ese punto en EVALUACIÓN y la fila en el [CSV](predicciones_prueba.csv). Un caso ilustra el riesgo; no estima su frecuencia en producción. |
| Si mostraron los tres modelos en prueba, ¿cómo se sabe que no eligieron al ganador mirando esa prueba? | La variable del modelo seleccionado se asigna en MODELO usando el MAE medio de los cinco pliegues de entrenamiento. EVALUACIÓN se ejecuta después con las 268 filas reservadas. Mostrar ambas celdas en ese orden. |
| ¿Multiplicarían directamente los promedios por el total de afiliados? | Para cada segmento harían falta volúmenes reales del mismo periodo, medias validadas en esa población y grupos que cubran el universo presupuestario. OUTPUT demuestra el cálculo en la muestra; no cuantifica desempeño presupuestario real. |

### Referencias de apertura rápida

- [Pauta oficial de Unidad 3](referencias/SCY1102_Pauta_Estudiante_Presentacion_Unidad3.pdf).
- [Presentación de Evaluación 2](referencias/Plan%20de%20Proyecto%20Aseguradora%20-%20SCY1102%20%281%29.pptx).
- [Notebook definitivo](Modelo_predictivo_Unidad3.ipynb) e [informe de continuidad](Informe_y_guion_Unidad3.md).
