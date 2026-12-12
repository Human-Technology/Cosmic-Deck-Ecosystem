<p align="right">
  🌐 <a href="../getting-started.md">English</a> | <strong>Español</strong> · <a href="../../README.es.md">← Volver al README</a>
</p>

# 🚀 Guía de Inicio Rápido — Cosmic Deck v1.0 (Community Edition)

Bienvenido a **Cosmic Deck v1.0**. En menos de 10 minutos tendrás tu Arduino funcionando como macro pad de 45 acciones en Windows.

---

## 🧩 Requisitos previos

- **PC:** Windows 10 u 11 (64-bit) con puerto USB disponible
- **Hardware:** **Arduino Uno**, **Arduino Nano** *(New Bootloader verificado)* o **Arduino Mega 2560** cableado según **[docs/es/community-wiring.md](community-wiring.md)**
- **Instalador:** descarga **Cosmic Deck v1.0** desde **[cosmicdeck.algoritmox86.com](https://cosmicdeck.algoritmox86.com/)**

> **Importante:** cierra el Monitor Serie de Arduino IDE (o cualquier otro programa que use el puerto COM) antes de conectar tu placa en Cosmic Deck.

---

## 🖥️ Paso 1 — Instala y abre Cosmic Deck

Ejecuta el instalador `CosmicDeck-1.0.0-setup.exe`. No requiere Python, Arduino IDE ni permisos de administrador (se instala en tu carpeta de usuario).

Al abrir la aplicación verás la interfaz principal:

<p align="center">
  <img src="../../assets/cosmic_deck.png" alt="Interfaz principal de Cosmic Deck v1.0" width="750" />
</p>

### Zonas principales
- **Barra superior:** selector de perfil, etiqueta `Edición Community`, estado de conexión, selector de puerto COM, botón de refrescar puertos, botón **Conectar** y botón de **Mini-Grid (PiP)**.
- **Cuadrícula central (`3 × 3`):** los 9 botones físicos y los **5 espacios (capas)** en la parte inferior.
- **Panel derecho:** editor del botón seleccionado (nombre, icono y acción).

---

## 🔌 Paso 2 — Conecta tu Arduino y flashea el firmware

<p align="center">
  <img src="../../assets/arduino_firmware.gif" alt="Flasheo integrado en Cosmic Deck" width="750" />
</p>

1. Conecta tu Arduino por USB.
2. Si no aparece el puerto, pulsa el botón de **refrescar puertos** y elige tu puerto `COM`.
3. Pulsa **Conectar**.
4. **Primera vez (placa sin firmware Cosmic Deck):**
   - La app detectará que el Arduino aún no tiene el firmware y te pedirá **elegir explícitamente tu placa y bootloader** (Uno, Nano New Bootloader, Nano Old Bootloader o Mega 2560) y **confirmar antes de grabar**.
   - Si cancelas, no se escribe nada en la placa.
   - Si confirmas, Cosmic Deck carga el firmware integrado automáticamente (sin necesidad de Arduino IDE) y completa la conexión.
5. Cuando el indicador cambie a **Conectado** (verde), tu macro pad está listo.

> 💡 **Consejo para Arduino Nano / clones CH340:** el chip USB CH340 no identifica qué bootloader trae tu placa. Si tu Nano es reciente suele usar **New Bootloader**; si falla la carga, selecciona **Old Bootloader** y reintenta.

---

## 🎛️ Paso 3 — Domina los 5 espacios (45 acciones por perfil)

Cosmic Deck v1.0 te ofrece **5 capas (espacios) por perfil**, multiplicando tus 9 botones físicos a **45 asignaciones**:

- Haz clic en **Espacio 1 .. 5** (o pulsa tus botones físicos **`A0` / `A1`**) para cambiar de capa en **bucle circular (`1 ↔ 5`)**.
- Haz **clic derecho** sobre el nombre de un espacio para renombrarlo (por ejemplo: *Multimedia*, *Apps*, *Edición*, *Chat*, *Sistema*).
- También puedes asignar a cualquier botón la acción **Cambiar de espacio** (`Ir al espacio`, `Espacio siguiente` o `Espacio anterior`).

<p align="center">
  <img src="../../assets/cosmic_deck_space_2.gif" alt="Cambio de espacios en Cosmic Deck" width="750" />
</p>

---

## 📁 Paso 4 — Gestiona tus perfiles (ilimitados)

En Cosmic Deck v1.0 puedes crear **todos los perfiles que necesites** (por programa o flujo de trabajo: *OBS*, *Blender*, *VS Code*, *Oficina*):

1. Haz **clic derecho** sobre el selector de perfil (arriba a la izquierda).
2. Elige **Crear nuevo perfil...**, **Renombrar perfil actual...** o **Eliminar perfil actual...** *(el perfil `default` siempre se conserva como respaldo)*.
3. Cada perfil guarda automáticamente sus 45 botones, nombres de espacios e iconos en tu equipo (`%LOCALAPPDATA%\CosmicDeck`).

<p align="center">
  <img src="../../assets/cosmic_deck_profiles.gif" alt="Gestión de perfiles en Cosmic Deck" width="750" />
</p>

---

## ⚙️ Paso 5 — Configura botones, iconos y macros

1. Haz clic en cualquier botón de la cuadrícula para abrir el panel **Editar botón** *(seleccionar un botón en pantalla solo lo edita, nunca ejecuta su acción)*.
2. Activa la casilla **Activar botón**, escribe un nombre y opcionalmente elige un icono desde **Seleccionar icono...** (biblioteca integrada o imagen personalizada).
3. Elige un **Tipo de acción**:
   - **Tecla / atajo** (`Ctrl+C`, `Win+Shift+S`, teclas de función, etc.)
   - **Escribir texto** (plantillas, snippets, comandos o mensajes frecuentes)
   - **Control multimedia** (`Reproducir / pausar`, `Detener`, `Siguiente`, `Anterior`, `Volumen +/-`, `Silenciar`)
   - **Tomar captura de pantalla**
   - **Ejecutar programa** / **Abrir URL**
   - **Cambiar de espacio** (`Ir al espacio`, `Espacio siguiente`, `Espacio anterior`)
   - **Macro (secuencia de acciones)**

<p align="center">
  <img src="../../assets/cosmic_deck_button.gif" alt="Edición de botones en Cosmic Deck" width="750" />
</p>

### ⌨️ Editor y grabador de macros
Al elegir **Macro → Configurar macro...** puedes:
- **Grabar en vivo** teclado, combinaciones, texto y pausas reales (pulsa **`Esc`** para detener la grabación; `Esc` no se guarda como paso).
- **Añadir pasos manuales**, incluidos **clics, movimiento relativo y rueda de ratón** *(el ratón se añade manualmente para mantener macros limpias y predecibles)*.
- **Cancelar al instante una macro en ejecución:** pulsa la tecla física **`Esc`** desde cualquier ventana o haz clic en **Detener macro (Esc)** en la barra inferior.

---

## 🪟 Paso 6 — Mini-Grid flotante (PiP) y bandeja del sistema

- Activa el botón **Mini-Grid (PiP)** en la barra superior derecha.
- Al cerrar la ventana principal con la `X`, **Cosmic Deck sigue activo en la bandeja del sistema** y muestra el panel flotante compacto con tus 9 botones y la capa activa `1..5` (puedes arrastrarlo a cualquier esquina).
- Para volver a abrir la ventana haz clic en el icono de **Cosmic Deck** en la bandeja del sistema.
- Para cerrar el programa por completo, haz **clic derecho en el icono de la bandeja → Salir**.

> **Recuerda:** la app debe permanecer abierta (o en la bandeja del sistema) para que tu Arduino ejecute las acciones.

---

## 🧪 Solución de problemas frecuentes

- **No aparece ningún puerto COM o no conecta:**
  - Verifica que el cable USB sea de datos y que instalaste el driver correspondiente (p. ej. **CH340** en clones).
  - Cierra Arduino IDE u otras apps que puedan tener ocupado el puerto serie.
- **El botón físico no responde:**
  - Confirma que la casilla **Activar botón** esté marcada y que estás en la capa correcta.
  - Revisa el cableado de la matriz `D2–D4 × D5–D7` y `A0`/`A1` en **[docs/es/community-wiring.md](community-wiring.md)**.
- **La macro sigue corriendo o quiero cancelarla rápido:**
  - Pulsa **`Esc`** en tu teclado físico (funciona incluso si tienes otra aplicación enfocada).
- **Falla la carga del firmware en un Arduino Nano:**
  - Prueba alternar entre **Nano (New Bootloader)** y **Nano (Old Bootloader)** en el diálogo de selección.
- **Actualizaciones:**
  - Cosmic Deck verifica actualizaciones de forma segura con firma ECDSA y te avisa si hay una versión nueva; al aceptar, abre la página oficial de descarga en tu navegador (nunca descarga ni instala archivos por su cuenta).

---

## 💬 Ayuda y comunidad

- 🔌 **Diagramas y pines DIY:** [docs/es/community-wiring.md](community-wiring.md)
- 🐛 **Reportar bugs o sugerencias:** [GitHub Issues](https://github.com/Human-Technology/Cosmic-Deck-Ecosystem/issues)
- 💬 **Comunidad Telegram:** [Unirse al grupo](https://t.me/+qKxLbYER3bM4YTJh)
- 📧 **Soporte:** contactojosesanchezdev@gmail.com
- 🌐 **Web oficial:** https://cosmicdeck.algoritmox86.com/

Creado por **José Sánchez (Human Technology)** — México
