# Pedidos WOE v12.0.0 — selección de fuente de consumo y unidad explícita

## Novedades
- Permite importar `AnalisisCosteProducto_MX_2893 (1).xls` en **Fuente para calcular el consumo diario** y elegir **Motores** o **Análisis Coste Producto**.
- Usa la hoja `Datos`: columna W **Uso Ideal**, columna X **Uso Real**. Si W está vacía, utiliza la columna G (**U. Ideal**) como respaldo. Si X está vacía, **no reconstruye un uso real ni lo presenta como registrado**.
- Para los intervalos disponibles del periodo seleccionado, utiliza el mayor entre uso ideal y uso real y obtiene el promedio diario a partir de los días cubiertos. Los periodos sin cobertura y sin real se identifican como pendientes de revisión.
- El ajuste de transacciones por día de la semana del Motor 01 continúa disponible en ambas fuentes de consumo, con su interruptor independiente.
- La columna de propuesta se denomina **PEDIR · UNIDAD**: siempre muestra PZA, UND, L o KG, incluso cuando la propuesta es cero; identifica las unidades que provienen de una conversión y ofrece información adicional al situar el cursor.
- Mantiene los lectores de inventarios, movimientos en tránsito, recibidos y traspasos de las versiones anteriores.

## Precisión y validación
Los valores de W y X deben existir efectivamente en el archivo para usarse como consumos registrados. La copia revisada presenta X sin datos numéricos en los registros observados; no se sustituyen por una estimación no autorizada. Las unidades se normalizan a la **unidad de cálculo del artículo**, que puede no ser PZA cuando la presentación no permite convertir de forma confiable. Los renglones con conversiones pendientes se deben validar antes de enviar un pedido real.

## GitHub Pages
Sube `index.html` en la raíz del repositorio y activa Pages. No subas motores, inventarios ni reportes de costes a un repositorio público. Los datos se cargan en el navegador.
