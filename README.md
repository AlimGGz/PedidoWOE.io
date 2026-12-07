# Pedidos WOE · versión 15.4.1

Aplicación local de preparación de pedidos compatible con **GitHub Pages**. El navegador procesa el inventario, los motores y los movimientos de stock. La aplicación no envía pedidos al sistema WOE oficial.

## Actualización desde v15.2.0

Reemplaza `index.html` por el de esta versión. No se han cambiado los cálculos de stock, consumos ni propuestas de pedido. La plantilla de usos alternos **ya no se publica como un Excel genérico**: la aplicación la crea al momento de descargarla, con los artículos del inventario cargado en esa sesión. Por lo tanto, no es necesario subir `Plantilla_Usos_Alternos_WOE.xlsx` a GitHub; puedes quitar el archivo estático antiguo del repositorio para evitar confusiones.

El archivo `JSZip-LICENSE.md` incluye la licencia de la biblioteca integrada. `Guia_Pedidos_WOE_v15_4_1.html` es una copia independiente de las instrucciones y también está accesible desde **Ayuda** en la aplicación.

## Nuevo formato dinámico de usos alternos

1. Carga **Inventario / Stock inicial** desde **Espacio de trabajo → Inventario y motores** (PDF, XLS, XLSX, XLSM o CSV en los formatos que ya reconoce la aplicación).
2. Abre **Ayuda → Generar Excel con mis SAP**. También puedes pulsar **Descargar formato con mis SAP** dentro de **Espacio de trabajo → Inventario y motores**. Antes de cargar el stock, ambos botones están desactivados.
3. El archivo descargado contiene una sola hoja, **Usos alternos**, con **un renglón por SAP del inventario**. Se precargan `SAP`, `Producto` y `Unidad base`; la columna `Uso diario` se deja **en blanco para la captura del gerente**.
4. Escribe únicamente números iguales o mayores que cero en **Uso diario**, en unidades por día según la columna **Unidad base** (PZA, UND, KG o L). Los vacíos y ceros no aportan un consumo positivo. Guarda el libro en formato `.xlsx`.
5. Carga el libro terminado desde **Espacio de trabajo → Inventario y motores → Cargar usos alternos**.
6. La aplicación relaciona los artículos exclusivamente mediante SAP. La precedencia continúa siendo **captura manual de artículo → Motor 02 positivo → Excel alterno**. Cuando se utiliza como fuente **Análisis Coste Producto**, la selección de fuente es explícita y este Excel no reemplaza ese análisis.

### Compatibilidad y seguridad

- Los Excel de la versión anterior con columnas `DIA`, `SAP`, `Producto` y `Promedio` siguen siendo compatibles. Si no proporcionan unidad, se asume **PZA por día**.
- El nuevo Excel permite indicar la unidad. Si el cálculo trabaja en piezas y el uso está en KG o L, la aplicación convierte **solo cuando la equivalencia del producto es identificable**; de lo contrario requiere validar la unidad.
- Los promedios repetidos no se suman. Si el mismo SAP aparece con promedios o unidades contradictorias, se excluye hasta resolver el conflicto.
- **No publiques el Excel generado desde tu inventario real en un repositorio público.** Contiene la lista de artículos de tu tienda; debe cargarse localmente desde el navegador.

## Otras funciones conservadas

- Calendario de entregas y días de operación, días de seguridad decimales, variación global y transacciones manuales o Motor 01.
- Motor 02 o Análisis Coste Producto como fuente de consumo, con priorización de registros manuales.
- Inventario inicial en diferentes formatos, artículos recibidos, tránsito, traspasos confirmados y mermas fechadas.
- Filtro por proveedor y familias, revisión, doble clic sobre artículo para editar y exportación Excel.
- Encabezado fijo, modo oscuro y centro de Ayuda.

## Verificación recomendada

Carga primero un inventario real, descarga el nuevo formato y comprueba que coincidan el número de SAP y sus nombres. Escribe una tasa positiva en un artículo sin uso válido de Motor 02 y vuelve a cargar el archivo. Confirma que la etiqueta del artículo pase a **Excel alterno** y que la propuesta cambie. Revisa conversiones y múltiplos antes de enviar el pedido oficial.

## Ajuste de activación de escenas

Se han corregido los atajos de teclado internos sin modificar las instrucciones de uso ni la lógica de pedidos.
