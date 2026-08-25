# Demo — Experimento 1 (evitación habitual)

Demostración navegable de la tarea del **Experimento 1** de la tesis doctoral
*"Determinantes de la respuesta de evitación habitual en un procedimiento de
operante libre en humanos"* (Felipe I. Varas, Doctorado en Psicología,
Universidad de Chile).

> ⚠️ **Es una demostración, no una recogida de datos válida.** Sirve para mostrar
> cómo funciona la tarea; usa contrabalanceo fijo (CB1), volumen fijo (sin
> calibración en dB SPL) y no aplica el criterio de adquisición.

## Cómo usarla

Abre `index.html` en un navegador (Chrome/Edge/Firefox) o visita la URL de
GitHub Pages. **Usa audífonos** y ajusta el volumen del sistema a un nivel
cómodo antes de empezar: la tarea incluye un **tono aversivo**.

Al inicio se elige el grupo a demostrar:

- **CC** — contracondicionamiento: la clave de retroalimentación (FB1) se empareja con un tono nuevo.
- **DC** — degradación de contingencia: FB1 se entrega de forma no contingente sobre un programa de tiempo aleatorio.
- **Control** — sin manipulación entre el entrenamiento y las pruebas.

## Fases

1. **Condicionamiento del miedo** (4 ensayos): EC1 y EC2 emparejados con el tono aversivo. Fase pasiva.
2. **Entrenamiento** (2,5 min): regla de 1 s de Cobos et al. (2022); responder ≥1 vez/segundo con la tecla adecuada evita el tono.
3. **Devaluación** (2,5 min): según el grupo (CC / DC / Control).
4. **Prueba 1 · extinción** (2,5 min).
5. **Prueba 2 · restablecido** (2,5 min).

Entre fases se aplican escalas visuales análogas (expectativa por tecla y
valencia del FB1). Hay un botón **"Saltar fase ▸"** (o la tecla →) para avanzar
rápido durante una demostración.

## Datos

Al finalizar se pueden **descargar los datos** (CSV de ensayos y JSON completo).
Los datos se guardan solo en el equipo de quien corre la demo; **no se suben a
ningún servidor** (GitHub Pages es hosting estático).

## Publicar en GitHub Pages

1. Sube `index.html` y `README.md` a un repositorio **público**.
2. En el repositorio: **Settings → Pages → Source: Deploy from a branch → `main` → `/ (root)` → Save**.
3. La URL será `https://USUARIO.github.io/NOMBRE-REPO/`.

Como el archivo se llama `index.html`, la demo carga directamente en esa URL.

## Créditos

Tarea programada originalmente en PsychoPy (`experimento1_evitacion_habitual_v2.py`,
v2.4) y adaptada a una versión web autocontenida (HTML + Canvas + Web Audio API,
sin dependencias externas).
