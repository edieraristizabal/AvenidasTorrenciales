<p style="font-size:11px;"><em><strong>Créditos</strong>: El contenido de este capítulo ha sido tomado de varias fuentes, pero especialmente de Kaitna et al. {cite}`kaitna_causes_2024`* Causes and triggers y Kang et al. {cite}`kang_sediment_2024` Sediment entrainment and deposition. y Ballesteros et al. {cite}`unknown_2024a_ballesteros` Debris flow dating and magnitude reconstruction en Advances in Debris-flow science and practice Eds. Matias Jakob, Scott McDougall, Paul Santi. (2024).</em></p>

# Incorporación de sedimentos (Entrainment)

Un segundo desafío destacado, que está relacionado con el primero, implica tener en cuenta los efectos de la incorporación o deposición de escombros a lo largo de las trayectorias del flujo. Un gran conjunto de evidencia indica que la incorporación puede aumentar enormemente los volúmenes de los flujos de escombros y el alcance de los peligros aguas abajo {cite}`hungr_debrisflow_2005,iverson_ouyang_2015,mergili_entrain_2016`. La inclusión de términos de incorporación en los modelos promediados en profundidad de flujos de escombros es trivial, aunque las formas apropiadas de los términos deben cumplir con las restricciones de conservación de masa y momento identificadas por Iverson y Ouyang {cite}`iverson_ouyang_2015`. 

Por otro lado, cualquier término de incorporación incluye necesariamente al menos un parámetro que no puede ser restringido por las leyes de conservación, y por lo tanto, el cálculo preciso de las tasas de incorporación que evolucionan en el tiempo y el espacio sigue siendo un problema fronterizo. Los experimentos a gran escala han revelado algunas características clave del proceso de incorporación {cite}`reid_entrainment_2016,zaginaev_2019`, y varios modelos del proceso han sido propuestos (Han et al., 2015), pero hasta donde sabemos, ninguno ha sido probado suficientemente como para utilizarse con gran confianza en la evaluación de amenazas.

En la práctica, siempre se adopta el mapeo de campo para estimar la diferencia en el volumen del flujo de escombros antes y después del evento, lo cual generalmente se considera como volumen erosionado si la cola del flujo de escombros se mueve fuera del área fuente al final del evento. Sin embargo, en el análisis retrospectivo de un flujo de escombros real, la tasa de incorporación (*entrainment*) en cada paso de tiempo debe calcularse utilizando modelos de incorporación, ya que la tasa de erosión es un parámetro de entrada en el análisis del alcance (*runout*). Puede ser cierto que un modelo de incorporación no pueda describir el proceso de erosión de todos los tipos de suelo. Sin embargo, con el avance en la comprensión del mecanismo de incorporación, la selección del modelo de incorporación puede mejorarse considerando el mecanismo de erosión dominante así como los tipos de suelo.

Para calcular la incorporación en un flujo de escombros real, se puede utilizar un modelo de alcance (*runout*) {cite}`pudasaini_twophase_2012`. En los modelos de alcance, el comportamiento reológico de los materiales suele calcularse de acuerdo con modelos friccionales, viscosos y Voellmy. Algunos de los modelos incorporan la tasa de erosión a través de un enfoque empírico, como *DAN3D* {cite}`mcdougall_2006` y *avaflow* {cite}`mergili_ravaflow_2017`. Sin embargo, como se discute en Mergili et al. {cite}`mergili_ravaflow_2017` y Han et al. {cite}`vaughan_graham_2021`, los modelos mecánicos de erosión basados en procesos {cite}`mergili_2016_erosion` son mejores para describir el proceso de erosión y transporte. Por lo tanto, otros modelos de alcance han incluido la tasa de erosión mediante un enfoque analítico, como *FLATModel* {cite}`medina_flatmodel_2008` y *Massflow* (Ouyang et al., 2015).

En el análisis de alcance con incorporación, el modelo de alcance con incorporación generalmente se calibra con base en las observaciones disponibles, como la distancia de alcance, el volumen final estimado y las velocidades máximas del flujo en ubicaciones específicas, calculadas a partir de sobrelevación (*runup*) o super-elevación {cite}`davies_1999,iverson_ouyang_2015,mergili_ravaflow_2017`. Sin embargo, el proceso de calibración siempre es desafiante debido a las mediciones limitadas en campo. Por lo tanto, los parámetros en los modelos de incorporación se determinan empíricamente o con base en investigaciones previas. Las características cinemáticas, como la velocidad y la altura del flujo, y las características de la erosión, como la tasa de erosión y la profundidad de erosión, se calculan posteriormente (Kang & Chan, 2018a). Además, generalmente se reportan la velocidad media y la variación del volumen total, y rara vez se describen tasas locales de erosión, excepto en Kang y Chan {cite}`kang_2022`.

## Escala de amplificación de volumen (*bulking*)

La incorporación de sedimento a lo largo del recorrido puede modificar drásticamente el volumen y el comportamiento reológico del flujo; el volumen final depositado puede superar en varios órdenes de magnitud al volumen movilizado inicialmente en la zona de falla {cite}`trujillo_vela_2022`. Algunos ejemplos documentados de esta amplificación son:

