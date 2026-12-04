# Pedidos WOE · v13.0.0

Aplicación estática preparada para GitHub Pages. Toda la lectura de archivos se realiza en el navegador, sin enviarlos a un servidor.

## Cambios en esta versión

### 1. Espacio de trabajo emergente

La cabecera superior y el menú lateral incluyen **Espacio de trabajo**. Al abrirlo se muestran estas pestañas:

- Inventario y motores
- Fuentes de consumo (Motor 02, usos alternos, Análisis Coste Producto)
- En tránsito
- Ya recibidos
- Traspasos
- Mermas (nuevo)
- Limpiar datos

El calendario, el histograma de transacciones y la propuesta de pedido permanecen en la página principal. Para cerrar el menú, pulsa la X o Esc.

### 2. Importar merma diaria (.xls)

En **Espacio de trabajo → Mermas**, carga `Mermas_2893.xls`. Se lee la hoja **Datos**, no la hoja Pivot Table. Las columnas obligatorias son:

| Campo | Uso |
|---|---|
| fecha | Fecha efectiva de la merma |
| codmaterial | SAP, relación exacta con el stock |
| Material | Descripción de producto |
| cantidad | Cantidad mermada |
| UMB | Unidad reportada: PZA, UND, KG, etc. |

- Las mermas se aplican por **SAP y fecha**.
- Solo se descuentan eventos con `fecha_merma > fecha_stock_del_SAP` y `fecha_merma <= fecha_actual_del_pedido`.
- Si el stock es un conteo realizado después de la merma, esta **no se vuelve a restar**.
- Si conteo y merma ocurren el mismo día, por seguridad la merma **no se descuenta automáticamente**, porque el reporte solo trae fecha, sin hora, y no puede saberse si ya está incluida en el conteo.
- La aplicación NO inventa mermas futuras ni altera el promedio diario de consumo. El archivo documenta movimientos reales pasados.
- Los importes de coste y moneda son informativos; no afectan cantidades.
- El mismo archivo vuelto a cargar **reemplaza** su importación anterior; no duplica cantidades.
- Se pueden quitar renglones individuales o borrar todos los documentos de merma. El borrado general también está disponible en **Limpiar datos**.
- Unidades `PZA` y `UND` se tratan como una unidad individual. Para `KG`/`L`, se utiliza la presentación escrita en la descripción cuando es inequívoca; las equivalencias fraccionarias y las conversiones no identificadas se señalan para revisión.

### 3. Efecto de la merma en los pedidos

La propuesta calcula las existencias desde la fecha del conteo, ajustando consumos, entradas recibidas, tránsito, traspasos confirmados y ahora mermas registradas.

**Merma aplicada:** se resta de la existencia proyectada a la fecha de recepción del pedido. Al cambiar la fecha actual, el inventario o la fuente de merma, la propuesta se recalcula y la marca de revisión anterior se invalida.

La tabla de Pedido WOE incluye una columna **MERMA (−)**, ordenable. Haz doble clic para abrir las mermas en el menú emergente y revisar o quitar los movimientos asociados.

La exportación Excel añade una hoja **Mermas** con nombre de archivo, fecha, SAP, cantidad original, unidad, equivalencia y condición de aplicación.

## Prueba realizada con el archivo adjunto

- 81 movimientos positivos.
- 37 SAP distintos.
- Fechas del 30/11/2026 al 03/12/2026.
- Comparado con el inventario de prueba de 253 SAP: 79 renglones con SAP presente y posteriores al conteo; 2 fuera del inventario. Entre los 79, hay conversiones fraccionarias marcadas para revisión.
- Probado el caso SAP 149734: 1 PZA de merma el 30/11 reduce la existencia proyectada en exactamente 1 unidad si el conteo fue anterior; si el conteo fue posterior al 30/11, no se descuenta.
- Comprobada exportación `.xlsx` con hoja Mermas y carga repetida sin duplicación.

## Publicación en GitHub Pages

1. Sustituye el archivo `index.html` de la versión anterior por el de esta carpeta.
2. No publiques motores, inventarios, mermas ni archivos privados en un repositorio público.
3. Espera a que GitHub Pages publique el cambio y recarga con `Ctrl + F5`.
4. Abre **Espacio de trabajo** y carga el inventario, los motores y opcionalmente el reporte de merma.
5. Confirma los casos pendientes de conversión y verifica cantidades antes de enviar pedidos al sistema oficial.

**Alcance:** este proyecto genera propuestas, no transmite órdenes de compra al sistema WOE oficial. La comprobación se realizó localmente; la publicación y los permisos del navegador de tu sitio real deben verificarse tras actualizar.
