# 🎯 CODM Grind Tracker (V2.0.1)

**CODM Grind Tracker** es un planificador visual y calculadora táctica diseñada para jugadores de *Call of Duty: Mobile*. Permite organizar, calcular y compartir en formato de tarjeta visual cuánto te falta para desbloquear armas de rareza especial (Míticas, Legendarias, Prestigio, Épicas, etc.) y camuflajes completistas.

---

## ✨ Características principales

* **🎨 Tematización dinámica por rareza o camuflaje:** La tarjeta de resumen adapta automáticamente sus bordes, brillos, etiquetas y anillo de progreso según la rareza o camuflaje seleccionado (*Mítica*, *Prestigio*, *Legendaria*, *Épica*, *Oro*, *Platino*, *Damasco*, *Diamante*, *Cristal de Éter*, *Torneo*, etc.).
* **🔫 Catálogo de armas integrado (`armas.js`):** Filtra por categoría y busca armas base rápidamente. Detecta de forma automática la última fecha de actualización del archivo de armas.
* **📊 Tarjeta de resumen tipo HUD:**
  * **Anillo de progreso circular (SVG):** Muestra el porcentaje completado y la fracción exacta de avance.
  * **Indicadores visuales:** Cuadritos con iconos que resumen únicamente lo necesario sin ruido visual.
* **⚙️ Modos de obtención y cálculo:**
  * **Ruleta / Sorteo:** Calcula giros restantes y costo estimado en CP según el valor promedio por giro.
  * **Intercambio por canje:** Calcula cuántas piezas y cuántos recursos de entrega te faltan según la tasa de intercambio (`Entregas` → `Recibes`), tu progreso actual y la meta.
  * **Intercambio directo:** Seguimiento simple de piezas, fichas o fragmentos acumulados hacia una meta total.
  * **Misiones / Retos:** Conteo directo de avance en eventos o desafíos.
* **🏆 Soporte dedicado para Camuflajes Completistas:**
  * **Oro:** Contadores individuales de `0` a `10` para las 6 familias base (*Arena*, *Dragón*, *Astilla*, *Tigre*, *Selva* y *Reptil*) sobre un total de `60` camuflajes.
  * **Diamante:** Seguimiento de partidas completadas con bajas requeridas (`Kills por partida`, `Partidas completadas` y `Total de veces a realizar`).
  * **Platino y Damasco:** Descuento automático de armas ya obtenidas en *Oro* tomando como referencia la categoría del arma seleccionada (para *Platino*) o el catálogo completo en `armas.js` (para *Damasco*).
* **📸 Exportación lista para compartir:**
  * **Descargar PNG:** Genera y descarga una imagen en alta resolución de tu tarjeta de progreso.
  * **Modo Captura:** Abre la tarjeta aislada en pantalla completa para tomar capturas limpias desde el móvil.

---

## 📁 Estructura del proyecto

```text
├── index.html   # Aplicación web completa (interfaz, estilos y lógica)
├── armas.js     # Base de datos local con el catálogo de armas y fecha de actualización
└── README.md    # Documentación del proyecto
```

---

## 🚀 Cómo usarlo o alojarlo en GitHub Pages

1. Descarga o clona los archivos `index.html` y `armas.js` en la misma carpeta (o en la raíz de tu repositorio).
2. Para abrirlo localmente, basta con abrir `index.html` en cualquier navegador web moderno.
3. Para publicarlo gratis en internet con **GitHub Pages**:
   * Ve a **Settings** → **Pages** en tu repositorio de GitHub.
   * En **Build and deployment**, selecciona la rama `main` y la carpeta `/ (root)`.
   * Guarda los cambios y en unos segundos tendrás tu enlace activo para compartir.

---

## 🛠️ Cómo actualizar la lista de armas (`armas.js`)

El archivo `armas.js` define el objeto global `window.CODM_ARMAS` con la fecha de actualización y el listado de armas por categoría:

```javascript
window.CODM_ARMAS = {
  ultimaActualizacion: "2026-12-15",
  armas: [
    { nombre: "AK117", categoria: "Fusil de Asalto" },
    { nombre: "DL Q33", categoria: "Fusil de precisión" }
    // ...
  ]
};
```

Al actualizar la fecha o agregar nuevas armas en `armas.js`, la aplicación actualizará automáticamente el indicador superior y los conteos de categorías.

---

## 📝 Nota

Este proyecto es una herramienta creada por la comunidad con fines organizativos y de seguimiento personal. *Call of Duty: Mobile* y todos sus nombres, rarezas y elementos asociados pertenecen a sus respectivos propietarios.
