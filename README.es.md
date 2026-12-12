<p align="center">
  <img src="assets/cosmic-deck-logo.svg" alt="Cosmic Deck Logo" width="110" />
</p>

<h1 align="center">Cosmic Deck</h1>

<p align="center">
  <strong>Convierte tu Arduino en un macro pad de 45 acciones para Windows — gratis, visual y sin programar.</strong>
</p>

<p align="center">
  🌐 <a href="README.md">English</a> | <strong>Español</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.0.0-4D9FFF?style=flat-square" alt="Version 1.0.0" />
  <img src="https://img.shields.io/badge/Edition-Community%20(Gratis)-22C55E?style=flat-square" alt="Community Edition" />
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20x64-0078D6?style=flat-square" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Hardware-Arduino%20Uno%20%C2%B7%20Nano%20%C2%B7%20Mega-00979D?style=flat-square" alt="Arduino Compatible" />
</p>

<p align="center">
  <a href="https://cosmicdeck.algoritmox86.com/">🌐 Sitio oficial y descarga</a> ·
  <a href="docs/es/getting-started.md">🚀 Guía de inicio rápido</a> ·
  <a href="docs/es/community-wiring.md">🔌 Diagrama de cableado DIY</a> ·
  <a href="https://youtu.be/Pj6zKplLFqY">🎥 Video demo</a> ·
  <a href="https://t.me/+qKxLbYER3bM4YTJh">💬 Telegram</a>
</p>

---

## 🎯 ¿Qué es Cosmic Deck?

**Cosmic Deck** es una aplicación de escritorio para **Windows 10 y Windows 11 (64-bit)** que transforma un **Arduino Uno, Nano o Mega** en un macro pad profesional de productividad para programadores, editores, streamers, diseñadores y usuarios avanzados.

El mercado suele obligarte a elegir entre dos extremos:
- **Ecosistemas cerrados:** buen software, pero amarrado a hardware caro y propietario.
- **Proyectos DIY sueltos:** hardware económico, pero sin interfaz visual, perfiles, macros ni experiencia pulida.

**Cosmic Deck une ambos mundos:** software pulido en inglés y español + hardware estándar que ya puedes armar con un Arduino y 9 botones físicos.

<p align="center">
  <img src="assets/cosmic_deck.png" alt="Interfaz principal de Cosmic Deck v1.0" width="760" />
</p>

---

## ✨ Qué incluye Cosmic Deck v1.0 (Community Edition)

**Gratis para uso personal y comercial.**

| Capacidad | Descripción |
| --- | --- |
| 🎮 **9 botones × 5 capas (45 acciones/perfil)** | Matriz física 3×3 con 5 capas gestionadas desde el PC y navegación circular `1 ↔ 5` mediante `A0`/`A1` o software. |
| ⌨️ **Macros visuales y grabador nativo** | Editor paso a paso + grabador de teclado, texto y pausas reales; pasos manuales de ratón (clic, movimiento relativo y rueda). |
| 🛑 **Cancelación global instantánea (`Esc`)** | Detén cualquier macro al instante con `Esc` (incluso con otra aplicación enfocada) o desde el botón *Detener*, sin teclas retenidas. |
| ⚡ **Acciones integradas** | Atajos de teclado, escritura de texto, control multimedia (Play/Pausa, Detener, pistas, volumen, silencio), abrir programas/URLs y capturas de pantalla. |
| 🔄 **Flasheo integrado sin Arduino IDE** | Carga el firmware oficial desde la propia app eligiendo explícitamente placa y bootloader (compatible con clones CH340). |
| 🪟 **Mini-Grid flotante (PiP) y bandeja** | Visualiza tus botones y capa activa en un panel flotante compacto mientras la app corre en segundo plano en la bandeja del sistema. |
| 🎨 **Perfiles ilimitados e iconos** | Crea, renombra y elimina perfiles locales en JSON con respaldo automático, biblioteca de iconos integrada e iconos personalizados. |
| 🌍 **Bilingüe y seguro** | Interfaz completa en **Inglés y Español**; verificación de actualizaciones con firma criptográfica ECDSA y enlace manual oficial (sin descargas silenciosas). |

> **Nota de funcionamiento:** Cosmic Deck v1.0 requiere que la aplicación esté abierta (o minimizada en la bandeja del sistema) para ejecutar las acciones y gestionar las capas.

---

## 🔌 Hardware compatible y cableado

### Placas verificadas en hardware real (v1.0)
- ✅ **Arduino Uno** (ATmega328P)
- ✅ **Arduino Nano** (ATmega328P — *New Bootloader*)
- ✅ **Arduino Mega 2560**

> *Nota sobre Arduino Nano (Old Bootloader):* la opción de selección está disponible en el flasheador, pero permanece pendiente de verificación física dedicada.

### Esquema básico (9 botones + navegación de capas)
- **Matriz 3×3:** Filas en `D2`, `D3`, `D4` · Columnas en `D5`, `D6`, `D7`
- **Navegación de capas (circular `1 ↔ 5`):** `A0` (capa anterior) · `A1` (capa siguiente)

