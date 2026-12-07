# Pedidos WOE · v15.5.0 — Compatible con todas las tiendas y almacenes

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

Carga inventario PDF/XLS/XLSX/XLSM/CSV, Motor 01 para transacciones y Motor 02 para consumo o Análisis Coste Producto como fuente alternativa. Configura días de operación, entregas, seguridad, ajustes y filtros. Los recibidos, tránsitos, traspasos y mermas son opcionales; se aplican según sus fechas. Las columnas del pedido muestran unidades para revisar conversiones y múltiplos antes de enviarlo oficialmente.

La plantilla de usos alternos se genera desde **Ayuda → Generar Excel con mis SAP** cuando hay inventario cargado. No es necesario publicar ninguna plantilla con inventario real en un repositorio público.

## Publicación

Publica `index.html` en la raíz de GitHub Pages. `JSZip-LICENSE.md` contiene la licencia del lector de Excel integrado. `Guia_Pedidos_WOE_v15_5.html` es una guía legible independiente. Los motores pueden permanecer publicados con las rutas configuradas desde Ayuda; nunca publiques inventarios reales ni datos sensibles en un repositorio público.

Si reemplazas la versión anterior, presiona Ctrl + F5 después de que GitHub Pages publique el cambio. Realiza un pedido de prueba antes de utilizar recomendaciones operativas.
