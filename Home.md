# Estudio de mareas a lo largo de una vía fluvial
## Autores
* Adonis Rafael González Godoy
* Eduardo Tremps Pallarés

## Descripción
Los barcos cuando navegan por cualquier zona, deben asegurarse de que hay una profundidad suficiente para no varar. Por eso, es absolutamente necesario saber cuando se llega a un lugar qué profundidades tenemos para garantizar que podemos navegar con seguridad. 
Sin embargo en zonas como la que vamos a ver en Argentina, se da el caso de que hay unas mareas muy grandes, que hacen variar  mucho la profundidad, pudiéndose dar la situación de que cuando estamos en pleamar (marea más alta, mayor nivel de agua) tenemos profundidad de sobra pero cuando estamos en bajamar (menos marea, menor nivel de agua) tenemos un accidente y varamos.
Para zonas de navegación muy extensas (horas de navegación), como en las vías fluviales, es interesante saber cómo va a ser la marea a lo largo de mi tránsito. Para clarificarlo vamos a mostrar una imagen (Los datos de esta imagen **NO** se corresponden con los extraídos en esta práctica): 

![Altura de marea en función de la hora en Houston (Texas). Fuente: https://www.almanac.com/astronomy/tides/TX/Pasadena/2019-12-31](https://www.almanac.com/sites/default/modules/tides/graph/9913/2019/12/31)
Altura de marea en función de la hora en Houston (Texas). Fuente: https://www.almanac.com/astronomy/tides/TX/Pasadena/2019-12-31

Como puede verse, comprobar el nivel de profundidad es necesario y muchas veces no es fácil cuando hay grandes mareas, porque estos pueden cambiar mucho.

## Información y sitio web
El sitio web utilizado es el del [Servicio de Hidrografía Naval](http://www.hidro.gob.ar/oceanografia/Tmareas/Form_Tmareas.asp) de la República Argentina, que proporciona datos públicos de diferentes variables en el ámbito naval y es comúnmente utilizado en Argentina. Al tener datos de diferentes boyas de medición con alturas de nivel de agua cada cierto tiempo, es una fuente perfecta para este cometido.
Por eso, es de agradecer al servicio de Hidrografía Naval Argentino su labor y el proporcionar estos datos. Nos han dado permiso para mostrar estos datos ya que son totalmente públicos y abierto, siendo común que sean empleados por todo tipo de empresas y comunidades educativas.

## Dataset
En el csv donde se encuentran los datos extraídos, pueden verse una serie de valores, en primer lugar estos van agrupados por **meses**, **días** y **horas**. Esto es importante, ya que estos datos sin un contexto temporal no servirían de nada. Dentro de su contexto temporal podemos encontrar:
* **Mes:**
* **Día:**
* **Hora:Minuto:**
* **Altura de agua:** este campo marca a un tiempo concreto (mes, día y hora) qué nivel de agua en metros había en ese momento en ese lugar donde está situada la boya. 
Así como una tabla superior que comenta los niveles más altos y más bajos de marea así como el nivel medio del agua.

## Utilidad
Como se ha visto en apartados precedentes la utilidad es muy clara, con estos datos del conjunto de boyas que se quiera, se puede saber la profundidad mínima que encontraremos durante nuestra navegación, y podemos planear a qué horas es más seguro pasar por un determinado lugar. También es necesario comparar entre los meses para ver los periodos en los que las mareas se repiten, de forma que se puede predecir de forma aproximada con qué podemos encontrarnos un determinado día a una determinada hora.

## Licencia
Se ha decidido escoger una licencia del tipo _CC BY-SA 4.0 License_ los motivos de esto son:
* Se da total libertad para el uso de estos datos ya sea con fines educativos o comerciales así como el de transformarlos a tal uso
* Se ha de de mencionar convenientemente la autoría de estos datos así como las modificaciones que se hayan efectuadoen caso de haberlos hecho.

## Código del Dataset
Puede accederse al código fuente a través del siguiente pinchando [aquí](https://github.com/adions025/webScrapping)

## Recursos
* Subirats, L., Calvo, M. (2019). Web Scraping. Editorial UOC.
* Masip, D. (2010). El Lenguaje Python. Editorial UOC.
* Lawson, R. (2015). Web Scraping with Python. Packt Publishing Ltd. Chapter 2. Scraping the Data.
