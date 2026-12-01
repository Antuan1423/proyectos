# Proyectos

Proyectos de ingeniería de procesos.

- [BiogásLab](#biogáslab): prefactibilidad de plantas de biogás con residuos orgánicos en Colombia.
- [CompostLab](#compostlab): control del banco experimental de compostaje.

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

## BiogásLab

Herramienta de prefactibilidad (orden de magnitud) para plantas de biogás con residuos orgánicos, con precios de Colombia. Pensada para empresarios y productores: pocos datos de entrada y resultado inmediato.

**Abrir la app:** https://antuan1423.github.io/proyectos/biogas/

### Qué calcula

- **Dos puntos de partida:** toneladas por día de residuo → metano, o metros cúbicos de metano por día que necesitas → residuo requerido.
- **Sustratos incluidos**, cada uno con sus valores citados (se pueden mezclar hasta cuatro):
  - Residuos de alimentos: frutas y verduras de plaza de mercado, restos de comida.
  - Estiércoles: bovino, porcino (porcinaza) y gallinaza.
  - Lodos de PTAR: primario, secundario (activado) y mixto.
  - Matadero y agroindustria: contenido ruminal, pulpa de café (con tu análisis).
  - Efluentes líquidos, calculados por caudal y DQO: vinaza, suero de leche y efluente de planta de palma (POME).
  - Cualquier otro residuo u efluente con tu análisis de laboratorio.
- **Uso del biogás:** reemplazo de GLP o generación eléctrica para autoconsumo.
- **Diseño:** volumen del biodigestor (el mayor entre carga orgánica y tiempo de retención de cada sustrato), número de unidades tubulares, agua de dilución y volumen del reactor de alta tasa para efluentes.
- **Efluentes líquidos:** la inversión se toma de tu cotización, porque no encontramos un costo publicado de reactores de alta tasa que se pueda citar.
- **Finanzas:** inversión, ahorro anual, flujo de caja nominal con inflación, impuesto de renta incremental, crédito, VPN, TIR, recuperación, costo nivelado del metano y sensibilidad ±20 %.
- **Ley 1715 de 2014:** exclusión de IVA, deducción del 50 % de la inversión y depreciación acelerada.

### Fuentes y supuestos

Cada valor por defecto tiene su fuente numerada (artículo, entidad o norma, con fecha) y se puede cambiar. Los valores sin fuente publicada confiable (obra civil, imprevistos, eficiencia relativa del quemador) están marcados y en cero o neutros hasta que el usuario los ingrese.

La inversión de referencia se estima con la curva de costos de biodigestores tubulares de geomembrana del Programa Nacional de Biodigestores de Ecuador (10–40 m³) y el costo de motogeneradores de Cornell (100 kW a 1,1 MW), llevados a precios actuales con el IPC de EE. UU. y la TRM. **No reemplaza cotizaciones locales ni el diseño de ingeniería.**

### Datos

Los datos del proyecto se guardan solo en el navegador (localStorage). El flujo de caja se exporta en CSV.
