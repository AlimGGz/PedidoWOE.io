# Pedidos WOE · versión 10.0.0

Aplicación local de un solo archivo `index.html`, lista para publicarse en GitHub Pages. Mantiene el lector de inventarios PDF/XLS/XLSX, los tres motores, uso alterno, artículos recibidos, pedidos en tránsito, proveedores y exportación a Excel.

## Novedades

### 1. Traspasos de materiales · opcional

1. Carga primero **Inventario / Stock inicial** y comprueba **Fecha del stock inicial**.
2. Abre **Traspasos entre almacenes**, verifica el almacén propio (por defecto `B016`) y carga `Traspasos_Materiales_B016.xlsm` o un `.xlsx` con las mismas columnas.
3. El lector utiliza solamente la hoja `Datos`, con las columnas `Operacion`, `almacen_orig`, `almacen_dest`, `codigo`, `material`, `estado`, `cantidad`, `fecha` y `UMB`.
4. **Solo estado Confirmado**. El reporte de ejemplo contiene **31 entradas y 4 salidas confirmadas** para B016. Las **3 salidas Enviado** se excluyen.
5. Si B016 es **destino**, la cantidad convertida a piezas **se suma**; si B016 es **origen**, **se resta**. Se aplica únicamente cuando la fecha del movimiento es posterior a la fecha del conteo y no posterior a la fecha actual configurada.
6. Un traspaso anterior o igual al conteo NO vuelve a sumarse, porque ya debería incluirse en el stock registrado. Cargar exactamente el mismo reporte dos veces reemplaza su copia anterior, no duplica los traspasos.
7. Las unidades `PZA`, `UND` y equivalentes se aplican directamente. En `L`, `KG` o unidades de masa/volumen se busca el contenido por envase en el nombre del producto. Si falta la equivalencia, se deja pendiente de validación y no se suma o resta un número supuesto de piezas. Un resultado fraccionario se aplica **pero se marca para revisión** antes de utilizar el pedido final.
8. La lista permite retirar renglones por separado, o borrar todos los traspasos sin eliminar los motores ni los demás archivos.

### 2. Editar haciendo doble clic

En la **Propuesta de pedido**, haz doble clic sobre:
- **Tipo de uso:** abre la edición del artículo para confirmar su vínculo con Motor 02 o capturar uso manual.
- **Stock inicial:** edita la cantidad directamente en la celda, guarda con Enter o cancela con Esc.
- **Recibidos / traspasos:** permite registrar una corrección fechada en piezas positivas o negativas para las recepciones; se conserva el registro original.
- **En tránsito:** abre captura rápida para agregar una cantidad en piezas y su fecha prevista.
- **Al recibir:** permite aplicar una corrección manual al saldo proyectado; no reemplaza el inventario físico y debe revisarse al actualizar los motores o el stock.
- **Uso/día ajustado:** edita la **base diaria**, antes de la variación global, y recalcula la cifra mostrada.

No se permite la edición directa de **SAP, Artículo, Cobertura, Pedir, Estado o Revisión**. La última se sigue confirmando con el botón Revisar/Revisado.

### 3. Filtros de familia

La opción **Seleccionar todas las familias** marca todas. Se pueden desmarcar las que se desea excluir. Si se desmarcan todas, no aparece ningún artículo hasta volver a marcar una o seleccionar todas. Al cambiar de proveedor, se restablece el filtro de familias para mostrar sus artículos correspondientes.

### 4. Días de seguridad decimales

Se usa un deslizador de **0 a 5 días**, en incrementos de 0.05. También se puede introducir directamente un valor numérico, como **0.50, 0.75, 1.20, 1.60 o 1.75**.

La parte entera se calcula como días completos de demanda; la fracción se calcula como la parte proporcional del siguiente día. Por ejemplo, a **4.8 piezas por día**, **1.75 días** son **8.4 piezas de demanda de seguridad** antes del redondeo del pedido. Si se activa el patrón semanal del Motor 01, cada día se pondera con su factor correspondiente, incluida la fracción del último día.

## Principio del cálculo

El inventario inicial es la fotografía a fecha del conteo. Para proyectar el saldo se descuenta el consumo por cada fecha posterior y se suman o restan recepciones, pedidos en tránsito aplicables y traspasos confirmados por fechas. El pedido cubre la demanda hasta la siguiente recepción más el stock de seguridad decimal, considerando mercancía en tránsito solo a partir de su entrega programada. Toda diferencia de unidades sin equivalencia se señala para validación.

**Atención:** el control no puede inferir si un traspaso posterior al conteo quedó incorporado manualmente en otro ajuste del stock. Confirma que no se haya registrado dos veces. Las correcciones de stock proyectado y entradas recibidas conservan una traza manual, pero requieren revisión operativa antes de enviar un pedido real.

## Publicación

Sube únicamente `index.html` a la raíz del repositorio público de GitHub Pages. No publiques reportes de inventario, pedidos, motores, transferencias ni respaldos privados. El lector de Excel y las demás dependencias necesarias están embebidas en `index.html` para funcionar sin CDN. Conserva `JSZip-LICENSE.md` en el paquete de distribución.
