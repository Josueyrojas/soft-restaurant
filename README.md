# 🍽️ Soft Restaurant Dashboard

Dashboard gerencial de demostración construido con HTML, CSS vanilla y JavaScript puro.
Diseñado para abrirse directamente en Visual Studio con Live Server.

---

## 📁 Estructura del Proyecto

```
soft-restaurant-dashboard/
│
├── index.html              ← Punto de entrada principal
│
├── css/
│   ├── styles.css          ← Design tokens, layout, componentes UI
│   └── charts.css          ← Estilos específicos de gráficas y visualizaciones
│
├── js/
│   ├── data.js             ← Datos de demostración (reemplazar con API real)
│   ├── charts.js           ← Lógica de renderizado Chart.js y SVG
│   └── dashboard.js        ← Lógica UI: renderizado de componentes, eventos
│
└── README.md
```

---

## 🚀 Cómo usar en Visual Studio

### Opción 1 — Live Server (recomendado)
1. Abrir la carpeta en **Visual Studio Code**
2. Instalar extensión **Live Server** (ritwickdey.LiveServer)
3. Click derecho en `index.html` → **Open with Live Server**
4. Se abre en `http://127.0.0.1:5500`

### Opción 2 — Visual Studio 2022 con IIS Express
1. Crear nuevo proyecto: **ASP.NET Empty Web Application**
2. Copiar los archivos manteniendo la estructura de carpetas
3. Establecer `index.html` como página de inicio
4. Ejecutar con IIS Express (F5)

### Opción 3 — Abrir directamente en navegador
- Doble click en `index.html` (funciona sin servidor para este demo)

---

## 🧱 Separación de responsabilidades

| Archivo | Responsabilidad |
|---------|----------------|
| `css/styles.css` | Design tokens (colores, tipografía, espaciado), layout del app shell (sidebar, header, main), todos los componentes UI |
| `css/charts.css` | Estilos exclusivos para Chart.js containers, donut, heatmap, gauge SVG, progress bars |
| `js/data.js` | Todos los datos de demostración. **Este es el único archivo que cambia cuando conectas una API real** |
| `js/charts.js` | Configuración e inicialización de Chart.js, renderizado de sparklines SVG, gauge, heatmap, simulación live |
| `js/dashboard.js` | Renderizado dinámico de componentes HTML, reloj en tiempo real, manejo de eventos (click en mesas, tabs), toasts |

---

## 🔌 Integración con API Real (Soft Restaurant o propia)

Para conectar con datos reales, solo necesitas modificar `js/data.js`.

### Ejemplo de fetch a tu API:
```javascript
// En data.js, reemplaza los datos estáticos con:
async function loadRestaurantData() {
  const response = await fetch('https://tu-api.com/api/dashboard/today', {
    headers: { 'Authorization': 'Bearer ' + getToken() }
  });
  const data = await response.json();

  // Mapear la respuesta al formato esperado
  RestaurantData.kpis.ventasHoy = data.ventas_dia;
  RestaurantData.mesas = data.mesas.map(m => ({
    num: m.numero,
    estado: m.estado,
    pax: m.comensales,
    tiempo: m.tiempo_abierta,
    mesero: m.mesero_nombre
  }));

  // Notificar al dashboard que actualice
  document.dispatchEvent(new CustomEvent('dataReady'));
}
```

### Endpoint sugerido (ASP.NET):
```csharp
// DashboardController.cs
[HttpGet("api/dashboard/today")]
public IActionResult GetDashboardData()
{
    var data = new {
        ventas_dia = _ventasService.GetVentasHoy(),
        mesas = _mesasService.GetEstadoMesas(),
        top_platillos = _platillosService.GetTopDelDia(),
        alertas = _inventarioService.GetAlertas()
    };
    return Ok(data);
}
```

---

## 🎨 Personalización rápida

### Cambiar colores del tema (en `css/styles.css`):
```css
:root {
  --color-accent: #f97316;  /* Naranja → cambia a tu color de marca */
  --color-bg:     #0f1117;  /* Fondo oscuro */
  --color-surface:#181c27;  /* Superficies de cards */
}
```

### Cambiar nombre del restaurante (en `js/data.js`):
```javascript
restaurante: {
  nombre: "Tu Restaurante",
  sucursal: "Sucursal Principal",
}
```

---

## 📊 Componentes incluidos

- ✅ KPI Cards con sparklines animados
- ✅ Gráfica de barras: ventas por hora (hoy vs ayer vs meta)
- ✅ Gráfica de líneas: comparativa semanal
- ✅ Donut de ventas por categoría
- ✅ Gauge de avance hacia la meta del día
- ✅ Control de mesas interactivo (20 mesas, 5 estados)
- ✅ Heatmap de ocupación por hora/día
- ✅ Tabla de comandas recientes con estados
- ✅ Top platillos con barras de progreso
- ✅ Alertas de inventario (crítico / alerta / info)
- ✅ Performance de meseros del turno
- ✅ Reloj en tiempo real
- ✅ Sidebar de navegación colapsable
- ✅ Simulación de datos en vivo (actualización cada 5 seg)
- ✅ Toast notifications al clickear mesas

---

## 🛠️ Tecnologías

- **HTML5** — Semántico, sin frameworks
- **CSS3** — Variables CSS, Grid, Flexbox, sin dependencias
- **JavaScript** — Vanilla ES6+, sin frameworks
- **Chart.js 4.4** — Desde CDN, sin bundle
- **Google Fonts** — Inter + JetBrains Mono

---

## 📝 Notas para el desarrollador

- El dashboard **no requiere Node.js ni build tools** para ejecutarse
- Para integrarlo en **ASP.NET MVC**, coloca los archivos en `wwwroot/`
- Para convertirlo a **React/Next.js**, cada sección de `index.html` se convierte en un componente y los datos de `data.js` en un hook `useDashboardData()`
- Los datos se simulan en `data.js` — en producción, llama tu API cada 30 segundos con `setInterval`

---

*Desarrollado como demostración comercial — Yañez Society · 2026*
