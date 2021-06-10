# 1. Selección de la ventana de corte

Examinando las imágenes se observa que todas tienen el mismo tamaño, por lo que definimos una ventana de corte común para todas con los siguientes valores:

Columnas = _[178:220]_

Filas = _[1:2050]_

A su vez, se definen los límites en las columnas de una forma simétrica, es decir, ambos lados lados del espectro y manteniendo el rango de filas para así poder extraer el nivel de fondo

Columnas_BG = _[157:177],[221:242]_

# 2. Apilado de Bias

Se leen los 11 Bias, se cortan y se apilan en una matriz tridimensional para posteriormente calcular el valor mediano a lo largo de uno de los ejes:

![](https://i.ibb.co/GvcKH5q/image1.png)

# 3. Apilado de Flats y corrección de los mismos de Bias

De forma similar, se leen los 6 Flats, se cortan, se les sustrae el nivel de Bias y se apilan para la obtención del MasterFlat sin normalizar:

![](https://i.ibb.co/H4bvkbn/image2.png)

# 4. Normalización de MasterFlat

Solo queda normalizar dicho Flat para que el rango de valores del mismo esté situado en valores cercanos a 1

![](https://i.ibb.co/KK4cXCt/image3.png)

# 5. Lectura y reducción de las imágenes de calibración

Pasamos ahora al análisis de las imágenes de las lámparas de calibración. Una por una, se reducen y se obtienen las siguientes imágenes:

![](https://i.ibb.co/XFW9cV0/image4.png)

# 6. Identificación manual de las líneas de emisión

Se buscan los máximos locales y se cotejan dichos máximos con los picos de emisión:

![](https://i.ibb.co/xLKMZwd/image5.png)

Nótese que los espectros se han invertido en el eje de las abscisas.

# 7. Calibración de longitud de onda

Una vez identificadas todos los picos de emisión y se ha establecido la relación con su longitud de onda correspondiente se ajusta una función polinómica de grado 4:

![](https://i.ibb.co/6wt3HJW/image6.png)

Usando ahora esta función polinómica estableceremos una relación directa entre fila y longitud de onda.

# 8. Lectura y reducción del espectro 2D

Se lee la imagen y se aplican dos cortes, el primero con la región de interés y el segundo con la información del fondo. En paralelo se les aplica la corrección por Bias:

![](https://i.ibb.co/Q9ztwTB/image7.png)
![](https://i.ibb.co/0jfNt3J/image8.png)

Una vez se elimina el valor del fondo al espectro se procede ahora a la corrección por el Flat normalizado. Se representa el espectro, calculado como el sumatorio de las filas, antes y después de la corrección:

![](https://i.ibb.co/RQcNjL2/image9.png)

# 9. Aplicación de la calibración en longitud de onda

Usando la función obtenida a partir de las lámparas solo queda convertir de filas a Angstrom, obteniendo la siguiente distribución:

![](https://i.ibb.co/ZN1VN3K/image10.png)

# 10. Normalización del continuo

Observando que no existen, aparentemente, líneas de emisión en el espectro, para la normalización se escogen los máximos locales tras aplicar un filtro de la mediana y se extrapola una función que se usará para la normalización:

![](https://i.ibb.co/YPfn4Nt/image11.png)

![](https://i.ibb.co/hX4KrCk/image12.png)


