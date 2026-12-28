# Manual de usuario de CroquisCad

[Abrir CroquisCad](https://federicotoledo.github.io/CroquisCad/) · [Volver al repositorio](README.md)

> [!IMPORTANT]
> **Antes de construir, cada plano debe ser revisado y aprobado por un arquitecto o ingeniero matriculado** con incumbencia en la obra y en la jurisdicción correspondiente. Completar el rótulo no acredita una firma, un visado ni una aprobación municipal. Gestioná los permisos y las aprobaciones locales que correspondan.

CroquisCad permite calcar a mano sobre una imagen y obtener un plano editable. Vos decidís dónde están los muros, las aberturas, los muebles y los textos. Solo los elementos que dibujás o colocás pasan al plano exportado.

## Índice

- [Primer plano](#primer-plano)
- [Pantalla y navegación](#pantalla-y-navegación)
- [Calibración y unidades](#calibración-y-unidades)
- [Dibujo y precisión](#dibujo-y-precisión)
- [Objetos](#objetos)
- [Guardar y abrir proyectos](#guardar-y-abrir-proyectos)
- [Exportaciones](#exportaciones)
- [Lámina y DXF](#lámina-y-dxf)
- [Impresión y revisión](#impresión-y-revisión)
- [Problemas frecuentes](#problemas-frecuentes)

## Primer plano

1. Abrí la aplicación en un navegador de escritorio. Para trabajar localmente, descargá el repositorio, descomprimilo y abrí **index.html**.
2. Prepará una foto de frente, con el papel plano, buena luz y al menos una distancia real conocida. Dejá margen para las cotas. También podés usar un escaneo.
3. Pulsá **Abrir imagen**, elegí un PNG o JPEG y confirmá el reemplazo. Si tenías otro dibujo abierto, guardalo antes.
4. Con **Cota**, hacé clic en los dos extremos de un tramo conocido. Si mide 4 metros, ingresá **4**. Si mide 2 metros y 80 centímetros, ingresá **2,80**.
5. Comprobá otra distancia conocida en sentido perpendicular. Elegí **Muro** y marcá los extremos de cada pared. Dejá huecos para puertas y ventanas.
6. Elegí los objetos del catálogo, hacé clic para colocarlos y ajustá sus medidas. Usá **Texto** para los nombres de ambientes.
7. Desactivá **Croquis original** y ampliá las esquinas para revisar las uniones.
8. Pulsá **Guardar proyecto (.CQC)** y asigná un nombre como «Casa planta baja rev 01».
9. Usá **Descargar PNG** para obtener una imagen limpia o **Lámina y DXF** para preparar la hoja, imprimir o descargar el archivo CAD.

### Dibujar desde cero y expandir el lienzo

Sobre el fondo blanco, elegí **Expandir lienzo** junto a **Encuadrar**. Indicá cuánto espacio querés sumar a izquierda, derecha, arriba y abajo. Usá cero en los lados que quieras conservar. Revisá el tamaño resultante y pulsá **Expandir**. La vista se aleja para mostrar el lienzo completo.

Antes de calibrar, los márgenes se ingresan en píxeles. Marcá con **Cota** una referencia y asignale su longitud en metros. A partir de ahí los márgenes se ingresan en centímetros. Por ejemplo, para agregar 3 m a la derecha, ingresá 300 a la derecha y cero en los otros campos. La imagen y los trazos conservan sus posiciones relativas y la escala. Guardá el proyecto .CQC para recuperar los márgenes. El PNG incluye el lienzo ampliado y la lámina se ajusta al contenido dibujado.

## Pantalla y navegación

| Zona | Controles |
|---|---|
| Barra superior | Guardar proyecto, abrir proyecto, descargar PNG, preparar lámina y DXF. |
| Izquierda | Herramientas de dibujo, edición de objetos, deshacer y rehacer. |
| Centro | Abrir imagen, encuadrar, zoom y lienzo. |
| Derecha | Propiedades, precisión, catálogo, capas, calibración y vaciado. Desplazate dentro del panel para ver más controles. |
| Pie | Herramienta activa e indicación del próximo paso. |

### Mouse y teclado

| Acción | Cómo hacerla |
|---|---|
| Acercar o alejar | Rueda sobre el punto de interés. Los botones **+** y **−** cambian el zoom desde el centro. |
| Recuperar la vista completa | Pulsá **Encuadrar**. |
| Desplazar la vista | Arrastrá con el botón central. Con **Mover**, arrastrá sobre una zona libre. |
| Cancelar un tramo | Presioná **Esc** antes del segundo clic. Durante el arrastre de un objeto, Esc recupera su posición inicial. |
| Ajustar un objeto seleccionado | Flechas para mover 1 cm. Mayús + flechas para mover 10 cm. Salí antes de los campos numéricos. |

El zoom modifica la vista. La calibración define las medidas reales. La escala de la lámina define el tamaño impreso.

### Capas

- **Croquis original** muestra u oculta la imagen. Bajá **Opacidad** para distinguir los trazos y subila para leer anotaciones.
- **Dibujo** muestra u oculta los elementos calcados. Activala para usar el imán.
- Ocultar una capa conserva su contenido. Las exportaciones usan todos los trazos aunque la capa esté oculta. La fotografía queda fuera del PNG y del DXF.

## Calibración y unidades

Una imagen nueva empieza sin escala. Elegí una referencia larga y confiable, como el frente medido entre dos esquinas. Ampliá la vista antes de marcar los extremos.

| Dato | Unidad | Ejemplo |
|---|---|---|
| Primera cota o Calibrar distancia | Metros | 0,80 para 80 cm |
| Cotas del dibujo | Metros, dos decimales | 3.25 m |
| Ancho y largo de objetos | Centímetros | 80 × 80 para la representación en planta de una puerta de 80 cm |
| Calibración del panel | Milímetros por píxel | A 10 mm/píxel, 100 píxeles equivalen a 1 m |
| Modelo DXF | Milímetros | 4 m equivalen a 4000 unidades |
| Superficie del rótulo | Metros cuadrados | 72 para una superficie comprobada de 72 m² |

**Primera cota.** Marcá dos puntos distintos e ingresá una distancia positiva, con coma o punto decimal. La referencia queda dibujada. Si cancelás, volvé a marcar ambos puntos. Las cotas siguientes se calculan automáticamente.

**Calibrar distancia.** Usá este botón para definir o corregir la escala sin agregar una cota visible. Marcá dos puntos e ingresá la distancia en metros. Para medir una diagonal con Cota, desactivá Ortogonal.

**Control de precisión.** La calibración aplica un único factor a toda la imagen. No corrige la perspectiva de una foto oblicua ni las deformaciones del papel. Comprobá distancias alejadas entre sí en ambas direcciones. Si unas coinciden y otras difieren, revisá la foto y las medidas originales. Después de recalibrar, verificá los tamaños de los objetos ya insertados.

## Dibujo y precisión

| Herramienta | Uso |
|---|---|
| Mover | Arrastrá el fondo para desplazar la vista. Al tomar un objeto, se activa su edición. |
| Muro | Marcá inicio y fin para dibujar un trazo grueso. Dibujá cada tramo por separado. El grosor gráfico por sí solo no define el espesor constructivo. |
| Línea | Marcá dos puntos para crear un trazo fino. Sirve para divisiones, detalles y contornos. |
| Cota | Elegí el lado y marcá los dos extremos. El valor se calcula con la calibración. |
| Texto | Hacé clic en el centro del rótulo e ingresá el texto. Para corregirlo, borrá el texto y volvé a colocarlo. |
| Editar objeto | Seleccioná un símbolo para moverlo o cambiar sus propiedades. |
| Borrar | Hacé clic sobre el trazo, símbolo o texto que querés eliminar. Si hay superposiciones, se busca desde el último agregado. |

### Uniones y alineación

1. Activá **Imán** para atraer el cursor a extremos de muros y líneas, esquinas de objetos o puntos sobre segmentos. El indicador verde señala el ajuste.
2. Activá **Ortogonal** para limitar muros, líneas y cotas a la horizontal o vertical. Para una diagonal, desactivalo.
3. Acercá el cursor al extremo existente, comprobá el indicador y hacé clic. Marcá el segundo punto. Para una unión en T, terminá sobre el segmento transversal.
4. Si el imán toma el punto equivocado, ampliá la vista o desactivalo temporalmente. Comprobá la unión con el fondo oculto.

### Cotas

En **Lado de cota**, elegí **Arriba / izquierda** o **Abajo / derecha** antes de dibujar. Las cotas cortas mantienen el número centrado y desplazan las flechas hacia afuera. Si los valores se superponen, el mayor se desplaza hacia arriba o a la izquierda según la orientación. Dejá lugar para las etiquetas y revisá la vista previa. Para cambiar los extremos de una cota, borrala y volvé a medir.

### Deshacer, borrar y vaciar

**Deshacer** retira el último elemento agregado y **Rehacer** lo repone. El historial no registra todas las acciones de edición, como mover, cambiar medidas, borrar o recalibrar. Antes de cambios importantes guardá una copia del proyecto. **Vaciar dibujo** pide confirmación y elimina los trazos y el historial. Conserva la imagen de fondo y su calibración. Para cambiar la imagen, usá **Abrir imagen**.

## Objetos

Con la escala definida, elegí una miniatura y marcá el centro del objeto. Para volver a seleccionarlo, usá **Editar objeto**. Arrastrá desde donde lo agarraste o usá las flechas. Cambiá **Ancho** y **Largo** en centímetros y confirmá el valor saliendo del campo. El botón **90°** gira alrededor del centro e intercambia las dimensiones visibles. **Quitar** elimina el objeto seleccionado.

| Grupo | Objetos disponibles |
|---|---|
| Arquitectura | Puerta, puerta doble, ventana, columna y escalera. |
| Vehículos | Auto y moto. |
| Estar, comedor y trabajo | Mesa con sillas, mesa de pool, sofá, TV y PC. |
| Dormitorio | Cama de una plaza y cama de dos plazas. |
| Cocina y lavadero | Horno, bacha de cocina, heladera, lavarropas, mesada y alacena. |
| Baño | Inodoro, bidé, lavatorio, ducha, bañera y jacuzzi. |

Las medidas iniciales son orientativas. Contrastalas con las fichas del equipamiento real y agregá los espacios de circulación y uso.

- **Puertas.** Dibujá el muro en dos tramos para reservar el vano. Girá la puerta para alinearla. En la simple, **Cambiar bisagra** espeja la hoja. **Invertir apertura** cambia el lado de apertura en puertas simples y dobles. El arco representa el recorrido de la hoja.
- **Ventanas.** Reservá el hueco, ajustá ancho y profundidad y girá el símbolo según el muro.
- **Escaleras.** Editá la cantidad de escalones entre 1 y 100. La flecha indica la subida. Verificá por separado alturas, huellas, contrahuellas y descansos.
- **Mesa con sillas.** El conjunto inicial mide 250 × 180 cm e incluye una mesa de 160 × 90 cm y seis sillas. Al redimensionarlo cambia el conjunto completo.
- **Alacena.** La línea discontinua identifica el mueble superior. Podés colocar varios módulos sobre la mesada.

## Guardar y abrir proyectos

**Guardar proyecto (.CQC)** descarga un archivo editable al dispositivo. Escribí un nombre y confirmá. La aplicación agrega la extensión **.CQC**. Buscá el archivo en Descargas o en la carpeta elegida en el navegador.

El proyecto incluye la imagen incorporada, la calibración, los elementos, la opacidad, la vista, la visibilidad de capas y los datos de lámina ingresados. Si compartís el archivo, también compartís la imagen de fondo aunque esté oculta.

Para continuar, elegí **Abrir proyecto**, seleccioná el archivo y confirmá el reemplazo si hay un dibujo abierto. También se admiten proyectos anteriores **.croquiscad** y **.json** generados por la aplicación. Si un archivo antiguo tiene dos dibujos, **Aceptar** abre el calcado CAD y **Cancelar** abre el plano en imagen.

**Guardá antes de recargar o cerrar la pestaña.** El guardado es manual. Usá nombres como Vivienda_R01.CQC y Vivienda_R02.CQC para distinguir revisiones. Si completaste el rótulo después del último guardado, cerrá la vista previa y volvé a guardar el proyecto.

## Exportaciones

| Objetivo | Acción | Resultado |
|---|---|---|
| Continuar editando | Guardar proyecto | Archivo .CQC con imagen y elementos editables. |
| Compartir el dibujo limpio | Descargar PNG | Imagen de fondo blanco a triple resolución del original, sin foto ni rótulo de lámina. |
| Trabajar en CAD | Lámina y DXF → DXF | Dibujo vectorial, marco, referencias y rótulo en el espacio modelo. |
| Imprimir o crear un PDF | Lámina y DXF → Imprimir | Diálogo del navegador. Elegí la impresora o Guardar como PDF si está disponible. |

## Lámina y DXF

Necesitás una escala calibrada y al menos un elemento dibujado. Abrí **Lámina y DXF** y comprobá la vista previa cada vez que cambies el formato, la orientación o la escala.

### Hoja, giro y norte

- **A4 vertical** mide 210 × 297 mm. **A3 horizontal** mide 420 × 297 mm.
- **Giro del plano** permite 0°, 90°, 180°, 270° o Automático. El modo automático compara el espacio requerido en las dos orientaciones. El marco y el rótulo quedan fijos.
- **Norte** se expresa en grados horarios desde arriba de la imagen original. Usá 0° si el norte apunta arriba, 90° hacia la derecha, 180° abajo o 270° hacia la izquierda. Al girar la lámina, la flecha se ajusta sola. Verificá la orientación con una fuente confiable.
- Las **referencias** se generan a partir de los elementos representados. Revisá la simbología y completá las aclaraciones necesarias en Observaciones.

### Escala de impresión

Elegí **Automática** o una de las escalas 1:10, 1:20, 1:50, 1:100, **1:150**, 1:200, 1:500 y 1:1000. La automática elige la primera que permite alojar los trazos en el espacio disponible. Si el dibujo excede la hoja, probá girarlo, usar A3 o aumentar el denominador. Revisá también si quedó un trazo aislado lejos de la planta.

| Distancia real | A 1:50 | A 1:100 | A 1:150 | A 1:200 |
|---|---:|---:|---:|---:|
| 3 m | 60 mm | 30 mm | 20 mm | 15 mm |
| 6 m | 120 mm | 60 mm | 40 mm | 30 mm |

Para comprobar otra medida, dividí los milímetros reales por el denominador. Por ejemplo, 4500 mm a 1:150 deben ocupar 30 mm en el papel.

### Rótulo

| Datos | Qué ingresar |
|---|---|
| Proyecto, título y ubicación | Nombre de la obra, vista representada y dirección. |
| Titular y dibujó | Titular del proyecto y persona que preparó el dibujo. |
| Revisó, aprobó y matrícula | Datos reales de los profesionales que intervinieron. Dejá pendientes los que todavía no correspondan. |
| Fecha, código, revisión y hoja | Fecha de emisión, identificador, versión y posición dentro del juego de láminas. |
| Estado, superficie y observaciones | Etapa del trabajo, superficie verificada en m² y notas. La superficie se ingresa manualmente. |

Para imprimir o descargar el DXF se piden norte, fecha, proyecto, título, titular, dibujante, código y hoja. Si un texto excede el recuadro, abreviá el campo indicado y volvé a revisar la vista previa.

### Abrir el DXF en CAD

1. Pulsá **DXF** y abrí el archivo en tu programa CAD. Si consulta las unidades, elegí **milímetros**.
2. Usá la vista de extensión completa para localizar la lámina. El dibujo está a tamaño real 1:1 en el espacio modelo. El marco y el rótulo se dimensionan para la escala elegida.
3. Medí una distancia conocida. Un muro de 3 m debe medir 3000 mm en el modelo, incluso si el rótulo indica 1:150.
4. Revisá las capas, los textos y las líneas. Las cotas se exportan como líneas y texto. Si modificás un muro en CAD, actualizá también su cota. Los símbolos se componen de segmentos.
5. Para imprimir desde CAD, elegí los límites de la lámina, formato y orientación correspondientes. A 1:150, configurá 1 mm de papel por 150 unidades del modelo. Desactivá el ajuste automático a página.

## Impresión y revisión

En **Lámina y DXF**, elegí **Imprimir**. Seleccioná el mismo formato y orientación en el navegador, escala **100 %** o **tamaño real**, márgenes en cero si están disponibles y encabezados y pies del navegador desactivados. Al imprimir un PDF, mantené también el tamaño real en el lector.

Antes de entregar, comprobá con una regla un tramo conocido y la barra gráfica. Revisá que entren todas las cotas, que los textos no se pisen, que el norte sea correcto y que coincidan la revisión del rótulo y el archivo guardado.

> **Antes de construir, cada plano debe ser revisado y aprobado por un arquitecto o ingeniero matriculado.** El profesional debe comprobar las medidas en obra y evaluar la solución técnica y los requisitos locales. Una lámina impresa o un DXF generado por CroquisCad no acredita por sí mismo esa aprobación.

## Problemas frecuentes

| Problema | Cómo resolverlo |
|---|---|
| La primera cota pregunta cuánto mide | Ingresá la distancia real en metros. Para calibrar sin dibujar una cota, usá Calibrar distancia. |
| Todas las medidas salen 100 veces mayores | Revisá si ingresaste centímetros en el campo de metros. Recalibrá con una distancia comprobada. |
| La línea se engancha en otro punto | Ampliá con la rueda y desactivá Imán para ese tramo. Para líneas inclinadas, desactivá también Ortogonal. |
| Se mueve el mueble en vez del plano | Arrastrá con el botón central o elegí Mover y tomá un espacio libre. |
| El plano desapareció de la vista | Pulsá Encuadrar y revisá Dibujo, Croquis original y Opacidad. |
| La foto no aparece en el PNG | El PNG contiene el dibujo limpio. Guardá un .CQC para conservar también la foto. |
| La escala elegida no entra | Probá giro automático, A3 o una reducción mayor. Revisá objetos fuera del perímetro. |
| Falta una herramienta nueva en la web | Guardá primero el proyecto y recargá con Ctrl + F5 en Windows. |
| El proyecto no abre | Verificá que el archivo sea un proyecto de CroquisCad. Para una foto usá Abrir imagen. Si la descarga quedó incompleta, recuperá la revisión anterior. |

