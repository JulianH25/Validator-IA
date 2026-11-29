## 1. Instalación y ejecución

Desde la carpeta raíz del proyecto:

```bash
uv sync
uv run start
```

- `uv sync` crea el entorno e instala todas las dependencias.
- `uv run start` inicia la aplicación.

Se abre una ventana de **inicio de sesión**.

## 2. Inicio de sesión

Escribir uno de los usuarios registrados (sin contraseña) y presionar **Iniciar sesión**:

`vicente` · `diego` · `julian`

El usuario queda asociado a cada corrección en el historial local (`validator.db`,
SQLite, se crea sola la primera vez).

## 3. Cómo usar el programa (flujo de prueba)

1. **Cargar video** → elegir un `.mp4` (o, con "No", una carpeta de frames que se convierte a video).
2. **Cargar configuración** → elegir el JSON del Tracker (detecciones, canales y eventos de conteo).
   También acepta la salida cruda del Tracker (CSV + JSON), que se convierte al formato común.
3. Elegir el tubo en **Filtro de tubo** (Todos / Tubo 1 / Tubo 2).
4. Revisar cuadro a cuadro: botones o teclas **A** (−1 frame), **D** (+1 frame), **Espacio** (reproducir).
5. Panel **Motor de alertas** (derecha, arriba): click en una alerta para saltar a su cuadro;
   **R** la marca como revisada. Alertas disponibles:
   - Peces muy juntos
   - Pérdida de seguimiento (posible cambio de ID)
   - ID reutilizado
   - ID visible en un solo frame
   - Primera aparición bajo la línea de conteo
6. Panel **Correcciones** (derecha, abajo):
   - **+ Agregar aquí**: agrega un conteo faltante en el cuadro actual.
   - **Eliminar**: quita un conteo incorrecto (queda tachado en rojo).
   - **Mover…**: cambia el tubo o el cuadro de un conteo.
   - **Deshacer** (`Ctrl+Z`): revierte la última corrección.
   - **Ver historial**: lista todas las operaciones.
   Los conteos y las alertas se recalculan automáticamente con cada cambio.
7. **Guardar proyecto** (`Ctrl+S`) → crea un `*.validator.json` con las correcciones,
   el historial y la vista actual. El original del Tracker **no se modifica**.
8. **Abrir proyecto** → reabre la sesión guardada con todo restaurado.
9. **Exportar configuración** → genera `conteo_final.json` con el conteo corregido por
   tubo, total y eventos (con tiempo en segundos).

## 4. Pruebas automáticas

```bash
uv run pytest
```

Cubren lectura de JSON, correcciones y deshacer, persistencia (guardar/reabrir),
alertas y la integración entre el panel y el visor. `test_panel_colores.py` necesita
pantalla; si no hay, se omite.