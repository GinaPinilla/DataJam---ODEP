# DataJam---ODEP
Modelo territorial para la priorización de puntos críticos urbanos mediante integración de datos abiertos.
# Modelo territorial para la priorización de puntos críticos urbanos mediante integración de datos abiertos

> **Bogotá DataJam – Uso y Aprovechamiento de Datos (Edición 2)**  
> Equipo: Observatorio del Espacio Público – DADEP

---

# Descripción del problema abordado

La identificación de **puntos críticos urbanos** constituye un reto para la gestión pública, ya que estos espacios reflejan la convergencia de múltiples problemáticas territoriales y no únicamente la presencia de residuos sólidos. Factores relacionados con el déficit de espacio público, la accesibilidad peatonal, la movilidad, la oferta ambiental, la localización de equipamientos y otras dinámicas urbanas pueden coexistir en un mismo lugar y afectar su funcionamiento.

Actualmente, esta información es producida por diferentes entidades distritales y se encuentra distribuida en múltiples conjuntos de datos, dificultando una visión integral del territorio. Este proyecto propone una metodología de integración geoespacial de datos abiertos para identificar territorios donde convergen estas condiciones y apoyar la priorización objetiva de intervenciones.

---

# Fuentes de datos utilizadas

| Entidad | Fuente |
|---------|--------|
| DADEP | Espacio Público Efectivo (EPE) |
| DADEP | Índice de Caminabilidad |
| UAESP | Puntos críticos de residuos |
| Secretaría Distrital de Movilidad | Histórico de siniestros viales |
| Secretaría Distrital de Planeación | Equipamientos urbanos |
| IDRD | Parques |
| Jardín Botánico de Bogotá | Arbolado urbano |
| TransMilenio S.A. | Estaciones troncales |

**Nota:** Excepto el Índice de Caminabilidad, las fuentes corresponden al Portal de Datos Abiertos de Bogotá.

---

# Metodología general

El proyecto desarrolla un **modelo de integración espacial** basado en herramientas SIG.

```text
Carga de coberturas
        │
        ▼
Homologación del sistema de referencia
        │
        ▼
Verificación de escala de captura
        │
        ▼
Verificación de cobertura espacial
        │
        ▼
Generación de buffers
        │
        ▼
Intersección de áreas de influencia
        │
        ▼
Identificación de zonas con mayor convergencia
        │
        ▼
Selección preliminar de puntos críticos
        │
        ▼
Validación territorial
```

El flujo metodológico está diseñado para implementarse mediante **ArcGIS Pro** y **ModelBuilder**, garantizando la reproducibilidad del análisis.

---

# Instrucciones de ejecución

1. Descargar los datasets desde el Portal de Datos Abiertos de Bogotá.
2. Incorporar las capas al proyecto de ArcGIS Pro.
3. Homologar el sistema de referencia de todas las coberturas.
4. Verificar cobertura, escala y consistencia geométrica.
5. Ejecutar el modelo de geoprocesamiento (ModelBuilder).
6. Analizar las zonas de convergencia espacial obtenidas.
7. Validar cartográficamente los resultados.
8. Exportar el layout cartográfico y los productos finales.

---

# Estructura del repositorio

```text
DataJam_PuntosCriticos_Bogota/
│
├── README.md
├── docs/
│   ├── 11.2_Producto_Analitico_Reproducible.pdf
│   ├── 11.3_Visualizacion_Visor_Interpretativo.pdf
│   ├── 11.4_Formulario_Caracterizacion.pdf
│   └── 11.5_Nota_Tecnica.pdf
│
├── data/
│   ├── raw/
│   └── processed/
│
├── modelbuilder/
│   └── Modelo_Integracion_Espacial.tbx
│
├── layouts/
├── outputs/
└── notebooks/
```

---

# Productos incluidos

- **11.2.** Producto analítico reproducible.
- **11.3.** Visualización o visor interpretativo.
- **11.4.** Formulario de caracterización y formulación del problema.
- **11.5.** Nota técnica sobre integración de datos públicos.

---

# Tecnologías utilizadas

- ArcGIS Pro
- ModelBuilder
- GitHub
- Portal de Datos Abiertos de Bogotá
- Python (complementario para automatización futura)

---

# Equipo de trabajo

- **Gina Pinilla** – Análisis sectorial y política pública.
- **Lina Quenguan** – Metodología.
- **David Atuesta** – Análisis geoespacial, integración de datos y visualización.

---

# Licencia

Este repositorio fue desarrollado con fines académicos en el marco del **Bogotá DataJam – Edición 2**. Los datos utilizados conservan las condiciones de uso establecidas por las entidades que los publican en el Portal de Datos Abiertos de Bogotá.
