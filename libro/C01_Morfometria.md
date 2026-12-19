# Morfometría de cuencas torrenciales

La forma, el relieve y la red de drenaje de una cuenca condicionan la rapidez con que se concentra el agua y la capacidad de los cauces para mover sedimento, de modo que la morfometría anticipa, de manera preliminar, el tipo de flujo que puede esperarse en el abanico {cite}`de_haas_2024,wilford_2004`. Es una herramienta de tamizaje: ordena cuencas según su susceptibilidad, pero no sustituye la evidencia de campo ni la modelación {cite}`sgc_avenidas_2026`.

## Delimitación de la cuenca y del abanico

La cuenca aportante se cierra en el ápice del abanico, donde cambia el gradiente del canal y comienza el depósito. La longitud de la cuenca se mide en planta entre el ápice y el punto más lejano de la divisoria, y la pendiente del abanico entre el ápice y el punto más bajo de su perímetro {cite}`de_haas_2024`. Los valores de todos los índices dependen del punto de cierre y de la resolución del modelo de elevación, por lo que ambos deben reportarse.

## Parámetros de relieve

| Parámetro | Expresión | Referencia |
|---|---|---|
| Relieve de la cuenca | $H = H_{max}-H_{min}$ | {cite}`schumm_1956` |
| Relación de relieve | $R_h = H/L$ | {cite}`schumm_1956` |
| Índice de Melton | $M = H/\sqrt{A}$ | {cite}`melton_1965` |
| Curva hipsométrica | Distribución del área con la altura | {cite}`strahler_1952` |

Aquí $A$ es el área de la cuenca y $L$ su longitud. Una relación de relieve y un índice de Melton altos indican cuencas cortas y empinadas, con alta energía disponible para el transporte de sedimentos {cite}`melton_1965,schumm_1956`.

## Parámetros de forma

| Parámetro | Expresión | Referencia |
|---|---|---|
| Factor de forma | $F_f = A/L^2$ | {cite}`horton_1932` |
| Coeficiente de compacidad | $K_c = P/(2\sqrt{\pi A})$ | {cite}`sgc_avenidas_2026` |
| Relación de circularidad | $R_c = 4\pi A/P^2$ | {cite}`sgc_avenidas_2026` |
| Relación de elongación | $R_e = 2\sqrt{A/\pi}/L$ | {cite}`schumm_1956` |

$P$ es el perímetro. Las cuencas compactas tienden a concentrar la escorrentía en menos tiempo que las alargadas, lo que favorece caudales pico más altos para una misma lluvia {cite}`horton_1932`.

## Red de drenaje y tiempo de respuesta

La jerarquía de los cauces se describe con el orden de Strahler {cite}`strahler_1957`, y la disección del terreno con la densidad de drenaje $D_d=\sum L_i/A$ y la frecuencia de cauces $F_s=N/A$, donde $L_i$ es la longitud de cada cauce y $N$ el número de cauces {cite}`horton_1945`. El tiempo de concentración se estima con frecuencia mediante la expresión de Kirpich, $t_c = 0{,}0195\,L_c^{0.77}S^{-0.385}$, con $t_c$ en minutos, $L_c$ la longitud del cauce en metros y $S$ su pendiente en m/m {cite}`kirpich_1940`. Esta ecuación se calibró en pequeñas cuencas agrícolas, por lo que en cuencas de montaña debe tomarse como orden de magnitud.

## Criterios para identificar cuencas torrenciales

En una base de datos mundial, las cuencas dominadas por coluvión, por flujos de detritos y por crecientes se separan claramente por su área, su índice de Melton y la pendiente del abanico (ver la tabla del capítulo {doc}`02_Flujos`): las medianas del índice de Melton son 1,59, 0,88 y 0,32, y las de la pendiente del abanico 37,4°, 9,8° y 3,2°, respectivamente {cite}`de_haas_2024`. Las distribuciones se traslapan, así que una mediana no es un umbral.

Un criterio muy usado combina el índice de Melton con la longitud de la cuenca {cite}`wilford_2004`:

| Proceso dominante | Índice de Melton | Longitud de la cuenca |
|---|---|---|
| Creciente | menor que 0,3 | cualquiera |
| Inundación de detritos | 0,3 a 0,6 | cualquiera |
| Inundación de detritos | mayor que 0,6 | 2,7 km o más |
| Flujo de detritos | mayor que 0,6 | menor que 2,7 km |

Estos límites se calibraron en Columbia Británica y deben verificarse localmente. Durante eventos de muy alta magnitud, cuencas clasificadas como de creciente pueden producir inundaciones de detritos {cite}`brenna_geomorphic_2023`. En los Andes colombianos se han explorado criterios morfométricos propios para cuencas propensas a avenidas torrenciales {cite}`arango_morphometrical_2021`.

## Uso en la guía del Servicio Geológico Colombiano

La guía del SGC emplea la morfometría dentro de una evaluación preliminar de torrencialidad que además considera la historia de eventos, los depósitos, los procesos en las laderas, la escorrentía, las intervenciones antrópicas y el material leñoso. Para las cuencas del grupo torrencial reporta áreas entre 0,22 y 18,68 km², órdenes de cauce entre 2 y 4, índices de Melton entre 0,01 y 0,92 y densidades de drenaje entre 0,75 y 4,21, y pide subdividir las cuencas de más de 20 km² {cite}`sgc_avenidas_2026`. El detalle se presenta en el capítulo {doc}`21_GuiaSGC`.
