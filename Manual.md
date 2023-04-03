
## Introducción

Stock Analyst le permitirá gestionar los datos de valoración de las acciones que usted elija y ordenar dichas acciones en función de su CAGR a 3 años (entre otras cosas).

Al ser una **aplicación de línea de comando** requiere de ciertos conocimientos avanzados de informática. Puede consultar la [**Guía para Novatos**](https://github.com/PedroPareja/stock-analyst-docs/wiki/Gu%C3%ADa-para-Novatos)

Esta aplicación **no está pensada** para modelar **empresas financieras o cíclicas**

## Requisitos del Sistema

El sistema debe tener instalado **.Net 6.0** para **aplicaciones de escritorio windows x64** (.NET Desktop Runtime).

[Ver información detallada](https://github.com/PedroPareja/stock-analyst-docs/wiki#requisitos-del-sistema).

## Cómo Añadir una Nueva Acción

Los pasos para añadir una acción nueva al sistema son los siguientes:
* [Buscar el ticker](https://github.com/PedroPareja/stock-analyst-docs/wiki/Manual#b%C3%BAsqueda-del-ticker-de-una-acci%C3%B3n)
* [Incorporar los datos históricos fundamentales](https://github.com/PedroPareja/stock-analyst-docs/wiki/Manual#datos-fundamentales---importaci%C3%B3n-desde-tikr) de la compañía:
  * Income Statement
  * Balance Sheet
  * Cash Flow Statement
* Establecer los [parámetros de valoración](https://github.com/PedroPareja/stock-analyst-docs/wiki/Manual#par%C3%A1metros-de-valoraci%C3%B3n):
  * Establecer los beneficios estimados para el primer año (Opcional)
  * Revisar la tasa de crecimiento generada automáticamente
  * Múltiplo PER
  * Múltiplo P / FCF
  * Múltiplo EV / EBITDA
  * Múltiplo EV / EBIT
* Repasar los demás parámetros de valoración generados automáticamente y corregirlos en caso de que sea necesario

## Operativa Diaria

Éste es el procedimiento que recomiendo para el día a día:

* [Actualizar los precios](https://github.com/PedroPareja/stock-analyst-docs/wiki/Manual#actualizaci%C3%B3n-del-precio-de-las-acciones) de las acciones
* Comprobar si hay acciones/compañías con [actualizaciones pendientes de los datos financieros](https://github.com/PedroPareja/stock-analyst-docs/wiki/Manual#comprobaci%C3%B3n-de-la-vigencia-de-los-datos-fundamentales)
* Visualizar el [listado de los CAGR actuales](https://github.com/PedroPareja/stock-analyst-docs/wiki/Manual#listado-de-acciones-en-funci%C3%B3n-del-rendimiento-esperado) resultantes

De esta forma tendremos de una forma muy rápida una visual de las opciones con rendimientos futuros esperados más atractivos (y las que menos) de entre las empresas que hayamos estudiado y modelado.

## Búsqueda del Ticker de una Acción

Es importante que el ticker de las acciones que queremos añadir/procesar sea el correcto y coincida con el adoptado por Yahoo Finance, ya que la aplicación se conectará a este sistema para recoger el precio actual y los precios históricos de la acción. Esto es especialmente relevante para las acciones de fuera de EEUU, ya que distintos proveedores de datos asignan distintos sufijos en función del mercado a estos tickers; es decir, para el caso de las acciones que no son de EEUU el ticker que encontraremos en TIKR y en Yahoo Finance será distinto.

La aplicación contiene en comando `search` para ayudarnos a seleccionar el ticker correcto:
```
analyst search <término-a-buscar>
```

#### Ejemplo
```
analyst search "Storskogen Group"
```
![](https://github.com/PedroPareja/stock-analyst-docs/raw/main/Media/Images/Screens/search-example.png)

## Datos Fundamentales - ~Importación desde TIKR~

_Nota: esta funcionalidad ya no está disponible_

Obtendremos los datos fundamentales de las distintas compañías a través de TIKR. 

**TIKR debe de estar en inglés** o la importación no funcionará.

Para las tablas de **INCOME STATEMENT, BALANCE SHEET y CASH FLOW STATEMENT** (en el apartado de FINANCIALS) haremos lo siguiente:
* Nos aseguramos de que muestra los informes anuales (**ANNUAL**) 
* Nos aseguramos de que **DISPLAY UNITS = MM**
* Nos aseguramos de que la divisa de los datos financieros y del precio en el que cotiza es la misma
* Nos aseguramos de que el periodo de tiempo seleccionado comprende **al menos los 5 últimos años**
* Copiamos la tabla haciendo clic en **"COPY TABLE"** o en el símbolo del portapapeles
* Ejecutamos el comando para importar dicha tabla en stock analyst: `analyst tikr <ticker>`

El copiar la tabla y ejecutar el comando para importarla en el programa **lo tenemos que repetir para cada una de las 3 tablas**

La primera vez que importemos datos para una nueva compañía el sistema obtendrá en linea otros datos como el nombre de la compañía, el precio actual y los datos de precios históricos.

## Parámetros de Valoración

Para consultar y manipular los parámetros de valoración de una acción/compañía utilizaremos el parámetro `valuation` (o en su forma corta `val`):
```
analyst val <ticker> <opción>
```

La mayoría de los parámetros de valoración se establecerán de forma automática una vez que importe los datos fundamentales: **no olvide revisarlos** y corregirlos en caso de que sea necesario. Los múltiplos de valoración siempre será necesario introducirlos a mano: puede usar como referencia la media histórica de los últimos 5 años que encontrará en la pantalla de visualización de parámetros.

Recuerde que para que una acción aparezca en el [listado de retorno CAGR](https://github.com/PedroPareja/stock-analyst-docs/wiki/Manual#listado-de-acciones-en-funci%C3%B3n-del-rendimiento-esperado) ésta debe de tener asignada al menos un parámetro de valoración (y preferiblemente querrá asignar más de uno, por ejemplo 3: PER, P/FCF y EV/EBITDA)

### Visualización de los Parámetros Actuales

Para visualizar los parámetros, además de información adicional sobre la acción utilizaremos la opción `info`:
```
analyst val <ticker> info
```
#### Ejemplo
```
analyst val GOOGL info
```
![](https://github.com/PedroPareja/stock-analyst-docs/raw/main/Media/Images/Screens/val-info-example.png)

### Establecer los Parámetros de Valoración

Para establecer los parámetros de valoración utilizaremos la opción `set`:
```
analyst val <ticker> set <val-param> <valor>
```

Los valores posibles para `val-param` son:
* `REV`: ventas estimadas para el siguiente año (en millones)
* `PER`: múltiplo PER
* `FCF`: múltiplo P/FCF
* `EBITDA`: múltiplo EV/EBITDA
* `EBIT`: múltiplo EV/EBIT
* `GROWTH`: crecimiento estimado de ventas (tanto por 1)
* `EBITMARGIN`: margen EBIT (tanto por 1)
* `TAXRATE`: ratio de impuestos (tanto por 1)
* `SHARESINCREASE`: aumento (o disminución si es negativo) de las acciones por año (en millones)
* `NETDEBTINCREASE`: aumento (o disminución si es negativo) de la deuda neta por año (en millones)

Tras realizar modificaciones en los parámetros de valoración es conveniente comprobar que todo ha quedado como deseábamos utilizando el comando `info` de nuevo.

#### Ejemplo
```
analyst val GOOGL set PER 21
```
![](https://github.com/PedroPareja/stock-analyst-docs/raw/main/Media/Images/Screens/val-set-example.png)

## Actualización del Precio de las Acciones

Para actualizar el precio de las acciones utilizaremos el comando `update`:
```
analyst update
```

También se actualizarán los precios históricos de las acciones una vez superados los 30 días de la última actualización de dichos 
datos históricos

Este comando **no actualizará los precios de las acciones que ya fueron actualizadas en ese mismo día**. Para forzar
la actualización de todas las acciones puede utilizar la opción `force`:
```
analyst update force
```

#### Ejemplo
```
analyst update
```
![](https://github.com/PedroPareja/stock-analyst-docs/raw/main/Media/Images/Screens/update-example.png)

## Listado de Acciones en Función del Rendimiento Esperado

Podemos obtener un listado de las acciones ordenado por el **CAGR esperado a 3 años** con el comando `list`:
```
analyst list
```

#### Ejemplo
```
analyst list
```
![](https://github.com/PedroPareja/stock-analyst-docs/raw/main/Media/Images/Screens/list-example.png)

## Borrado de una Acción

Para borrar todos los datos relacionados con una acción específica disponemos del comando `clean`:
```
analyst clean <ticker>
```

#### Ejemplo
```
analyst clear SAN.MC
```

![](https://github.com/PedroPareja/stock-analyst-docs/raw/main/Media/Images/Screens/clean-example.png)

## Exportación de los Datos y Proyecciones de una Acción

Podemos exportar los datos y las proyecciones futuras de una acción/compañía en formato CSV:
```
analyst export <ticker> <nombre-fichero>
```

### Apertura de fichero CSV

Cuando abramos el fichero resultante es importante indicarle al software que **para la separación decimal se utiliza el punto**, en el caso de LibreOffice esto se haría indicando que el idioma del CVS es inglés de EEUU:

![](https://github.com/PedroPareja/stock-analyst-docs/raw/main/Media/Images/Screens/SpreadSheet/csv-options.png)

#### Ejemplo
```
analyst export GOOGL GOOGL.csv
```
![](https://github.com/PedroPareja/stock-analyst-docs/raw/main/Media/Images/Screens/export-example.png)

#### Ejemplo de Resultado
![](https://github.com/PedroPareja/stock-analyst-docs/raw/main/Media/Images/Screens/SpreadSheet/csv-export.png)

## Comprobación de la Vigencia de los Datos Fundamentales

Podemos comprobar la vigencia de los datos fundamentales con la opción `check`:

```
analyst check
```

Ésto nos mostrará aquellas acciones cuya **fecha fiscal del último informe anual** excede el año de antigüedad. 

#### Ejemplo
```
analyst check
```

![](https://github.com/PedroPareja/stock-analyst-docs/raw/main/Media/Images/Screens/check-example.png)

### Actualización de los Datos Fundamentales

Con `check` podremos comprobar si el siguiente informe anual pudiera estar ya disponible y si es así tendremos que [**importar dichos datos**](https://github.com/PedroPareja/stock-analyst-docs/wiki/Manual#datos-fundamentales---importaci%C3%B3n-desde-tikr).

Es importante destacar que una vez que actualicemos los datos fundamentales, añadiendo el año siguiente, se creará una nueva entidad de valoración que habrá que [**configurar de nuevo**](https://github.com/PedroPareja/stock-analyst-docs/wiki/Manual#par%C3%A1metros-de-valoraci%C3%B3n): es decir, tendremos que establecer de nuevo los múltiplos y comprobar cada uno de los parámetros.

## Exportación de los Datos Históricos de una Acción

Para exportar, en formato CSV, el historial de los precios y múltiplos de una acción utilizaremos el comando `history`:
```
analyst history <ticker> export <nombre-fichero>
```

Para la **apertura del fichero** en una hoja de cálculo compruebe las [indicaciones anteriormente mencionadas](https://github.com/PedroPareja/stock-analyst-docs/wiki/Manual#apertura-de-fichero-csv)

#### Ejemplo
```
analyst history GOOGL export GOOGL-history.csv
```
![](https://github.com/PedroPareja/stock-analyst-docs/raw/main/Media/Images/Screens/history-export-example.png)

#### Ejemplo de Resultado
![](https://github.com/PedroPareja/stock-analyst-docs/raw/main/Media/Images/Screens/SpreadSheet/csv-history-export.png)

### Generación de Gráfica de Múltiplos Históricos

Podemos utilizar los datos históricos exportados para generar una gráfica de los múltiplos históricos en la hoja de cálculo.
Los pantallazos de ejemplo son de **LibreOffice** pero la operación se puede realizar de forma similar en **MS Excel**.

- Seleccionamos las columnas de las fechas y las de los múltiplos que nos interesan y pulsamos el botón de generar gráfico:

![](https://github.com/PedroPareja/stock-analyst-docs/raw/main/Media/Images/Screens/SpreadSheet/csv-history-graphics-1.png)

- Seleccionamos el tipo de gráfico que nos interesa y confirmamos:

![](https://github.com/PedroPareja/stock-analyst-docs/raw/main/Media/Images/Screens/SpreadSheet/csv-history-graphics-2.png)

- Ajustamos el tamaño del gráfico a nuestro gusto:

![](https://github.com/PedroPareja/stock-analyst-docs/raw/main/Media/Images/Screens/SpreadSheet/csv-history-graphics-3.png)