- **Lahar del Nevado del Ruiz, Colombia (1985)**: incrementó su volumen inicial entre 2 y 4 veces por la incorporación de material glaciar, depósitos volcánicos y sedimentos fluviales saturados a lo largo de los cauces del Lagunillas y del Chinchiná.
- **Flujo de detritos de Mocoa, Colombia (2017)**: experimentó un factor de amplificación de volumen de aproximadamente 7,5 veces respecto a la masa deslizada inicialmente en las cabeceras de las quebradas Taruca y Mulato {cite}`trujillo_vela_2022`.
- **Dolomitas, Italia (1997)**: un flujo de detritos iniciado con un volumen menor acumuló por arrastre en el canal un volumen final en el que el material incorporado representó cerca del 90 % del depósito total {cite}`kang_sediment_2024`.

### Mecanismos físicos de incorporación

La incorporación de sedimento ocurre principalmente a través de dos mecanismos complementarios {cite}`trujillo_vela_2022`:

1. **Desestabilización e incisión del lecho**: ocurre por las fuerzas de arrastre cortante que el flujo aplica sobre la superficie erodible, asistida por la pérdida súbita de resistencia del lecho saturado debido a la carga no drenada (*undrained loading*), las presiones de impacto y la licuefacción del material preexistente {cite}`mcdougall_2017_colloquium`.
2. **Socavación lateral de bancas (*bank undercutting*)**: la incisión y el descenso vertical del fondo del canal socavan el pie de los taludes marginales, que suelen encontrarse en equilibrio límite, provocando su colapso progresivo hacia el flujo.

### Enfoques de modelación matemática del entrainment

Para representar este fenómeno en los modelos de propagación se han propuesto tres aproximaciones de complejidad creciente {cite}`trujillo_vela_2022`:

- **Modelos empíricos/heurísticos**: prescriben una tasa de crecimiento volumétrico constante o una tasa de erosión específica definida a priori por el usuario, con base en observaciones de campo de eventos similares {cite}`mcdougall_2017_colloquium`.
- **Modelos basados en procesos físicos (balance de fuerzas límite)**: calculan la profundidad o tasa de erosión instantánea a partir del balance entre el esfuerzo cortante basal aplicado por el flujo y la resistencia límite al corte del lecho erodible, asumiendo que el material erosionado se acelera instantáneamente hasta alcanzar la velocidad media del flujo.
- **Formulaciones consistentes de conservación de momentum**: exigen que las ecuaciones incorporen no solo el balance de masa, sino también un término de producción de cantidad de movimiento inducido por la masa recién erosionada; de lo contrario, el modelo resulta físicamente inconsistente y subestima la disipación de energía del sistema. Un desarrollo reciente en esta línea es el número adimensional de *mobility scaling*, propuesto por Pudasaini y Krautblatter {cite}`pudasaini_krautblatter_2021`, que permite anticipar analíticamente el efecto del entrainment sobre la movilidad final del flujo.

### Leyes de erosión

El volumen final es la suma del volumen inicial y del incorporado a lo largo del recorrido {cite}`hungr_debrisflow_2005`:

$$
V_f = V_0 + \int_0^{L} E(x)\,dx
$$

donde $E(x)$ es el volumen incorporado por unidad de longitud.

La ley empírica de crecimiento exponencial reparte la amplificación observada en una longitud de arrastre $S$ mediante una tasa de crecimiento $E_s = \ln(V_f/V_0)/S$, y la erosión local resulta proporcional a la profundidad y la velocidad del flujo {cite}`mcdougall_hungr_2005`. Es fácil de calibrar con casos observados, pero no predice dónde ni cuándo habrá erosión.

Las leyes mecánicas obtienen la tasa de erosión del salto de esfuerzos en la base: $E = (\tau_1-\tau_2)/(\rho\,\bar{v})$, donde $\tau_1$ es el cortante que ejerce el flujo, $\tau_2$ la resistencia del lecho, $\rho$ la densidad y $\bar{v}$ la velocidad media {cite}`iverson_2012`. Una variante práctica supone que la profundidad erosionable crece 0,1 m por cada kPa de cortante por encima de un valor crítico de 1 kPa, con una tasa de 0,025 m/s {cite}`frank_2015`. Para mezclas de dos fases se han propuesto modelos que resuelven por separado la erosión de sólidos y fluido {cite}`pudasaini_fischer_2020`.

El contenido de agua del lecho es decisivo: en experimentos a gran escala, un lecho húmedo desarrolló sobrepresiones de poros que aumentaron a la vez la masa y el momento del flujo {cite}`iverson_2011`. En otros casos el material incorporado frena el flujo, de modo que más volumen no siempre significa más alcance {cite}`pudasaini_krautblatter_2021`.

Para una estimación por tramos, la guía del SGC adopta una relación entre la profundidad de erosión o depósito $D_j$ (m) y la pendiente $S_j$ (grados), $D_j = 0{,}133\,S_j - 2{,}49$, válida entre 4,5° y 18,7°, y suma el volumen como $V_c=\sum_j D_j W_j L_j$, con $W_j$ y $L_j$ el ancho y la longitud de cada tramo {cite}`sgc_avenidas_2026`.
