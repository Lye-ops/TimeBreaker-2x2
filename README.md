# 🧩 TimeBreaker 2x2

**Solucionador y simulador interactivo 2D/3D para el Cubo Rubik Time Machine 2x2.**

🌐 **[Abrir versión Web en vivo](https://lye-ops.github.io/TimeBreaker-2x2/)** • 📥 **[Descargar para Windows (.exe) y Android (.apk)](https://github.com)**

---

## 📖 Acerca del proyecto

**TimeBreaker 2x2** es una herramienta diseñada desde cero para simular, configurar y resolver el **Rubik's Time Machine 2x2**, un puzzle mecánico híbrido que combina un núcleo clásico de **2x2** con **12 segmentos numerados (1–12)** giratorios en cada una de sus 6 caras.

Tanto la versión web como las aplicaciones empaquetadas para escritorio y móvil funcionan **100% sin conexión a internet**.

---

## ✨ Características principales

* **🧠 Solucionador paso a paso:** Resuelve el puzzle en fases (esquinas internas 2x2 + alineación de discos horarios 1–12) con guía visual de cada movimiento (`◀ Anterior` / `Siguiente ▶`).
* **🧊 Visor y Editor 3D interactivo:** Construido con Three.js, permite rotar el cubo libremente, pintar piezas y probar giros en tiempo real.
* **🗺️ Red 2D completa:** Vista desplegada de las 6 caras con selector de paleta de colores y teclado numérico inteligente del 1 al 12.
* **🔢 Modo Sin Números (Numberless):** Opción para pintar y resolver el cubo agrupando por colores en lugar de asignar números individuales.
* **⚡ Multiplataforma y Offline:** Disponible directamente en navegador, como ejecutable portátil para Windows (`.exe`) y como aplicación nativa para Android (`.apk`).

---

## 📥 Descargas (PC y Android)

Ve a la sección de **[Releases](https://github.com)** para descargar los instaladores listos para usar:

| Plataforma | Archivo | Notas |
| :--- | :--- | :--- |
| **Windows (64-bit)** | `TimeBreaker 2x2.exe` | Portátil, no requiere instalación ni dependencias. |
| **Android** | `TimeBreaker 2x2.apk` | Instalable directo en el dispositivo (100% offline). |
| **Web (Cualquier OS)** | [GitHub Pages](https://lye-ops.github.io/TimeBreaker-2x2/) | Funciona directo desde el navegador. |

---

## ⌨️ Atajos de teclado (Versión PC)

| Tecla / Combinación | Acción |
| :--- | :--- |
| `←` / `→` | Cambiar a la cara anterior / siguiente |
| `↑` / `↓` | Moverse al espacio anterior / siguiente |
| `Alt + 1` … `6` | Seleccionar color de la paleta (`Alt + 0` = borrador) |
| `1` … `12` | Asignar número al espacio *(teclea `1` y `2` seguidos para `12`)* |
| `Supr` | Vaciar el espacio seleccionado |
| `U`, `D`, `F`, `B`, `L`, `R` | Giro de capa de **90°** (`+ Shift` = giro inverso) |
| `Alt + U/D/F/B/L/R` | Giro de rueda/reloj de **30°** (`+ Shift` = giro inverso) |
| `Ctrl + Z` | Deshacer el último movimiento |
| `M` | Mezclar el cubo |
| `Enter` | Resolver el cubo |
| `P` | Abrir modo **Pintar en 3D** |
| `N` | Activar / desactivar **Modo Sin Números** |
| `Esc` | Cerrar visor o editor 3D |

---

## 🛠️ Tecnologías utilizadas

* **Núcleo y Lógica:** HTML5, CSS3, JavaScript (Vanilla ES6+)
* **Gráficos 3D:** Three.js + OrbitControls
* **Empaquetado Escritorio:** Python + `pywebview` + `PyInstaller`
* **Empaquetado Móvil:** Android WebView Wrapper
