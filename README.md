# 📦 Estudio del Proceso de Picking

Dashboard en Power BI para el análisis y optimización del proceso de picking en un centro de almacenamiento y despacho. Permite visualizar la rotación de pallets, los tiempos por operación y la utilización de recursos humanos y tecnológicos.

---

## 📋 Contexto e Hipótesis

El dataset proviene del software de gestión de almacenes (**WMS**) y contiene información sobre la disposición de productos, el movimiento de pallets y la evolución temporal de los estados de cada pedido.

La hipótesis central del proyecto es que existe una **correlación entre la ubicación del producto en el almacén y el tiempo de procesamiento del pedido**: productos estratégicamente ubicados —en términos de accesibilidad y demanda— tienden a tener tiempos de procesamiento más cortos.

Una hipótesis secundaria es que ciertos **estados (TipoOperacion)** del proceso generan mayores variaciones en los tiempos tomados, lo que señalaría los cuellos de botella específicos dentro de la cadena logística.

---

## 🎯 Objetivo

Extraer conocimientos a partir de los datos del WMS para:

- Profundizar en la relación entre ubicación de productos y tiempos de procesamiento.
- Identificar áreas de mejora en la gestión del inventario.
- Proponer estrategias para optimizar el layout del almacén.
- Proveer recomendaciones basadas en datos para la toma de decisiones operativa y estratégica.

---

## 👤 Usuario Final

| Nivel | Usuarios |
|---|---|
| **Operativo** | Supervisores de logística, coordinadores de pedidos |
| **Estratégico** | Director de logística, jefes de programación WMS |

---

## 🗄️ Modelo de Datos

### Tablas principales

| Tabla | PK | Descripción |
|---|---|---|
| `Destino` | `IdRegistro` | Ruta de cada pallet por pedido y su cantidad |
| `Estado` | `IdRegistro` | Operación en curso del pallet y tiempo tomado |
| `Ubicación` | `IdPalletOrigen` | Ubicación inicial del pallet (pasillo y slot) |
| `IDPedido` | `IdPedido` | Mapeo entre código de carga del WMS e ID numérico |
| `Origen` | `IdRegistro` | Pallet de origen, terminal, usuario y fecha |

### Tablas calculadas y auxiliares

| Tabla | Descripción |
|---|---|
| `Tabla Puente 1:1` | Elimina relaciones N:M; registros únicos por Usuario, Terminal e IdPalletOrigen |
| `Tabla Calendario` | Tabla de fechas para análisis temporal |
| `Medidas` | Almacena todas las medidas DAX de forma centralizada |
| `Nro. de Movimientos Por Usuario` | GroupBy de actividades completadas por operario |
| `Productos Por Pedido` | GroupBy de cantidad de productos por pedido |
| `Productos Vendidos` | SKUs únicos y ocurrencias por pallet |
| `Parámetro` | Segmentación dinámica Terminal / Usuario |

### Columnas principales

| Campo | Tipo | Descripción |
|---|---|---|
| `IdRegistro` | int | PK — número de muestra |
| `IdPedido` | str | FK — identificador de pedido |
| `IdPalletOrigen` | int | Código del pallet de origen |
| `IdPalletDestino` | int | Código del pallet de destino para despacho |
| `Cantidad` | int | Productos en el pallet en un momento dado |
| `UbicacionOrigen` | str | Ubicación del pallet origen |
| `UbicacionDestino` | int | Ubicación del pallet destino (nomenclatura interna) |
| `TiempoTomado` | int | Segundos desde el primer pedido hasta el momento actual |
| `TipoOperacion` | str | Estado de procesamiento del producto |
| `FechaCreacion` | date | Fecha de creación del registro |
| `Pasillo` | str | Nro. de pasillo del pallet origen en la estantería |
| `Slot` | str | Posición en el rack del pallet origen |
| `Usuario` | int | Código del operario a cargo de la terminal |
| `Terminal` | str | Máquina encargada del pedido |

---

## 🔧 Transformaciones de Datos

