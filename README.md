# Pedidos WOE · v15.0.0

Aplicación independiente de planeación de pedidos, preparada para **GitHub Pages**. Trabaja con datos cargados localmente en el navegador; no envía pedidos al sistema oficial WOE.

## Instalación

1. Sube **`index.html`** y **`Plantilla_Usos_Alternos_WOE.xlsx`** al directorio de publicación de GitHub Pages (recomendado: raíz del repositorio).
2. Mantén en GitHub los dos motores de consulta únicamente si estás autorizado a publicarlos: **Motor 01 (auditoría de transacciones)** y **Motor 02 (uso y stock)**. **No están incluidos en este ZIP** porque contienen información operativa.
3. Abre la aplicación publicada. Pulsa **Ayuda** en el encabezado y utiliza **Motor 01 / Motor 02** en la sección Descargas para obtenerlos. Si GitHub los tiene en otra carpeta o con otro nombre, cambia las **rutas relativas** desde esa misma ventana de Ayuda. Las rutas predeterminadas son `Motor_01_Auditoria_Transacciones (1).xlsm` y `Motor_02_Uso_Stock.xlsm`.
4. Recarga la aplicación con Ctrl+F5 tras la publicación.

> **Privacidad:** en un repositorio público, cualquier visitante puede descargar los motores allí publicados. Comprueba la clasificación y permisos corporativos antes de alojar datos reales de ventas o inventario. La plantilla vacía no contiene información operativa y sí se puede publicar.

## Novedades v15

- Encabezado visual con mayor jerarquía, fijo en la parte superior para acceder siempre a **Espacio de trabajo**.
- Calendario de recepción reorganizado en tarjetas adaptables al ancho de la pantalla.
- Modo oscuro o claro, con preferencia guardada en ese navegador.
- Centro de **Ayuda** desde el encabezado: guía para ver, descargar como HTML o imprimir/guardar PDF.
- Descargas de Motor 01, Motor 02 desde las rutas disponibles en el mismo GitHub Pages.
- Descarga de una plantilla vacía de usos alternos con las columnas `DIA`, `SAP`, `Producto` y `Promedio`.
- Se conserva la funcionalidad de inventarios, motores, fuente alternativa de uso, transacciones manuales, mermas, traspasos, recibidos, tránsito, pedidos por proveedor, revisión y exportación.

## Plantilla de usos alternos

1. Descarga `Plantilla_Usos_Alternos_WOE.xlsx` desde **Ayuda → Descargas**.
2. En la hoja **Usos alternos**, registra **un SAP por fila**, el nombre del artículo y su **Promedio diario positivo**. DIA es una referencia opcional.
3. Guarda como `.xlsx`.
4. Desde **Espacio de trabajo → Inventario y motores → Cargar usos alternos**, sube ese archivo.
5. Se utiliza únicamente cuando el Motor 02 no tiene un promedio positivo para ese SAP; los usos manuales tienen precedencia.
6. No se suman promedios duplicados. Los registros repetidos con valores contradictorios se excluyen hasta que se corrijan.

## Uso resumido

- **Inventario primero:** carga un PDF o Excel con SAP, artículo, cantidad y fecha del stock.
- **Motores después:** Motor 01 aporta transacciones; Motor 02 aporta consumo diario. También puedes usar Análisis Coste Producto como fuente alternativa y capturar transacciones manualmente.
- **Calendario:** marca días de recepción y de operación, revisa las fechas, elige la entrega, días de seguridad y variación global. Los días cerrados no generan consumo estimado.
- **Movimientos opcionales:** carga entradas recibidas, pedidos en tránsito, traspasos confirmados y mermas. Revisa las fechas para evitar duplicidades respecto al conteo base.
- **Revisa y exporta:** haz doble clic sobre el artículo para editar, confirma la unidad de pedido, marca Revisado y exporta a Excel o imprime.

## Alcance y advertencias

- La aplicación es una herramienta de apoyo; verifica unidades, pick packs, conversiones y disponibilidad de proveedor antes del pedido real.
- El audio, los permisos del navegador y la descarga de archivos desde el repositorio dependen de la configuración y compatibilidad del navegador.
- La guía completa está dentro del botón **Ayuda** de la página.
