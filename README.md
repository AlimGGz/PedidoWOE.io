# Pedidos WOE · v15.8.0 — Compatible con todas las tiendas y almacenes

Aplicación estática para **GitHub Pages**, sin servidor. El navegador procesa localmente los archivos; no envía pedidos al sistema WOE oficial.

## Configurar la ubicación

1. Abre **Espacio de trabajo → Ubicación**. Hay tres identificadores diferentes: **Código de tienda/sucursal** (por ejemplo, 2886), **Almacén físico** (por ejemplo, B009) e **ID de tienda del Motor 01/02** (que puede ser distinto). No son intercambiables.
2. Si cargas `ReporteInventario_NP....xls`, la aplicación toma el almacén y centro que realmente están escritos en sus datos, además del identificador de sucursal sugerido por el nombre del reporte. Si cargas un formato sin almacén, especifica el correcto en **Ubicación**.
3. En **Análisis Coste Producto**, la hoja oculta `Datos` contiene el campo `Almacen`: si solo contiene un almacén, se reconoce automáticamente. El uso ideal procede de `U. Ideal` (columna G) como respaldo cuando `Uso Ideal` (columna W) está vacío. El `Uso Real` de la columna X no se inventa cuando faltan datos.
4. En los motores, se aplica únicamente el **ID de tienda** seleccionado. El Motor 02 puede contener datos de varias tiendas: la aplicación pide elegir una cuando todavía no se conoce el ID, excluyendo los demás registros. El Motor 01 puede cargarse antes o después del Motor 02.
5. Los traspasos `Confirmado` aplican solo si su almacén de origen o destino es el almacén activo. Un archivo de compras o mermas con código de tienda en su nombre se valida frente a la sucursal activa cuando puede identificarse.
6. Si vas a utilizar otra tienda con inventario distinto, pulsa **Comenzar en otra tienda / almacén** desde Ubicación. Esta acción limpia la sesión actual: guarda antes cualquier respaldo privado que necesites. Al reemplazar un inventario de otro almacén, la herramienta también impide mezclar motores y movimientos anteriores.

## Archivo nuevo 2886 y archivo anterior 2893

- `AnalisisCosteProducto_MX_2886 (1).xls`: almacén B009, 366 SAP, del 08/11/2026 al 06/12/2026.
- `AnalisisCosteProducto_MX_2893 (1)(1).xls`: almacén B016, 340 SAP, de noviembre de 2026.

El sistema selecciona su almacén físico y calcula los promedios por SAP en el periodo seleccionado. Un inventario de B016 no se mezcla silenciosamente con los consumos de B009. Si el inventario no incluye su almacén, verifica explícitamente la ubicación antes de generar el pedido.

## Uso de la aplicación

Carga inventario PDF/XLS/XLSX/XLSM/CSV; después usa el Motor 01 (transacciones o captura manual) y elige explícitamente la fuente de uso diario: Motor 02, Análisis Coste Producto o Usos promedio manuales (Excel por SAP). Configura días de operación, entregas, seguridad, ajustes y filtros. Los recibidos, tránsitos, traspasos y mermas son opcionales; se aplican según sus fechas. Las columnas del pedido muestran unidades para revisar conversiones y múltiplos antes de enviarlo oficialmente.

El formato de **Usos promedio manuales** se genera desde **Espacio de trabajo → Fuentes de consumo → Descargar formato de usos promedio manuales con mis SAP**, una vez cargado el inventario. Contiene SAP, producto y unidad base; la columna Uso diario queda vacía para capturarse. En la misma sección se sube el Excel lleno con **Cargar usos promedio manuales**. Si seleccionas esa fuente sin archivo, se muestra una advertencia y no se utiliza silenciosamente el Motor 02. No publiques el Excel con inventario o usos privados en repositorios públicos.

## Publicación

Publica `index.html` en la raíz de GitHub Pages. `JSZip-LICENSE.md` contiene la licencia del lector de Excel integrado. `Guia_Pedidos_WOE_v15_8.html` es una guía legible independiente. Los motores pueden permanecer publicados con las rutas configuradas desde Ayuda; nunca publiques inventarios reales ni datos sensibles en un repositorio público.

