# Pedidos WOE — versión 14.0.0

Aplicación estática para GitHub Pages. Lee los archivos localmente, sin enviar inventarios, movimientos ni ventas a un servidor. Para publicarla, sube `index.html` a tu repositorio; no subas los reportes privados. `JSZip-LICENSE.md` documenta la biblioteca integrada.

## Cambios de la versión 14

1. Se eliminó por completo la barra lateral izquierda. La administración de archivos sigue en **Espacio de trabajo**, en la esquina superior derecha.
2. La tabla de **Propuesta de pedido** deja de mostrar **Estado** y **Editar**. El botón **Revisar / Revisado** se conserva. Haz **doble clic en el nombre del artículo** para abrir el mismo editor completo que antes tenía el botón Editar. El doble clic en otras celdas editables conserva su funcionamiento.
3. Se quitó el filtro de estado. Continúan búsqueda, selección múltiple de familias, proveedor y ordenamiento.
4. Se quitaron los indicadores **Listos para pedido** y **Con revisión pendiente** del encabezado. Se muestran solamente cantidad de artículos y artículos con pedido sugerido.
5. **Motor 03 ya no se solicita ni aparece en el espacio de trabajo**. Sus datos de ventas por producto no intervienen en el cálculo de cantidades a pedir en esta versión. El Motor 01 (transacciones) y el Motor 02 (consumos) sí se utilizan; también sigue disponible Análisis Coste Producto como fuente alternativa de consumo.
6. Se añadió **Transacciones esperadas · Captura opcional** encima del histograma. Puedes escribir un número entero ≥ 0 para cada día (lunes–domingo). Un campo en blanco utiliza el Motor 01, si hay suficientes observaciones; el valor manual reemplaza exclusivamente ese día de la semana. Un valor manual se aplica a *todas* las fechas de ese día de la semana durante el horizonte proyectado, no a una fecha aislada.
7. El calendario incluye **Días en que la tienda opera**. Cerrar un día obliga a que el consumo estimado de ese día sea cero. Puedes modificar las selecciones cuando cambie la operación de la tienda. Debe quedar al menos un día abierto.
8. El Excel exportado incorpora el origen de la transacción por día (manual / motor / cerrado), factor y días de operación.

## Importación y flujo de uso

1. **Inventario/stock**: sube uno de los PDF o Excel de inventario compatibles desde Espacio de trabajo. Comprueba SAP, unidades y fecha del conteo.
2. **Motor 01** (si lo tienes): proporciona transacciones históricas por día. Si no lo tienes, puedes introducir transacciones manuales en los siete campos. Para aplicar la estacionalidad sin Motor 01, completa todos los días en que la tienda opera.
3. **Motor 02 o Análisis Coste Producto**: elige la fuente del consumo de artículos. La captura manual de uso por SAP y el archivo de usos alternos siguen disponibles. Las transacciones —manuales o del Motor 01— ajustan la distribución semanal sin reemplazar el consumo unitario de artículos.
4. Selecciona proveedor, días de recepción, fecha actual, fecha de entrega y días de seguridad. Marca los días en los que la tienda abre. Revisa tránsitos, recibidos, traspasos y mermas con sus fechas.
5. En la propuesta, haz doble clic en **Artículo** para editar. Revisa las unidades junto a **Pedir** y usa la confirmación visual del botón Revisado.
6. Exporta el Excel final y valida las cantidades contra presentación de compra y capacidad de almacenamiento antes de cargarlo al sistema oficial WOE.

## Cómo funcionan las transacciones y los días cerrados

- Se calcula el promedio de transacciones del Motor 01 para cada día de la semana con hasta ocho semanas de datos. Los valores manuales reemplazan el promedio del día indicado.
- Los factores se calculan dividiendo las transacciones estimadas de cada **día abierto** entre el promedio de transacciones de los días abiertos. Se exige información suficiente en cada día abierto (al menos dos observaciones históricas o un valor manual); de lo contrario, se omite la ponderación y se usa demanda diaria base en los días abiertos.
- Si un día está cerrado, su proyección es cero independientemente de los datos históricos o manuales. Una captura manual para un día cerrado queda guardada, pero no se aplica hasta volver a abrirlo.
- El **Motor 02** genera consumo medio en días naturales: al cerrar días, se redistribuye esa demanda calendario entre los días abiertos (factor 7 ÷ número de días abiertos) para no recortar artificialmente el volumen semanal. Las capturas de consumo manual, el Excel alterno y Análisis Coste Producto se consideran usos por día operativo, sin esa redistribución adicional. Esta distinción debe revisarse con la definición real de cada fuente de consumo.
- El porcentaje global de demanda es independiente y se aplica una sola vez. El stock de seguridad es de 0 a 5 días con decimales y respeta el patrón diario de consumo.
- **Ejemplo ilustrativo**: con tienda abierta de lunes a viernes y motor de consumo que promedia 20 piezas por semana, su promedio calendario es 20/7 = 2.857 piezas/día. Al seleccionar 5 días operativos, la demanda pronosticada vuelve a 4 piezas por día abierto, 0 los días cerrados y 20 piezas en la semana.

## Límites y controles

- Las transacciones son tickets, no clientes únicos ni unidades vendidas. Un aumento del 20% en tickets no implica necesariamente un 20% más de consumo de cada SKU; valida los resultados durante campañas y cambios de mix.
- Las entradas recibidas, traspasos y mermas se aplican respetando fechas posteriores al conteo. La mercancía en tránsito requiere fecha y se aplica solamente en el horizonte que corresponde.
- Los artículos con mezclas de kilogramos/litros/piezas o con equivalencia ambigua requieren revisión manual antes de confirmar un pedido.
- Las entradas manuales de transacciones se repiten por día de semana. Un evento excepcional de un solo miércoles todavía no cuenta con un selector de **fecha específica**; esa función es una mejora posterior recomendada.
- Las cantidades de compra y el múltiplo de pedido pueden diferir de la unidad del inventario: comprueba la conversión antes de pedir.
- Los datos se almacenan localmente en el navegador; utiliza respaldos privados antes de borrar información o de cambiar de navegador/dispositivo.

## Pruebas locales realizadas

- La aplicación inició en Chromium sin errores de JavaScript.
- Se importó un PDF real de inventario de 253 artículos y otro de 146 artículos; la tabla mostró los códigos esperados.
- Se importó Motor 01 `.xlsm`, se sustituyó manualmente el valor de martes y el histograma recalculó los factores de la semana; al cerrar domingo, el consumo y el factor del día pasaron a cero.
- Con Motor 01 ausente, siete valores de transacciones manuales habilitaron la estacionalidad semanal. Con capturas parciales no se aplicó una ponderación no sustentada.
- Se verificó la apertura del editor completo al hacer doble clic en el artículo.
- Se generó el archivo Excel con el detalle de transacciones por día.
- Con Motor 02 de prueba que sumaba 20 piezas por semana y tienda abierta de lunes a viernes, la proyección mantuvo el total de 20 piezas, sin subestimar por los días cerrados.

**No se ha validado el despliegue en tu repositorio de GitHub Pages ni se ha integrado con el sistema oficial de pedidos WOE.**
