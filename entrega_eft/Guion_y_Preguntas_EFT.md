# EFT SCY1102 · Guion y banco de preguntas cruzadas

Presentación: `EFT_Informe_Ejecutivo_Aseguradora.pptx` (11 láminas, 10 minutos). Cada lámina trae notas del orador con lo que hay que decir.

## Tiempos y reparto sugerido

La nota es individual y las preguntas son cruzadas. Cada integrante expone una parte, pero **todos deben dominar todas las láminas**.

| Lámina | Tema | Criterio de la pauta | Tiempo | Expone |
|---|---|---|---|---|
| 1 | Resumen: contexto, problema, objetivo | Introducción | 0:50 | Integrante 1 |
| 2 | Requerimientos con criterio de aceptación y estado | 4 · Requerimientos (15%) | 1:00 | Integrante 1 |
| 3 | Alcance, CRISP-DM y ajuste de alcance | 5 · Alcance y metodología (15%) | 1:00 | Integrante 1 |
| 4 | Factibilidad técnica y legal | Factibilidad | 0:50 | Integrante 2 |
| 5 | Evaluación financiera A/B/C y punto de equilibrio | 2 · Financiera (10%) | 1:00 | Integrante 2 |
| 6 | Matriz de riesgos | 3 · Riesgos (10%) | 1:00 | Integrante 2 |
| 7 | Sesgos e impactos éticos | 1 · Sesgos (10%) | 1:00 | Integrante 3 |
| 8 | Ejecución y control: plan frente a lo real | 7 · Evidencia del plan (20%) | 1:00 | Integrante 3 |
| 9 | Resultados y decisiones técnicas | 6 · Defensa técnica (20%) | 1:10 | Integrante 3 |
| 10 | Ajustes, dificultades y propuestas | 7 · Mejoras | 0:50 | Integrante 1 |
| 11 | Cierre ejecutivo | Conclusión | 0:20 | Integrante 1 |
| | **Total** | | **10:00** | |

## Antes de presentar (decisiones cerradas)

1. **T4 (decidido).** Conservar las 1.338 filas y mantener el duplicado agrupado, como ya hace la partición. La lámina 8 no se cambia; queda pendiente el registro formal en la bitácora.
2. **Ley aplicable (decidido).** Hoy rige la Ley 19.628. La Ley 21.719 la reforma y rige desde el **15-10-2027** por la postergación de la Ley 21.855 (23-11-2026). Citar ambas con fecha; no decir que la 21.719 ya rige.
3. **Supuestos financieros.** La cartera de 5.000 afiliados y el tipo de cambio de CLP 950 por USD son supuestos del equipo. Decirlo así si preguntan.
4. **Retroalimentación.** No tenemos comentarios escritos del docente a mano; la lámina 10 ya resume los ajustes. Si preguntan, responder con esa lista.

## Cifras que hay que saber de memoria

- Dataset: 1.338 filas, 7 variables, 0 nulos, 1 duplicado exacto. División: 1.070 filas de entrenamiento y 268 de prueba, con semilla 42.
- Random Forest en prueba: **MAE USD 2.568**, RMSE USD 4.485, **R² 0,85**. En validación cruzada de 5 pliegues: MAE USD 2.560.
- Modelo base (promedio): MAE USD 8.579. Regresión lineal: MAE USD 4.083, R² 0,74. Random Forest reduce el error un **70%** frente al promedio.
- Fumador frente a no fumador: USD 32.050 frente a 8.434 (**3,8 veces**). IMC > 30 frente a IMC ≤ 30: +45%. Fumador con IMC > 30: **USD 41.693** (5,2 veces el no fumador con IMC ≤ 30).
- Costos estimados: A $2,4 MM · **B $11,4 MM** · C $40,85 MM. RR.HH. es el 58% del costo de B.
- Al agregar sexo y región, el MAE baja solo USD 9 (0,4%) y la brecha de las mujeres se mantiene (USD 2.854).
- Auditoría por subgrupo: mujeres USD 2.817 frente a hombres USD 2.337. Southeast USD 3.124 frente a northwest USD 1.823. Tramo 18–19 años: USD 3.637, con costos subestimados en USD 1.887 en promedio.
- Avance: 3 de 4 tareas técnicas (75%) y 1,5 de 5 entregables (30%). Semáforo amarillo.

## Banco de preguntas cruzadas

### Requerimientos y alcance
- **¿Cómo priorizaron los requerimientos?** Por su efecto en el objetivo y en la ley. R1 a R4 tienen prioridad alta: sin ellos el proyecto no cumple la ley o no responde la pregunta del negocio. R5 y R6 tienen prioridad media: agregan valor operativo.
- **¿Cómo se validan con el cliente?** Cada requerimiento tiene un criterio de aceptación medible. Se revisa con la aseguradora en las puertas H1 y H3 y queda registrado en un acta.
- **¿Por qué el alcance terminó en un prototipo?** El dataset es público y no permite acreditar consentimiento. Sin H1 no se despliega, por eso el despliegue (F4) quedó condicionado.
- **¿Qué queda fuera del alcance y por qué?** Aceptar o rechazar afiliados, cotizar sin revisión humana y usar sexo o región. Son decisiones con alto riesgo ético y legal.