Si reemplazas la versión anterior, presiona Ctrl + F5 después de que GitHub Pages publique el cambio. Realiza un pedido de prueba antes de utilizar recomendaciones operativas.


## Cálculo manual verificable (v15.7.0)

En la columna «Pedir / Sobra · Unidad»:
- **Rojo · PEDIR:** cantidad de compra necesaria, redondeada al múltiplo permitido; revisa el registro antes de enviarlo.
- **Verde · SOBRA:** stock esperado después de cubrir la demanda hasta la siguiente entrega y los días de seguridad; **no es cantidad de compra**.
- «Al recibir» significa el saldo proyectado a la **primera entrega seleccionada**, no a la siguiente entrega.
- «Uso/día ajustado · promedio» es el consumo total previsto desde la **fecha del stock** hasta la **siguiente recepción**, dividido entre esos días naturales. Incluye la variación global, los factores de transacciones (cuando están activados) y los días cerrados.

Al dar doble clic en el nombre de un artículo, aparece primero el **desglose verificable** con cada fecha, movimientos y saldos; se pueden desplegar todos los días del horizonte.

**Ejemplo de comprobación con consumo uniforme:** stock 21 PZA, recibidos después del conteo 28 PZA, consumo efectivo 5.186 PZA/día, periodo del 6 al 15 de diciembre de 2026 (9 días) y seguridad de 1.5 días. Stock remanente sin pedido y sin seguridad: `21 + 28 − 9 × 5.186 = 2.326 PZA`. Seguridad: `1.5 × 5.186 = 7.779 PZA`. Faltante: `7.779 − 2.326 = 5.453 PZA`. Pedido: **6 PZA** (si el múltiplo es 1 PZA).

Cuando se aplica el patrón semanal, no multipliques un promedio de otro intervalo: suma el consumo **día por día** del desglose. Los días de seguridad fraccionarios usan la fracción del consumo de la fecha correspondiente. Los recibidos y tránsitos deben relacionarse con las fechas de llegada y de conteo para no duplicar stock.

El libro exportado incluye una hoja «Resumen Todos» con consumo promedio ajustado, saldo al recibir, sobrante y saldo después de seguridad para revisión independiente.


## Novedades v15.7.0

### Validación obligatoria de pedidos en tránsito

1. Abre **Espacio de trabajo → En tránsito** y carga un PDF de proveedor.
2. Se extrae el **SAP del campo NºMaterial Cliente**. La primera columna, NºMaterial, es únicamente el código del proveedor y no debe utilizarse para asociar inventario.
3. Se muestra una tabla preliminar con artículo, SAP, cantidad original, unidad, múltiplo de compra y equivalencia en piezas. El PDF todavía **no se suma a tránsito** en esta fase.
4. Valida cada presentación: por ejemplo, `155919 / C500P / 1 CAJ` equivale a **500 PZA**. Cuando la presentación no sea inequívoca, el múltiplo queda vacío y no se puede confirmar hasta capturarlo. Un SAP que aún no esté en inventario se conserva identificado, sin simular que tiene stock.
5. Confirma o modifica la fecha **prevista** del pedido y pulsa **Validar y agregar al tránsito**. Repetir un PDF con el mismo número de pedido pide aprobación para reemplazarlo, sin sumar dos veces la misma orden.
6. Para convertir tránsito en recibido, utiliza **Recibido**, introduce la fecha real y confirma la entrada. No confundas la fecha prevista del PDF con la recepción efectiva.

### Limpieza independiente y mensajes visibles

Cada apartado tiene controles de eliminación propios en la esquina inferior derecha, de color rojo y previa confirmación. La sección **Limpiar datos** conserva únicamente **Borrar absolutamente todo**. Las notificaciones se presentan dentro de **Espacio de trabajo** cuando el menú está abierto para evitar el desenfoque causado por el fondo de la ventana.

### Exportar usos ideales

