# Pedidos WOE · versión 11.0.0

## Nuevo formato admitido: Conteo Diario de Alimentos (PDF)

La sección **Inventario / Stock inicial** ahora permite cargar el archivo exportado por la herramienta de Conteo Diario de Alimentos. Sigue admitiendo los formatos anteriores: PDF de inventario contado, PDF #GAS / CONTEO APP, Excel consolidado `.xlsx` y reporte de inventario `.xls`.

### Datos interpretados

- **SAP:** identificador único para agrupar y relacionar artículos con motores, recepción, tránsito y proveedor.
- **PRODUCTO** y **FAMILIA:** se conservan en el catálogo.
- **PIEZAS:** existencia contada; se aceptan expresamente las filas con cero. `0 REB` y `0 PQT` se interpretan como cero.
- **CADUCIDAD:** una misma clave SAP puede aparecer en varias filas. Las piezas de cada fecha se **suman por SAP**. Se guarda el desglose por caducidad como referencia, pero la tabla de pedido muestra el stock total en piezas.
- **CANT. UNID.:** corresponde a una medida complementaria en kg/litros; nunca se suma automáticamente a piezas. Si llegara a ser positiva y se requiriera una conversión, el lector rechazará el documento para evitar un stock incorrecto.
- **Fecha de stock:** se toma de `Reporte generado` (o, como alternativa, `Inicio del conteo`), **no del nombre del archivo**, ni de los vencimientos.

### Importación parcial, sin borrar el resto del inventario

A diferencia del inventario general, el Conteo Diario de Alimentos es **parcial**: actualiza solo los códigos SAP incluidos, agrega los SAP nuevos y deja intactos los artículos ausentes. No suma el conteo nuevo a una cantidad vieja del mismo artículo; la **sustituye**. Si un artículo trae cero, su stock queda en cero. Los cambios manuales previos de stock se borran solamente para los SAP actualizados, mientras que las asociaciones al motor y los usos manuales permanecen.

Cada artículo actualizado guarda su **propia fecha de stock**, que se emplea para proyectar consumo, transferencias, entradas y tránsito en ese SAP. Los demás artículos continúan con su fecha del inventario general. Un conteo diario más antiguo no reemplaza uno posterior para el mismo SAP.

Cuando se carga más tarde un **inventario general**, ese archivo completo sustituye el catálogo y el stock, y se limpian las fechas individuales del conteo diario anterior.

### Pruebas realizadas con el archivo entregado

- Archivo: `Conteo_Diario_Alimentos_2026-11-28_03-43.pdf`
- Fecha extraída del reporte: **27/11/2026**.
- **99 filas** leídas y validadas contra el encabezado; **81 SAP distintos**.
- Ejemplos: SAP **149300**, pastel de chocolate = **6 piezas** (3 + 3); SAP **149557**, cake pop chocolate = **23 piezas** (2 + 21); SAP **149385**, supremas de toronja = **9 piezas** (sumadas en seis caducidades); SAP **149736**, croissant = **29 piezas** (11 + 18).
- Integración con inventario general de 253 artículos: 67 actualizados, 14 añadidos y **267 SAP finales**, sin borrar artículos de otras familias.
- Reimportar el mismo PDF **no duplica** cantidades. Las pruebas de regresión de lectura de PDF clásico (253 SAP) y PDF #GAS (256 SAP) fueron correctas.

### Uso

1. Abre Pedidos WOE, apartado **Inventario / Stock inicial**.
2. Selecciona el PDF de Conteo Diario de Alimentos; la aplicación identificará el formato automáticamente.
3. Verifica en la parte superior la fecha y el número de SAP actualizados.
4. En **Propuesta de pedido**, consulta los artículos del proveedor correspondiente.
5. Cuando corresponda, carga los motores y revisa manualmente las cantidades antes de enviar el pedido.

### Precauciones

El conteo es una **fotografía histórica**. La aplicación proyecta consumo desde su fecha, pero **no elimina automáticamente productos vencidos** ni predice la merma por caducidad. Los artículos caducados, ya utilizados o mermados deben ajustarse de acuerdo con la operación real antes de enviar el pedido.

Las recomendaciones no sustituyen los registros oficiales de WOE ni la verificación física de existencias.

## Instalar en GitHub Pages

Sustituye el `index.html` de la versión anterior por el de esta carpeta. Actualiza con **Ctrl + F5** tras la publicación. No publiques datos privados (inventarios, motores, archivos de compras) en el repositorio. Todos los archivos se procesan localmente en el navegador. Se incluye la licencia de la biblioteca Excel integrada en `JSZip-LICENSE.md`.
