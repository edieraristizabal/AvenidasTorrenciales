# Conectividad de sedimentos

No todo el sedimento que se desprende en las laderas llega al cauce, ni todo el que llega al cauce sale de la cuenca. La conectividad de sedimentos describe el grado en que las distintas partes del paisaje están acopladas para transferir material, y depende de la estructura del relieve y de los procesos que actúan sobre él en distintas escalas de tiempo {cite}`bracken_2015,heckmann_2018`.

## Índice de conectividad

El índice de conectividad más usado se calcula en un SIG a partir del modelo de elevación {cite}`borselli_2008`:

$$
IC = \log_{10}\left(\frac{D_{up}}{D_{dn}}\right) = \log_{10}\left(\frac{\bar{W}\,\bar{S}\,\sqrt{A}}{\sum_i d_i/(W_i\,S_i)}\right)
$$

El componente aguas arriba, $D_{up}$, resume la capacidad del área aportante para entregar sedimento mediante su factor de resistencia medio $\bar{W}$, su pendiente media $\bar{S}$ y su área $A$. El componente aguas abajo, $D_{dn}$, suma el recorrido hasta el objetivo (cauce o salida), ponderando la longitud $d_i$ de cada celda por $W_i$ y $S_i$. Para cuencas alpinas de montaña se propuso calcular $W$ a partir de la rugosidad del terreno en lugar de la cobertura {cite}`cavalli_2013`, y existe una herramienta libre que implementa este cálculo {cite}`crema_cavalli_2018`.

El índice describe conectividad potencial relativa, no volúmenes de sedimento. Sus valores dependen de la resolución del modelo de elevación y del objetivo elegido, por lo que no son comparables entre estudios sin esa información, y debe contrastarse con evidencia de campo {cite}`heckmann_2018`.

## Cuencas limitadas e ilimitadas en sedimento

Las cuencas limitadas por suministro requieren que el cauce se recargue antes de producir un nuevo flujo, de modo que la magnitud depende del material acumulado. En las cuencas ilimitadas en suministro puede haber flujo cada vez que se supera el umbral de lluvia, y la magnitud depende sobre todo de la tormenta {cite}`bovis_jakob_1999`. Un incendio o un sismo pueden volver temporalmente ilimitada una cuenca limitada {cite}`stoffel_2024`. La respuesta de cada tipo de cuenca ante el cambio climático se discute en el capítulo {doc}`02_Hidrometeorologia`.

## Del mapa de conectividad a la amenaza

Para la evaluación de amenaza conviene cruzar tres elementos: dónde hay sedimento disponible, qué tan conectado está con la red de drenaje y cuánto puede incorporar el flujo en su recorrido. El último se trata en el capítulo {doc}`02_Entrainment`.