La parte superior de la página incluye **Usos diarios Excel** y **Usos diarios PDF**. El reporte tiene exclusivamente cuatro columnas: **SAP, Nombre Artículo, Uso Diario, Unidad de medida**. Si se selecciona **Análisis Coste Producto**, la fuente es el ideal de ese reporte dentro del periodo seleccionado (no el mayor real/ideal). Con Motores se utiliza el uso ideal que produce Motor 02, sin aplicar la variación global ni el patrón de transacciones al reporte de ideal puro. Los artículos sin dato verificable quedan en blanco. Para exportaciones útiles, carga antes la fuente de consumo correspondiente.

Ninguna orden de proveedor ni inventario operativo debe publicarse en GitHub. La importación y la generación de archivos permanecen locales al navegador.


## Corrección v15.7.1: Recibidos posteriores al conteo, por SAP

Una recepción que se realizó **antes** del conteo o **en la misma fecha** no se suma otra vez al inventario inicial. Solo se suma si su fecha de entrada es **posterior a la fecha del último conteo del mismo SAP** y **no excede la fecha actual** configurada.

- Stock del SAP contado el **10/12/2026**, recepción el **08/12/2026**: se conserva como historial, sin sumarla.
- Stock contado el **10/12/2026**, recepción el **10/12/2026**: se excluye por precaución, porque sin hora no sabemos si llegó antes o después del conteo.
- Stock contado el **10/12/2026**, recepción el **11/12/2026**: se suma al inventario cuando la fecha actual es 11/12 o posterior.
- Si el SAP procede de un **conteo diario posterior**, prevalece la fecha específica de ese artículo, no la fecha general del inventario.

La sección **Espacio de trabajo → Artículos ya recibidos** distingue los movimientos *Sumado al stock*, *Ya incluido en el conteo* y *Recepción posterior a fecha actual*. La hoja **Recibidos** del Excel exportado incluye **Fecha del conteo para este SAP**, **Se suma a stock** y **Motivo**, usando la misma regla que el cálculo. Al cambiar la fecha de stock de un artículo, se vuelve a calcular su pedido y se invalida la revisión visual anterior.

Los registros históricos pueden conservarse para auditoría, pero **no generan un aumento de stock**. La aplicación no debe utilizarse para comprobar horarios de recepción que no están documentados.

### Pruebas de regresión

Probados los seis escenarios de fecha de stock/recepción y el cálculo del stock proyectado, incluida la prueba en interfaz y la exportación XLSX. Las recepciones ya registradas en el navegador se clasifican automáticamente al instalar esta versión; no necesitas borrarlas ni volver a cargarlas.


## Actualización v15.8.0 — Fuentes de consumo y limpieza por sección

1. **Inventario y motores:** dentro de su sección, abajo a la derecha están **Borrar motores 01 y 02** y **Borrar información del inventario inicial**. Son dos funciones distintas.
2. **Fuentes de consumo:** puedes elegir de la lista **Motor 02**, **Análisis Coste Producto** o **Usos promedio manuales**. Si eliges la tercera sin cargar archivo, la aplicación muestra aviso y las instrucciones para generar y subirlo.
3. Los botones **Cargar usos promedio manuales** y **Descargar formato de usos promedio manuales con mis SAP** aparecen juntos en Fuentes de consumo. La plantilla es dinámica y requiere cargar stock. Al subir el Excel, las cantidades se relacionan por SAP y unidad base.
4. Los borrados específicos **Borrar usos promedio manuales**, **Borrar Análisis Coste Producto** y **Borrar todos los usos diarios** están al final de Fuentes de consumo. El último es intencionalmente un borrado global de consumo; los primeros dos son selectivos.
5. **En tránsito**, **Ya recibidos**, **Traspasos** y **Mermas** tienen un único botón rojo de borrado, abajo a la derecha de su sección.
6. **Limpiar datos** contiene únicamente **Borrar absolutamente todo**, con confirmación. No hay otro botón con la misma acción.

Se conservan los controles de fechas, conversión, proveedor, inventario, movimientos y la exportación XLSX/PDF. La identificación de ubicación y las reglas de no duplicación del stock siguen vigentes.
