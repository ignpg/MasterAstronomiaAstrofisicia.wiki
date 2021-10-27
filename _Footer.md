He buscado diferentes proyectos cuyos objetivos interseccionen con alguno de los nuestros, desde la toma automática de imágenes de gran campo, pasando por su análisis, calibración y extracción, y terminando en la emisión de alertas de los transitorios encontrados. Os dejo aquí lo que encontré:

Estado del arte en cuestiones de detección y clasificación de eventos transitorios:
[Real-Time detection and classification of astronomical transient events: The state-of-the-art](https://arxiv.org/abs/2105.00089)

De aquí he sacado los siguientes proyectos:

1. Catalina Real-time Transient Survey (**CRTS**)
2. The Panoramic Survey Telescope and Rapid Response System (**Pan-STARRS**)
3. Zwicky Transient Factory (**ZTF**) [Continuación del Palomar Transient Factory (**PTF**)]

A los que he añadido:

4. All Sky Automated Survey for Supernovae (**ASAS-SN**) [Continuación de All Sky Automated Survey (**ASAS**)]

A continuación recojo toda la literatura que he ido recopilando:

# [CRTS](https://arxiv.org/pdf/0809.1394.pdf)
## Objetivos
1. Búsqueda de NEOs
2. Monitorización de galaxias confirmadas espectroscópicamente con SDSS en busca de SNe.
## Instrumentación
_Descripcción obsoleta, ha sido mejorada hace un par de años pero los artículos que hay usan los datos tomados con esta instrumentación_
  1. MLS: 1.5 m. 4096x4096 CCD. Campo de visión de 1.2 grados cuadrados. Manitud límite 21.5 en V.
  2. CSS: 0.7 m. 4096x4096 CCD. Campo de visión de 8.1 grados cuadrados. Magnitud límite 19.5 en V.
  3. SSS: 0.5 m. 4096x4096 CCD. Campo de visión de 4.2 grados cuadrados. Magnitud límite 19.0 en V.

## Particularidades
  * No usan filtros. Para la calibración fotométrica usan la banda V mediante una transformación descrita en [Drake et al. [2013]](https://arxiv.org/abs/1211.2866)

  * No barre indistintamente todo el cielo disponible. Cada telescopio tiene una lista de coordenadas que combinadas barren la mayor parte del cielo salvo por dos condiciones impuestas: (1) lejanía con fuentes brillantes y (2) descarte de la zona del plano galáctico abs(Latitud) < 15 grados.
![Coverage](http://nesssi.cacr.caltech.edu/catalina/images/CSSinvAll.png)

  * Para el análisis de las imágenes siguen dos estrategias:
    1. Cotejo de las detecciones encontradas en una imagen con un catálogo propio elaborado sumando imágenes previas de la msima región del cielo.
    1. Diferencia entre imágenes. La rutina de observación para una misma región del cielo es la toma de 4 imágenes separadas 10 minutos en el tiempo.

Resumen de 9 años monitorizando galaxias: https://arxiv.org/abs/1810.01448

# [Pan-STARRS](https://arxiv.org/abs/1612.05560)

## Objetivo
Elaboración de survey en los filtros grizy (PS1) de todo el cielo por encima de -30 grados en declinación.

## Instrumentación
  1. PS1: 1.8 m. 4846x4846 CCD. Campo de visión de 11 grados cuadrados. Magnitud límite ~21-22 en función del filtro.
  2. PS2: Igual a PS1.

El objetivo es disponer de otros dos telescopios iguales, haciendo un total de 4.

## Particularidades
  * Usan filtros propios similares pero no idénticos al sistema SLOAN. [Filtros PS1](http://svo2.cab.inta-csic.es/svo/theory/fps3/index.php?mode=browse&gname=PAN-STARRS).
  * Workflow:
    1. Summit Processing: Sería nuestro BASS, que programa las observaciones a realizar cada noche.
    1. Image Processing Pipeline: A partir de las imágenes programadas y tomadas, este subsistema convierte dichas imágenes en medidas calibradas de objetos astronómicos. Sería nuestro TREVLE.
    1. Moving Object Processing System: No tenemos nada que se encargue de esto.
    1. Publised Science Products Subsystem: Por último, esto encajaría con la base de datos que tenemos.

THE PAN-STARRS DATA PROCESSING SYSTEM
https://arxiv.org/abs/1612.05240

PAN-STARRS PHOTOMETRIC AND ASTROMETRIC CALIBRATION
https://arxiv.org/abs/1612.05242

# [ZTF](https://arxiv.org/pdf/1902.01932.pdf)

## Objetivo
Búsqueda de transitorios en el cielo a la par que servir como precursor para el sistema de alertas del futuro LSST.

## Instrumentación
Reutilizan y mejoran el telescopio [P48](https://sites.astro.caltech.edu/palomar/about/telescopes/oschin.html) de 1.2m de su misión predecesora, Palomar Transient Factory (PTF). 47 grados cuadrados de campo de visión.

## Particularidades
  * Usa filtros g, r e i propios (http://svo2.cab.inta-csic.es/svo/theory/fps3/index.php?mode=browse&gname=Palomar&gname2=ZTF).
  * El análisis de las detecciones se basa en la diferencia entre imágenes. Al finalizar cada noche, se apilan las imágenes de una misma región del cielo y será usada la siguiente vez que se observe dicha región.
  * La configuración que tenía en su precursor (PTF) era muy parecido a lo que tenemos ahora, donde el telescopio de gran campo (P48) barría el cielo y las detecciones eran enviadas al segundo telescopio (P60) para realizar un seguimiento, aúnque no hacen mención alguna a este segundo telescopio en los artículos más recientes.

# [ASAS-SN](https://arxiv.org/abs/1604.00396)

## Objetivo
Monitorización de todo el cielo en busca de SNe cercanas y otros transitorios luminosos (disrupciones de marea, brotes en AGN,...)

## [Instrumentación](http://www.astronomy.ohio-state.edu/~shappee/assassin.html)
Sobre una misma montura tienen instalados varios teleobjetivos de 14 cm de apertura. Campo de visión de 20 grados cuadrados. Magnitud límite de 17 en V.

## Particularidades
* Este proyecto comenzó en el [1997](https://arxiv.org/pdf/astro-ph/9712146.pdf) con el objetivo de mapear el cielo en busca de estrellas variables. Pasada casi una década de su primer prototipo ([2003](https://arxiv.org/abs/astro-ph/0210283),[2004](https://arxiv.org/abs/astro-ph/0401125),[2004](https://arxiv.org/abs/astro-ph/0406256),[2004](https://arxiv.org/abs/astro-ph/0412645) y [2005](https://arxiv.org/abs/astro-ph/0508017)), surgió un nuevo 'spinoff' en búsca de SNe: [2013−2014](https://arxiv.org/abs/1604.00396), [2015](https://arxiv.org/abs/1610.03061), [2016](https://arxiv.org/abs/1704.02320) y [2017](https://arxiv.org/abs/1706.07060).
* Ya más reciente, este [mismo año](https://arxiv.org/abs/2108.04839) han publicado su estrategia de seguimiento para las alertas emitidas por LVC, donde imponen un límite en MPc y comprueban si la probabilidad de que uno de los cuerpos implicados sea una estrella de neutrones es mayor al 60%.


# Comparativa de los proyectos con BOOTES

## Cadencia de observación
Si bien no podemos competir con los proyectos previamente descritos en cuanto a profundidad, donde nuestra magnitud límite se situa en torno a 13-14 y 14.5-15.5 magnitudes en el filtro G de GAIA, si podemos competir en cuanto a la cadencia.

La configuración actual de BOOTES Automated Sky Scan (BASS), alternando las CCDs de 5x5 para el plano galáctico y 15x15 para el resto del cielo, tiene la siguiente distribución:

![](https://i.ibb.co/pbspbdW/bass-act.png)

_Donde el eje de ordenadas representa la cantidad de noches necesarias para completar un survey del cielo disponible._

Es decir, que en función del mes, tardamos entre 1.2 y 1.9 días en completar un barrido.

Tenemos otra configuración posible, que sería la de barrer el cielo, indistintamente de la región, con la CCD de 15x15, la cual ahondaría mucho más en la ventaja de la cadencia:

![](https://i.ibb.co/LS8Wr0t/bass-2png.png)

Pudiendo barrer el cielo entre cada 0.43 y 0.64 días. Ésta configuración relajaría la observación del plano galáctico con respecto a la configuración actual, pero el software está programado para tomar imágenes simultaneamente con ambas CCDs, por lo que, añadiendo un offset a la lista de coordenadas, cada 9 surveys (~4.8 días), se disponga de un survey con la ccd de 5x5 y 9 con la de 15x15.

## Colaboración entre observatorios

No he visto que hagan mención al descarte de los falsos positivos detectados durante el procesamiento de las imágenes, pero la dupla de B1A y B1B rastreando y confirmando sin duda que es otro aspecto crucial en el descubrimiento de transitorios. 

Por su parte, el tener observatorios distribuidos por diferentes longitudes de la tierra nos permite realizar un seguimiento cuasi-continuo de las detecciones que realizamos. He visto que solo ASAS-SN tiene una cobertura similar, llegando incluso a ver planificaciones de situar 4 telescopios juntos cono tiene previsto Pan-STARRS.

## Barrido indiscriminado de todo el cielo

Si bien tenemos proyectos como Pan-STARRS que realizan un barrido de todo el cielo como lo hacemos nosotros, otros proyectos se limitan bien a la monitorización de objetos en particular o bien descartan regiones importantes como el plano galáctico.

## Análisis en tiempo real

Si bien no disponemos de una etapa de clasificación automatizada, pienso que no es tan crucial. Tenemos un software que en la actualidad tarda entorno a 3-4 min para imágenes del plano galáctico y 1 min para el resto de regiones. Esto se traduce en una rápida respuesta de confirmación por parte de B1B, y una vez dicha confirmación se produce se envía un análisis preliminar a B2, con espectro incluido (cuando sale). Todo esto sin interacción humana.

## Recursos

Por último, creo que también cabría mencionar el hecho de que esta nueva funcionalidad de la red BOOTES no ha necesitado de nueva infraestructura (salvo la del servidor para procesar las imágenes), si no que se ha aprovechado la que ya había. Respetando la finalidad principal del proyecto, se ha propuesto como objetivo el darle uso al tiempo muerto entre alerta y alerta de la red GCN para ampliar la funcionalidad de la red de observatorios.