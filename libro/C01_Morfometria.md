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

Estos límites se calibraron en Columbia Británica y deben verificarse localmente. Durante eventos de muy alta magnitud, cuencas clasificadas como de creciente pueden producir inundaciones de detritos {cite}`brenna_geomorphic_2023`.

## Morfometría de cuencas torrenciales en los Andes colombianos

La susceptibilidad a flujos torrenciales a escala de cuenca es un paso necesario para priorizar las zonas donde se requieren mapas de amenaza y riesgo, y en la región Andina colombiana, donde estos fenómenos son frecuentes y destructivos, se ha estudiado poco. {cite:t}`arango_morphometrical_2021` analizaron cuencas de montaña del norte de los Andes colombianos con parámetros morfométricos y técnicas de aprendizaje automático. Los parámetros se agrupan en cuatro familias (red de drenaje, geometría de la cuenca, textura del drenaje y relieve), y con varios métodos estadísticos de selección de variables se escogieron los de mayor relación con la condición torrencial.

```{figure} images/arango2021/fig1.png
:width: 65%
:name: fig-arango-1

Localización de las cuencas torrenciales (puntos negros) y no torrenciales (anillos). Fuente: {cite:t}`arango_morphometrical_2021`, fig. 1. © Springer Nature.
```

En las figuras siguientes, T identifica las cuencas torrenciales y nT las no torrenciales. Las medianas que se mencionan son valores aproximados leídos de los diagramas de cajas, y las distribuciones se traslapan, de modo que ninguna funciona por sí sola como umbral.

### Geometría de la cuenca

El área de los dos grupos es parecida, pero las cuencas torrenciales tienden a ser más alargadas: su factor de forma mediano es cercano a 0,14 frente a 0,19, y su relación de elongación cercana a 0,42 frente a 0,49.

```{figure} images/arango2021/fig4.png
:width: 90%
:name: fig-arango-4

Parámetros de geometría de las cuencas torrenciales (T) y no torrenciales (nT). Fuente: {cite:t}`arango_morphometrical_2021`, fig. 4. © Springer Nature.
```

### Textura del drenaje

A los índices de la sección anterior se suma la constante de mantenimiento del canal, el inverso de la densidad de drenaje, que expresa el área necesaria para sostener una unidad de longitud de cauce:

$$
C = \frac{1}{D_d} = \frac{A}{\sum_i L_i}
$$

Las cuencas torrenciales muestran menor densidad de drenaje (mediana cercana a 0,75 frente a 1,4 km/km²) y, en consecuencia, mayor constante de mantenimiento (cerca de 1,3 frente a 0,7 km²/km).

```{figure} images/arango2021/fig5.png
:width: 90%
:name: fig-arango-5

Parámetros de textura del drenaje. Fuente: {cite:t}`arango_morphometrical_2021`, fig. 5. © Springer Nature.
```

### Relieve

La relación de relieve ofrece el contraste más claro, con una mediana cercana a 0,13 en las cuencas torrenciales y a 0,05 en las no torrenciales. El relieve total y el índice de Melton también son mayores en el primer grupo (cerca de 2,0 frente a 1,5 km, y de 0,33 frente a 0,24), aunque con más traslape, y la pendiente media de la cuenca casi no los diferencia.

```{figure} images/arango2021/fig6.png
:width: 90%
:name: fig-arango-6

Parámetros de relieve. Fuente: {cite:t}`arango_morphometrical_2021`, fig. 6. © Springer Nature.
```

### Selección de variables y clasificación

Muchos parámetros morfométricos están correlacionados entre sí, por lo que no aportan información independiente. La matriz de correlación permite identificar las redundancias antes de construir los modelos.

```{figure} images/arango2021/fig7.png
:width: 85%
:name: fig-arango-7

Matriz de correlación entre los parámetros morfométricos, agrupados por familia. Fuente: {cite:t}`arango_morphometrical_2021`, fig. 7. © Springer Nature.
```

Según los resultados, las características de relieve y de textura del drenaje son las más importantes para estudiar la susceptibilidad torrencial, y dentro de ellas ocupan los primeros lugares la relación de relieve y la constante de mantenimiento del canal. La figura siguiente compara las distribuciones de estas dos variables, del relieve y del factor de forma.

```{figure} images/arango2021/fig9.png
:width: 90%
:name: fig-arango-9

Distribución de la relación de relieve, la constante de mantenimiento del canal, el relieve y el factor de forma. Fuente: {cite:t}`arango_morphometrical_2021`, fig. 9. © Springer Nature.
```

En el plano de componentes principales construido con esas cuatro variables, los dos grupos de cuencas tienden a separarse, principalmente a lo largo del eje asociado a la relación de relieve. La curva de aprendizaje muestra un puntaje de prueba que se estabiliza cerca de 0,85.

```{figure} images/arango2021/fig10.png
:width: 75%
:name: fig-arango-10

Componentes principales de las cuatro variables seleccionadas. Fuente: {cite:t}`arango_morphometrical_2021`, fig. 10. © Springer Nature.
```

```{figure} images/arango2021/fig11.png
:width: 70%
:name: fig-arango-11

Curva de aprendizaje, con los puntajes de entrenamiento y de prueba. Fuente: {cite:t}`arango_morphometrical_2021`, fig. 11. © Springer Nature.
```

### El índice de Melton en los Andes

El índice de Melton tiene buena capacidad de predicción, pero los umbrales propuestos en la literatura no son válidos en los Andes colombianos {cite}`arango_morphometrical_2021`. Al superponer los límites de {cite:t}`wilford_2004` se observan cuencas torrenciales con $M<0{,}3$, en el campo de las crecientes, y cuencas no torrenciales con $M>0{,}3$. Para un mismo valor de área, orden de la cuenca o índice de Melton, las cuencas torrenciales tienden a tener mayor relación de relieve, por lo que conviene usar el índice junto con ella.

```{figure} images/arango2021/fig12.png
:width: 75%
:name: fig-arango-12

Índice de Melton y longitud de la cuenca, con los campos de crecientes, inundaciones de detritos y flujos de detritos. Fuente: {cite:t}`arango_morphometrical_2021`, fig. 12. © Springer Nature.
```

```{figure} images/arango2021/fig13.png
:width: 100%
:name: fig-arango-13

Relación de relieve frente al área, el orden de la cuenca y el índice de Melton. Fuente: {cite:t}`arango_morphometrical_2021`, fig. 13. © Springer Nature.
```
