
## Introducción

Stock Analyst le permitirá gestionar los datos de valoración de las acciones que usted elija y ordenar dichas acciones en función de su CAGR a 3 años

## Requisitos del Sistema

El sistema debe tener instalado **.Net 6.0** para **aplicaciones de escritorio windows x64** (.NET Desktop Runtime).

Puedes descargarlo aquí: https://dotnet.microsoft.com/en-us/download/dotnet/6.0

Asegúrate de seleccionar el enlace correspondiente a **.NET Desktop Runtime - x64**

## Cómo Añadir una Nueva Acción

Los pasos para añadir una acción nueva al sistema son los siguientes:
* [Buscar el ticker](https://github.com/PedroPareja/stock-analyst-docs/wiki/Manual#busqueda-del-ticker-de-una-acci%C3%B3n)
* Obtener los datos históricos fundamentales de la compañía:
  * Income Statement
  * Balance Sheet
  * Cash Flow Statement
* Establecer los parámetros de valoración:
  * Establecer los beneficios estimados para el primer año (Opcional)
  * Revisar la tasa de crecimiento generada automáticamente
  * Múltiplo PER
  * Múltiplo P / FCF
  * Múltiplo EV / EBITDA
  * Múltiplo EV / EBIT
* Repasar los demás parámetros de valoración generados automáticamente

## Búsqueda del Ticker de una Acción

Es importante que el ticker de las acciones que queremos procesar sea el correcto y coincida con el adoptado por Yahoo Finance, ya que la aplicación se conectará a este sistema para recoger el precio actual y los precios históricos de la acción. Esto es especialmente relevante para las acciones de fuera de EEUU, ya que distintos proveedores de datos asignan distintos sufijos en función del mercado a estos tickers; es decir, para el caso de las acciones que no son de EEUU el ticker que encontraremos en TIKR y en Yahoo Finance será distinto.

La aplicación contiene en comando `search` para ayudarnos a seleccionar el ticker correcto:
```
analyst search <término-a-buscar>
```

### Ejemplo
```
analyst search "Storskogen Group"
```
![](https://github.com/PedroPareja/stock-analyst-docs/raw/main/Media/Images/Screens/search-example.png)

## Actualización de los Precios de las Acciones

Para actualizar los precios de las acciones utilizaremos el comando `update`:
```
analyst update
```

### Ejemplo
```
analyst update
```
![](https://github.com/PedroPareja/stock-analyst-docs/raw/main/Media/Images/Screens/update-example.png)
