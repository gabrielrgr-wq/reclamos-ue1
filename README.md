# 🚧 Dashboard de Reclamos UE1 — Gabriel Rodriguez

Dashboard interactivo para la gestión y seguimiento de reclamos de obras en
Las Piedras · La Paz · 18 de Mayo · Progreso.

## 🌐 Ver el dashboard online

**→ [Abrir dashboard](https://TU-USUARIO.github.io/reclamos-ue1/)**

> Reemplazá `TU-USUARIO` con tu nombre de usuario de GitHub una vez que lo publiques.

---

## ✨ Funcionalidades

- **KPIs en tiempo real**: pendientes, resueltos, % resolución, actividad reciente
- **Filtros rápidos** por localidad y estado con un clic
- **Filtros avanzados** por categoría, rango de fechas y búsqueda libre
- **3 gráficos**: tendencia mensual, distribución por categoría y por localidad
- **Tabla** ordenable, paginable, con enlace 📍 GPS a Google Maps
- **Exportar CSV** de cualquier selección filtrada
- **Actualizar datos**: arrastrá un Excel nuevo o usá el botón — fusiona sin duplicar

---

## 📂 Estructura del proyecto

```
reclamos-ue1/
├── index.html       ← Dashboard completo (abrilo directo en el navegador)
├── README.md        ← Este archivo
└── .github/
    └── workflows/
        └── deploy.yml  ← Publicación automática en GitHub Pages
```

---

## 🚀 Cómo actualizar los datos

### Opción A — Desde el navegador (sin tocar código)
1. Abrí el dashboard
2. Arrastrá el nuevo Excel encima de la página **o** hacé clic en **"Actualizar Excel"**
3. Los nuevos reclamos se agregan automáticamente (sin duplicar los existentes)

### Opción B — Actualizar el archivo base (para que todos vean los datos nuevos)
1. Generá un nuevo `index.html` con los datos actualizados
2. Reemplazá el archivo en esta carpeta
3. Hacé commit y push → la página se actualiza sola en minutos

---

## 🛠 Cómo correr localmente

Solo abrí `index.html` directamente en tu navegador. No requiere servidor ni instalaciones.

```bash
# Opcionalmente, con servidor local:
npx serve .
# o
python -m http.server 8080
```

---

## 📋 Datos

- **Fuente**: `FORMULARIO_DE_RECLAMO.xlsx`
- **Registros**: 997 reclamos (2024–2026)
- **Localidades**: Las Piedras · La Paz · 18 de Mayo · Progreso
- **Última actualización**: Julio 2026

---

## ⚙️ Tecnologías

- HTML + CSS + JavaScript vanilla (sin frameworks)
- [SheetJS/xlsx](https://sheetjs.com/) para leer archivos Excel
- Gráficos SVG nativos (sin dependencias externas)
- Compatible con todos los navegadores modernos