### Legal y datos
- **¿Qué ley aplica hoy?** La Ley 19.628. La 21.719 aún no rige: se postergó al 15-10-2027 por la Ley 21.855.
- **¿La 21.719 es una ley nueva?** No: modifica íntegramente la 19.628, que pasa a llamarse "Ley sobre protección de los datos personales". Crea la Agencia de Protección de Datos y sube las sanciones.
- **¿Por qué la citan si no rige?** Porque el piloto y la operación caen después de esa fecha; diseñamos con el estándar más exigente.
- **¿El modelo decide solo?** No. Estima costos; cualquier uso que afecte a un afiliado pasa por revisión humana (R6).

### Metodología
- **¿Por qué CRISP-DM y no Scrum puro?** El proyecto sigue un ciclo de datos con fases claras. Agregamos ciclos ágiles de 2 semanas porque el resultado del modelo es incierto, y puertas de control porque los datos son sensibles.
- **¿Qué es una puerta de control?** Es un punto donde no se avanza sin aprobación. H1 exige consentimiento acreditado y H3 exige aprobar la equidad.

### Factibilidad y financiera
- **¿Por qué la alternativa B y no la A o la C?** A no estima costos por segmento, así que no cumple R4. C cuesta 3,6 veces más que B. B cumple R3, R4 y R6 y se puede escalar a C después.
- **¿Cómo calcularon el beneficio?** Con un punto de equilibrio. Se supone una cartera de 5.000 afiliados con un gasto medio de USD 13.270 cada uno, lo que da cerca de CLP 63.000 MM al año. Basta mejorar la precisión del presupuesto en 0,02% para recuperar los $11,4 MM.
- **¿El 70% de reducción del error equivale a ahorro?** No directamente. Es el error por afiliado. El ahorro depende de cómo use el modelo el área de planificación, y por eso existe el riesgo F2.
- **¿Qué incluye RR.HH.?** El equipo de datos durante 6 meses. Es el 58% del costo de B y por eso se controla con horas por hito (riesgo F1).

### Riesgos
- **¿Cómo clasificaron los riesgos?** Por categoría (legal, ético, datos, técnico, financiero y proyecto) y en una matriz de probabilidad por impacto. Cada riesgo tiene una mitigación y un estado.
- **¿Cuáles ocurrieron?** Tres. L1: no hay consentimiento acreditable. D1: la muestra no es representativa. P1: no se registraron las horas.
- **¿Qué es data drift?** Es cuando la población o los costos cambian con el tiempo y el modelo se degrada. Se mitiga monitoreando el MAE cada mes y reentrenando el modelo.

### Sesgos y ética
- **¿Qué sesgos tienen los datos?** La muestra es de EE.UU. y no de Chile, hay exceso de personas de 18–19 años, y el efecto del sexo se invierte según el tabaquismo.
- **¿Qué sesgos tiene el modelo?** Tiene más error en mujeres (+20%), en la región southeast y en el tramo de 18–19 años, donde además subestima los costos.
- **¿Excluir sexo y región elimina el sesgo?** No del todo. El IMC y la edad pueden actuar como proxies. Por eso se audita por subgrupo y falta la aprobación de H3.
- **¿Cuánta precisión se perdió al excluirlos?** Casi nada. Al incluirlos, el MAE baja USD 9 (0,4%) y la brecha de las mujeres no se cierra.
- **¿Es ético usar el tabaquismo?** Sí, para dirigir programas preventivos. No para rechazar ni encarecer a un afiliado, y eso quedó fuera del alcance.
- **¿Por qué hace falta revisión humana?** Un error en un costo alto pesa más y afecta a una persona concreta (R6).

### Técnica
- **¿Por qué Random Forest?** Capta interacciones no lineales. El costo de un fumador se duplica cuando su IMC supera 30, y eso una regresión lineal no lo representa bien.
- **¿Por qué el MAE?** Se lee en dólares por afiliado, es fácil de interpretar para presupuestar y es menos sensible a los valores extremos que el RMSE.
- **¿Cómo evitaron la fuga de información?** El conjunto de prueba se reservó desde el inicio. GroupShuffleSplit y GroupKFold mantienen juntas las filas idénticas, y la codificación se ajusta dentro del pipeline de cada pliegue.
- **¿Hay sobreajuste?** No. El MAE de validación (2.560) es casi igual al de prueba (2.568).
- **¿Por qué R² 0,85 no basta para usar el modelo?** Porque la muestra, el periodo y la población no están validados para la cartera real.

### Gestión y ejecución
- **¿Cómo controlaron el avance?** Con GitHub (una rama por integrante), un monitor de tareas con semáforo y una bitácora de desviaciones.
- **¿Cuál es el avance real?** 75% de las tareas técnicas de la Semana 13 y 30% de los entregables E1–E5 (E2 completo y E3 a la mitad).
- **¿Qué harían distinto?** Registrar las horas cada semana con un responsable por tarea, y pedir datos con consentimiento desde la semana 1.
- **¿Qué cambiaron a partir de la retroalimentación?** La lámina 10 resume los ajustes: matriz de riesgos con probabilidad e impacto, costo-beneficio con punto de equilibrio, auditoría por subgrupos, criterios de aceptación y estado, y segmentos tabaquismo × IMC. No tenemos comentarios escritos adicionales.