- **Tabla Ubicación**: columnas `Pasillo` y `Slot` convertidas de texto a entero. Los valores `"ul"` y `"mo"` fueron reemplazados por `100` y `1000` respectivamente como referencia de lejanía (pulmón del almacén). Nulos reemplazados por `0`.
- **Tabla Usuario**: valores convertidos de entero a texto para usarse como etiquetas en gráficos.
- **Tabla Puente**: se eliminaron duplicados por `Usuario`, `Terminal` e `IdPalletOrigen` y se creó la columna `Cantidad Pallet` para validar el paso.
- **FechaCreación**: formato cambiado de `MM/DD/YY` a `DD/MM/YY`.

---

## 📐 Medidas DAX

### Rotación de Pallets

```dax
Cantidad de Pallets Despachados = COUNT('Ubicación'[IdPalletOrigen])

Cantidad de Pallets Destino = DISTINCTCOUNTNOBLANK(Destino[IdPalletDestino])

Cantidad de Pallets Origen = DISTINCTCOUNTNOBLANK('Origen'[IdPalletOrigen])

Cantidad de Pedidos Realizados = COUNT(IDPedido[IDPedido])

Cantidad de Productos Vendidos = SUM(Destino[Cantidad])

Pallets Desplazados =
VAR Pallets_desplazados = [Cantidad de Pallets Origen] - [Cantidad de Pallets Destino]
RETURN Pallets_desplazados

Pallets En Pulmón =
CALCULATE(COUNT('Ubicación'[UbicacionOrigen]), 'Ubicación'[UbicacionOrigen] = "PulmonVacios")

Pallets Sin Ubicar =
CALCULATE(COUNT('Ubicación'[UbicacionOrigen]), 'Ubicación'[UbicacionOrigen] = "0")

Pallets Ubicados =
VAR PU = COUNT('Ubicación'[IdPalletOrigen])
RETURN PU - [Pallets En Pulmón] - [Pallets Sin Ubicar]
```

### Operación (tiempos)

```dax
Tiempo Máximo = MAX(Estado[TiempoTomado])

Tiempo Mínimo = MIN(Estado[TiempoTomado])

Tiempo Promedio = AVERAGE(Estado[TiempoTomado])

Tiempo Total de Pickeo =
CALCULATE(
    SUM('Estado'[TiempoTomado]),
    'Estado'[TipoOperacion] = "PickeoIsla",
    'Estado'[TipoOperacion] = "PickeoEstanteria"
)
```

### Segmentación dinámica

```dax
Parámetro = {
    ("Terminal", NAMEOF('Tabla Puente 1:1'[Terminal]), 0),
    ("Usuario",  NAMEOF('Tabla Puente 1:1'[Usuario]),  1)
}
```

---

## 📊 Columnas Calculadas

```dax
-- Actividades completadas por usuario
Nro. de Movimientos Por Usuario =
GROUPBY('Origen', 'Origen'[Usuario],
    "Pallets Realizados", COUNTX(CURRENTGROUP(), 'Origen'[IdPalletOrigen]))

-- Cantidad de productos por pedido
Productos Por Pedido =
GROUPBY('Destino', 'Destino'[IdPedido],
    "Cantidad de Producto", COUNTX(CURRENTGROUP(), 'Destino'[Cantidad]))

-- SKU: extraído de los últimos 2 dígitos del código de pallet
NroSKU = RIGHT('Ubicación'[IdPalletOrigen], 2)

-- KPI de lejanía: Slot × Pasillo / 100
-- Valores 100 (ul) y 1000 (mo) indican ubicaciones en el pulmón
KPI_Lejanía = ('Ubicación'[Slot] * 'Ubicación'[Pasillo]) / 100

-- SKUs únicos y ocurrencias por pallet
Productos Vendidos =
GROUPBY('Ubicación', 'Ubicación'[NroSKU],
    "Ocurrencias Por Pallet", COUNTX(CURRENTGROUP(), 'Ubicación'[IdPalletOrigen]))
```

---

## 🖥️ Páginas del Dashboard

### Portada
Título, imagen representativa, nombre del autor y tres botones de navegación hacia cada página del informe.

### Página 1 — Rotación de Pallets en el Mes
Resumen general del período analizado.

