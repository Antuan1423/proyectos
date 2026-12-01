# Proyectos

Proyectos de ingeniería de procesos.

## CompostLab

Aplicación web para el control de proyecto del banco experimental de compostaje: dos reactores de 10 L con residuos vegetales y gallinaza (Cartagena).

**Abrir la app:** https://antuan1423.github.io/proyectos/compostlab/

### Módulos

- **Diseño:** requerimientos, alternativas, planos y fuentes, decisiones de ingeniería.
- **Compras:** materiales (BOM), cotizaciones, proveedores, presupuesto y lista de compra.
- **Construcción:** montaje, instrumentación, protocolo de construcción.
- **Pruebas:** estanqueidad y operación, validación experimental.
- **Gestión:** riesgos (matriz probabilidad × severidad), pendientes, informes y respaldo.

### Reglas del presupuesto

Una partida solo suma al subtotal si está seleccionada para compra, en estado «Cotizado», con fuente y con una cotización registrada que coincida en componente, proveedor y precio unitario. El subtotal no incluye verificación de IVA, transporte ni vigencias.

### Datos

- Los registros se guardan **solo en el navegador** de cada persona (localStorage; los adjuntos, en IndexedDB). No hay servidor ni sincronización.
- Para pasar datos entre equipos o navegadores: *Informes y respaldo → Exportar respaldo JSON* y luego *Restaurar respaldo* en el otro.
- Acepta respaldos JSON de la versión 2.

### Uso local

Descarga `compostlab/index.html` y ábrelo en Chrome, Edge o Firefox. No requiere instalación ni conexión a internet.
