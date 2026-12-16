# 🎯 CODM Grind Tracker

**CODM Grind Tracker** es un planificador visual y calculadora táctica diseñada para jugadores de *Call of Duty: Mobile*. Permite organizar, calcular y compartir en formato de tarjeta visual cuánto te falta para desbloquear planos de armas, camuflajes especiales y camuflajes completistas.

---

## ✨ Características principales

* **🎨 Tematización dinámica:** La tarjeta de resumen adapta automáticamente sus bordes, brillos, etiquetas y anillo de progreso según la rareza o camuflaje seleccionado (*Mítica*, *Prestigio*, *Legendaria*, *Épica*, *Rara*, *Poco común*, *Común*, *Oro*, *Platino*, *Damasco*, *Diamante*, *Cristal de Éter* o *Torneo*).
* **🔫 Catálogo de armas integrado (`armas.js`):** Filtra por categoría mediante botones con conteo, busca armas base rápidamente y visualiza el tipo o categoría dentro de cada cuadro. Muestra automáticamente la fecha de actualización de la base de armas y adapta el panel cuando el catálogo no está disponible.
* **📊 Tarjeta de resumen tipo HUD:**
  * **Anillo de progreso circular (SVG):** Muestra el porcentaje completado y la fracción exacta de avance.
  * **Indicadores visuales:** Cuadritos con iconos que resumen únicamente lo necesario sin ruido visual, además de un campo opcional de aspecto o skin cuando aplica.
* **⚙️ Modos de obtención y cálculo:**
  * **Ruleta / Sorteo:** Calcula giros restantes y costo estimado en CP según el valor promedio por giro, además de permitir indicar la fecha del evento.
  * **Intercambio por canje:** Calcula cuántas piezas y cuántos recursos de entrega te faltan según la tasa de intercambio (`Entregas` → `Recibes`), tu progreso actual y la meta.
  * **Intercambio directo:** Seguimiento simple de piezas, fichas o fragmentos acumulados hacia una meta total.
  * **Misiones / Retos:** Conteo directo de avance en eventos o desafíos.
* **🏆 Soporte dedicado para Camuflajes de Completista:**
  * **Oro:** Listas desplegables de `0` a `10` para las 6 familias base (*Arena*, *Dragón*, *Astilla*, *Tigre*, *Selva* y *Reptil*) sobre un total de `60` camuflajes, con opción para marcar `10/10` en todas, resumen consolidado y desglose en cuadritos por familia.
  * **Diamante:** Seguimiento de partidas completadas con bajas requeridas (`Kills por partida`, `Partidas completadas` y `Total de veces a realizar`).
  * **Platino y Damasco:** Cálculo automático del total de armas requeridas por categoría (para *Platino*) o del catálogo completo en `armas.js` (para *Damasco*), descontando las armas en *Oro* que indiques.
* **📸 Exportación lista para compartir:**
  * **Descargar PNG:** Genera y descarga una imagen en alta resolución de la tarjeta de progreso.
  * **Modo Captura:** Abre la tarjeta aislada en pantalla completa para tomar capturas limpias desde el dispositivo.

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
  ultimaActualizacion: "2026-12-16",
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
