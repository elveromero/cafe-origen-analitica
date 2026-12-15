# Café Origen · Motor de Analítica (v1.0)

Motor de analítica de ventas en JavaScript puro (Node.js) desarrollado por **Nodo Digital** para **Café Origen** (tostadora de café de especialidad en Medellín). Procesa el historial de ventas de tienda, ferias y pedidos en línea para responder métricas clave de negocio, generando reportes por consola para **100.000 registros en menos de 0,3 segundos** sin bases de datos ni dependencias externas.

## Requisitos

- **[Node.js](https://nodejs.org/)** (versión LTS; probado en Node 22).
- **Cero dependencias:** No requiere `npm install`.

## Inicio Rápido

Ejecuta el reporte principal desde la raíz del proyecto:

```bash
# Reporte con las 12 ventas reales del Día 1
node src/reporte.js

# Reporte con 100.000 ventas sintéticas (rango válido: 1 a 5000000, solo dígitos)
node src/reporte.js 100000

Capacidades Analíticas

Pregunta de NegocioFunción(es) en analitica.js¿Cuánto se vendió, cuántas unidades y cuál fue la venta mayor?totalVendido, unidadesVendidas, ventaMayor¿Cuál es el ticket promedio por compra válida?ticketPromedio¿Cuánto se vendió por ciudad?ventasPorCiudad, totalPorCiudad¿Cuántas unidades y qué ingresos generó cada producto?unidadesPorProducto, topProductosPorValor¿Cuál fue el rendimiento de un día específico (incluso sin ventas)?ventasDelDia, resumenGeneral¿Qué clientes realizaron más de una compra?clientesRecurrentesMap, clientesRecurrentesSet¿Cuántas compras acumuló cada cliente?comprasPorCliente¿Cuál es el producto más vendido en cada ciudad?productoEstrellaPorCiudad¿Quién es el primer cliente con una sola compra (cupón de regreso)?primerClienteUnico¿Qué par de productos suma exactamente una tarjeta regalo ($ 87.000)?comboRegalo¿Qué par de productos se acerca más a un presupuesto sin excederlo?parMasCercano¿Cuál fue la mejor racha de 7 días consecutivos?


cafe-origen-analitica/
├── src/
│   ├── analitica.js          # Core de funciones de negocio y algoritmos optimizados
│   ├── catalogo.js           # Catálogo base de 8 productos y precios
│   ├── datos.js              # Dataset real (12 ventas con anomalías) y totales de septiembre
│   ├── generador.js          # Generador sintético de ventas a escala
│   ├── reporte.js            # Punto de entrada CLI para el reporte ejecutivo
│   ├── explorar.js           # Script de exploración de datos
│   ├── depurar.js            # Script de reproducción de bugs
│   ├── pruebas*.js           # Suites de pruebas automatizadas (Día 1 y Día 3)
│   ├── verificar.js          # Validación de equivalencia funcional
│   └── medir*.js / comparar*.js / tiempos.js # Scripts de profiling y complejidad
├── bitacora.md               # Registro de diseño, trazas y decisiones de los 12 MiniRetos
├── RENDIMIENTO.md            # Análisis detallado de complejidad temporal y espacial
└── README.md                 # Documentación principal
