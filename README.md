# CERO BACHE · UE-1 — Dashboard de Obra

Dashboard de seguimiento de bacheo vial para la Unidad Ejecutora 1 (UE-1) — Construyendo Canelones.

## 🚀 Despliegue en GitHub Pages

1. Creá un nuevo repositorio en GitHub.
2. Subí todos los archivos de este ZIP a la rama `main`.
3. Andá a **Settings → Pages** y seleccioná **Deploy from a branch → main / (root)**.
4. Esperá unos minutos y accedé a tu sitio en `https://TU-USUARIO.github.io/NOMBRE-REPO/`.

## 📁 Estructura

```
├── index.html          # Dashboard principal
├── favicon.svg         # Ícono del sitio
├── assets/
│   ├── data.js         # Datos de la obra (reemplazar con datos reales)
│   └── logo.svg        # Logo UE-1 (reemplazar con el oficial)
```

## 📝 Cómo actualizar los datos

Editá el archivo `assets/data.js` y reemplazá el array `window.DASHBOARD_DATA` con los datos de tu planilla GRINOR. Cada objeto debe tener esta estructura:

```js
{
  numero: 1,
  mes: "Enero 2026",
  mes_key: "2026-01",
  localidad: "Las Piedras",
  calle: "18 de Julio",
  entre1: "Artigas",
  entre2: "Treinta y Tres",
  m2: 45.50,
  toneladas: 3.20,
  categoria: "Bacheo menor",
  estado: "Realizado",        // "Realizado" o "Pendiente"
  lat: -34.730,              // null si no hay GPS
  lng: -56.220,
  observacion: ""
}
```

## 🔗 Enlaces del header

- **Mapa General** → Google My Maps de la obra
- **Reportes** → [REPOTES-BACHEO-VIAL](https://gabrielrgr-wq.github.io/REPOTES-BACHEO-VIAL/)

---
Fuente: planilla de obra GRINOR — bacheo UE-1, 2026.
