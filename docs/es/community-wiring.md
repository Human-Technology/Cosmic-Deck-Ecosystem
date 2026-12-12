<p align="right">
  🌐 <a href="../community-wiring.md">English</a> | <strong>Español</strong> · <a href="../../README.es.md">← Volver al README</a>
</p>

# 🔌 Guía de Cableado DIY — Cosmic Deck v1.0 (Community Edition)

Esta guía explica exactamente cómo conectar los botones a tu **Arduino Uno, Nano o Mega 2560** para usar **Cosmic Deck v1.0**.

> **El mismo mapa de pines funciona en Arduino Uno, Nano y Mega 2560** (todos a 5 V).

🎥 **Video demostrativo:** https://youtu.be/Pj6zKplLFqY  
📖 **Siguiente paso tras cablear:** [Guía de inicio rápido (`getting-started.md`)](getting-started.md)

---

## 🧰 Materiales necesarios

- 1 placa **Arduino Uno**, **Arduino Nano** *(New Bootloader verificado en hardware)* o **Arduino Mega 2560**
- **11 pulsadores momentáneos** (push buttons o switches mecánicos):
  - **9 botones** para la matriz principal `3 × 3`
  - **2 botones auxiliares** para cambiar entre las 5 capas (`Espacio anterior` / `Espacio siguiente`)
- Cables Dupont / protoboard / PCB DIY
- Cable USB de datos (evita cables "solo carga")
- *(Opcional)* **9 diodos 1N4148** si deseas evitar *ghosting* al pulsar múltiples teclas simultáneamente (para pulsaciones individuales no son obligatorios)

> **No necesitas resistencias externas:** el firmware activa las resistencias `INPUT_PULLUP` internas del Arduino. **Nunca conectes los botones a `5V`.**

---

## 📌 Mapa oficial de pines (Firmware Community v1.0)

### 1. Matriz principal `3 × 3` (9 botones programables)

Los 9 botones principales **NO van a GND**: cada botón conecta el cruce entre su **pin de Fila** (`OUTPUT`) y su **pin de Columna** (`INPUT_PULLUP`).

| Grupo | Pines Arduino |
| --- | --- |
| **Filas (Rows)** | Fila 1 → **`D2`** · Fila 2 → **`D3`** · Fila 3 → **`D4`** |
| **Columnas (Cols)** | Columna 1 → **`D5`** · Columna 2 → **`D6`** · Columna 3 → **`D7`** |

#### Correspondencia exacta botón ↔ pines

| Botón en la app | Fila | Columna |
| --- | --- | --- |
| **Botón 1** (arriba-izquierda) | `D2` | `D5` |
| **Botón 2** (arriba-centro) | `D2` | `D6` |
| **Botón 3** (arriba-derecha) | `D2` | `D7` |
| **Botón 4** (centro-izquierda) | `D3` | `D5` |
| **Botón 5** (centro) | `D3` | `D6` |
| **Botón 6** (centro-derecha) | `D3` | `D7` |
| **Botón 7** (abajo-izquierda) | `D4` | `D5` |
| **Botón 8** (abajo-centro) | `D4` | `D6` |
| **Botón 9** (abajo-derecha) | `D4` | `D7` |

---

### 2. Botones auxiliares de navegación de capas (2 botones)

Los 2 botones auxiliares **SÍ van conectados directamente entre su pin y `GND`** (entrada digital con `INPUT_PULLUP` interno).

| Función | Pin Arduino | Conexión |
| --- | --- | --- |
| **Espacio anterior** (bucle circular `1 → 5`) | **`A0`** | Entre `A0` y **`GND`** |
| **Espacio siguiente** (bucle circular `5 → 1`) | **`A1`** | Entre `A1` y **`GND`** |

> 💡 Los pines `A0` y `A1` se utilizan como **entradas digitales**. Ambos botones auxiliares comparten el mismo **`GND`** de la placa.

---

## 🖼️ Diagramas de conexión por placa

> ⚠️ **Seguridad eléctrica:** realiza o modifica cualquier conexión siempre con el Arduino **desconectado del USB**.

### Arduino Uno
<p align="center">
  <img src="../../assets/uno.png" alt="Diagrama de conexión Arduino Uno — Cosmic Deck v1.0" width="680" />
</p>

### Arduino Nano
<p align="center">
  <img src="../../assets/nano.png" alt="Diagrama de conexión Arduino Nano — Cosmic Deck v1.0" width="680" />
</p>

### Arduino Mega 2560
<p align="center">
  <img src="../../assets/mega.png" alt="Diagrama de conexión Arduino Mega 2560 — Cosmic Deck v1.0" width="680" />
</p>

---

## ✅ Comportamiento esperado

Con las 5 capas gestionadas desde Cosmic Deck en tu PC, los 9 botones físicos multiplican su capacidad a **45 acciones por perfil**:

1. **Pulsar cualquiera de los 9 botones de la matriz (`D2–D4 × D5–D7`):** ejecuta la acción asignada a esa posición en la capa activa.
2. **Pulsar `A0`:** retrocede a la capa anterior (en bucle circular `1 → 5`).
3. **Pulsar `A1`:** avanza a la capa siguiente (en bucle circular `5 → 1`).

La ventana principal y el **Mini-Grid flotante (PiP)** muestran siempre qué capa está activa.

---

## 🛠️ Solución rápida de problemas de cableado

- **Un botón de la matriz no responde:**
  - Verifica que conectaste sus dos terminales a la **Fila (`D2/D3/D4`) y Columna (`D5/D6/D7`)** correspondientes (y **no** a `GND`).
  - Si usas pulsadores táctiles de 4 patas, asegúrate de conectar dos patas que se cierren al pulsar (diagonalmente opuestas suele ser lo más seguro).
- **Los botones `A0` / `A1` no cambian de espacio:**
  - Confirma que están conectados entre `A0`/`A1` y **`GND`** (y no a `5V`).
  - Verifica que la aplicación esté conectada al puerto COM y no bloqueada por otra herramienta usando el mismo puerto serie (como Arduino IDE / Monitor Serie).
- **Se dispara un botón equivocado:**
  - Comprueba que no invertiste filas y columnas (`D2–D4` son filas, `D5–D7` son columnas).
- **El botón se dispara solo o hace rebotes:**
  - Revisa soldaduras y evita cables Dupont flojos o demasiado largos; el firmware ya aplica *debounce* de `50 ms`.
- **Windows no detecta el puerto COM:**
  - Verifica que el cable USB transfiera datos.
  - Si tu placa es un clon con chip **CH340**, instala el driver oficial CH340 para Windows y vuelve a conectar.

---

## 🚀 Siguiente paso

Una vez cableado tu hardware, continúa con **[docs/es/getting-started.md](getting-started.md)** para instalar Cosmic Deck v1.0, flashear el firmware en un clic y configurar tus primeros botones y macros.