👉 Consulta el pinout completo y diagramas por placa en **[docs/es/community-wiring.md](docs/es/community-wiring.md)**.

<p align="center">
  <img src="assets/arduino_firmware.gif" alt="Flasheo integrado de firmware en Cosmic Deck" width="640" />
</p>

---

## 🚀 Inicio rápido (en ~10 minutos)

1. **Descarga e instala** Cosmic Deck v1.0 para Windows 10/11 x64 desde **[cosmicdeck.algoritmox86.com](https://cosmicdeck.algoritmox86.com/)**.
2. **Arma tu circuito** siguiendo la guía de cableado en **[docs/es/community-wiring.md](docs/es/community-wiring.md)**.
3. **Conecta tu Arduino** por USB y selecciona el puerto COM en la aplicación.
4. **Flashea el firmware** directamente desde Cosmic Deck (sin instalar Arduino IDE).
5. **Crea tus perfiles y macros** en las 5 capas disponibles.

📖 Guía paso a paso completa: **[docs/es/getting-started.md](docs/es/getting-started.md)**.

### Requisitos del sistema
- **SO oficial v1.0:** Windows 10 / Windows 11 (64-bit) — *Linux permanece experimental/preview; macOS fuera de v1.0*
- **Puerto:** USB 2.0 o superior
- **RAM:** 2 GB mínimo (4 GB recomendado)
- **Dispositivos simultáneos:** 1 Arduino por sesión

---

## 🧭 Alcance transparente: qué está fuera de v1.0

Para mantener una v1.0 estable y predecible, las siguientes funciones **no forman parte de esta entrega**:
- Edición Pro / hardware RP2040 (**Cosmic Pad Pro**) y modo HID autónomo sin app abierta
- Encoders rotativos
- Plugins / marketplace de terceros
- Ejecución de comandos de sistema (`System Command`), Anti-AFK y Pomodoro
- Múltiples dispositivos simultáneos y sincronización en la nube

---

## 🗺️ Evolución futura (Post-v1.0)

Sin fechas comprometidas hasta completar validaciones reales:
- [ ] **Diseños imprimibles en 3D (STL)** y guías de montaje para carcasas de 9 botones (Nano / Uno / Mega)
- [ ] **Firma digital Authenticode** para Windows
- [ ] **Empaquetado formal para Linux** (actualmente preview experimental)
- [ ] **Investigación de hardware Cosmic Pad Pro (RP2040)** con modo HID autónomo y encoders ([video de visión](https://youtu.be/4u1hUAh1izE))

---

## 📂 Qué contiene este repositorio

Este repositorio es el **centro público de documentación y comunidad** del ecosistema Cosmic Deck. **No contiene el código fuente** de la aplicación de escritorio.

```text
Cosmic-Deck-Ecosystem/
├── README.md                     # Presentación general (Inglés — base)
├── README.es.md                  # Presentación general (Español)
├── docs/
│   ├── getting-started.md        # Instalación y primeros pasos (EN)
│   ├── community-wiring.md       # Diagramas y guía de cableado DIY (EN)
│   └── es/
│       ├── getting-started.md    # Guía de inicio rápido (ES)
│       └── community-wiring.md   # Guía de cableado DIY (ES)
└── assets/                       # Logo, capturas, GIFs y diagramas de conexión
```

### Licencia y sostenibilidad
Cosmic Deck es un proyecto independiente desarrollado por **José Sánchez**.
- La **Community Edition es gratuita** (uso personal y comercial permitido bajo EULA).
- El software y los firmwares compilados son propietarios (sin redistribución ni ingeniería inversa).
- La documentación DIY de este repositorio es pública y tu hardware Arduino sigue siendo 100 % reutilizable.

Si el proyecto te resulta útil y quieres apoyar su desarrollo (y futuras carcasas 3D / versiones):
- ☕ **[Apoyar en Ko-fi](https://ko-fi.com/josesanchezhuman)**

---

## 💬 Soporte, comunidad y reporte de errores

- 🐛 **Reportar un bug o sugerir una mejora:** abre un [Issue en este repositorio](https://github.com/Human-Technology/Cosmic-Deck-Ecosystem/issues)
- 💬 **Comunidad en Telegram:** [Unirse al grupo](https://t.me/+qKxLbYER3bM4YTJh)
- 📧 **Soporte por correo:** contactojosesanchezdev@gmail.com
- 🌐 **Web oficial:** https://cosmicdeck.algoritmox86.com/

---

## 🛠️ Tecnologías y créditos

- **[PySide6 (Qt for Python)](https://www.qt.io/qt-for-python)** — Interfaz gráfica de escritorio
- **[Phosphor Icons](https://phosphoricons.com/)** — Biblioteca de iconos
- **[Arduino CLI](https://arduino.github.io/arduino-cli/)** — Carga de firmware a placas AVR

<p align="center">
  Creado por <strong>José Sánchez (Human Technology)</strong> — México
</p>