- **Indicadores**: Productos Vendidos, Pedidos Realizados, Pallets Realizados
- **Gráfico de torta**: localización de los pallets (ubicados / en pulmón / sin ubicar)
- **Gráfico de columnas**: pallets realizados por día
- **Treemap**: movimiento de pallets dentro del almacén
- **Embudo**: pedidos despachados más rápidos (ranking por tiempo)
- **Botón**: limpiar segmentaciones

### Página 2 — Operaciones en el Almacén
Análisis detallado por pedido y pallet.

- **Filtros**: por pedido (IdCarga) y por pallet dentro del pedido
- **Indicadores**: Cantidad de Productos, Pallet Destino, Tiempo Mínimo / Máximo / Promedio
- **Gráfico de torta**: distribución del tiempo tomado por TipoOperacion
- **Tabla secuencial**: actividades por las que pasó cada pallet (con IdRegistro para trazabilidad en Excel)
- **Embudo**: pallets que más tardaron en completarse
- **Botón**: limpiar segmentaciones

### Página 3 — Utilización de Recursos
Rendimiento de operarios y terminales.

- **Parámetro dinámico** (esquina superior derecha): alterna entre vista por Terminal y por Usuario
- **Tabla**: pallets realizados por terminal + desglose por usuario en cada terminal
- **Gráfico de barras**: actividades completadas por usuario (`Nro. de Movimientos`)
- **Slicer de pallet**: filtra el gráfico `Pallets Procesados` para ver qué usuario visitó cada pallet de origen y cuántas veces
- **Indicadores**: Pasillo y Slot del pallet seleccionado
- **Gauge — KPI de Lejanía**: escala de 0 a 1000; valores cercanos a 1000 implican pallets en el pulmón (zona más alejada, operación más compleja)
- **Última visita**: fecha y hora en que un usuario/terminal procesó el pallet origen

---

## 📌 KPI de Lejanía

El KPI de lejanía es un indicador calculado para estimar qué tan alejado del punto de inicio se encuentra cada pallet dentro del almacén:

```
KPI_Lejanía = (Slot × Pasillo) / 100
```

Convención de valores de referencia:

| Valor | Significado |
|---|---|
| 0 | Pallet sin ubicación registrada |
| Bajo (< 100) | Cercano al área de despacho |
| 100 | Ubicado en zona intermedia (`ul`) |
| 1000 | Pulmón del almacén (`mo`) — zona más alejada |

Un valor alto implica mayor distancia recorrida por el operario y operaciones más complejas para recuperar el pallet.

---

## ⚙️ Prerrequisitos

- **Power BI Desktop** (versión recomendada: julio 2023 o posterior)
- Acceso al archivo de datos exportado desde el **WMS** en formato Excel o CSV
- El archivo `.pbix` ya tiene el modelo de datos, medidas y visualizaciones configuradas — solo es necesario actualizar la fuente de datos

### Actualizar la fuente de datos

1. Abrí el archivo `.pbix` en Power BI Desktop
2. Ir a **Inicio → Transformar datos → Configuración de origen de datos**
3. Reemplazar la ruta del archivo por la ubicación local del dataset
4. Hacer clic en **Cerrar y aplicar**

---

## 📂 Estructura del repositorio

```
estudio-picking/
│
├── EstudioPicking_Moyano_JuanIgnacio.pbix   # Dashboard Power BI
├── Estudio_de_Picking_Análisis_de_Datos.pdf # Documentación del proyecto
└── README.md
```

---

## 🔭 Conclusiones y Futuras Líneas

El dashboard permite acceder y combinar información del WMS de forma más eficiente que Excel, con filtros interactivos que mejoran la trazabilidad de pedidos y el seguimiento del rendimiento de operarios.

Como líneas futuras se propone:
- Incorporar datos de múltiples meses para comparaciones históricas
- Agregar análisis de estacionalidad en la demanda por SKU
- Estudiar la relación entre KPI de lejanía y tiempo total de pickeo para fundamentar cambios en el layout del almacén

---

## 📝 Autor

**Moyano, Juan Ignacio** — Curso Data Analytics, Comisión 53460
