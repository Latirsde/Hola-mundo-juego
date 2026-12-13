# Hola mundo — Chronicles of Aethelgard

[![Engine: GDevelop 5.6.289](https://img.shields.io/badge/GDevelop-5.6.289-blue.svg)](https://gdevelop.io/)
[![Platform: Windows Desktop / Web](https://img.shields.io/badge/Platform-Windows%20%7C%20HTML5-lightgrey.svg)]()
[![Status: Complete Prototype](https://img.shields.io/badge/Status-100%25%20Functional-brightgreen.svg)]()

Prototipo funcional de videojuego de plataformas en 2D desarrollado en **GDevelop 5.6.289** como proyecto de evaluación académica. Implementa un mundo de fantasía dividido en dos niveles de 10 pantallas cada uno, efecto *Parallax* multicapa con niebla en movimiento continuo, físicas de plataformas sólidas y atravesables, 3 clases de NPCs con comportamientos diferenciados, sistema de *checkpoints* persistentes, diseño sonoro dinámico por superficie y velocidad, y transición cinemática entre niveles.

---

## 1. Ficha del Proyecto y Concepto Lúdico

* **Género:** Plataformas 2D / Fantasía y Aventura.
* **Resolución Nativa:** 1280 × 720 px (16:9 HD).
* **Extensión de Mundo:** 2 niveles de 10 pantallas horizontales continuas cada uno (~12.800 px en el eje X por nivel).
* **Público Objetivo:** Jugadores mayores de 10 años que buscan desafíos de precisión y progresión narrativa.
* **Sinopsis:** Eldrin, caballero protector de Aethelgard, debe atravesar el *Bosque de las Sombras* (Nivel 1) y descender a las *Ruinas* (Nivel 2) para recolectar las Runas Primordiales y restablecer el equilibrio en el reino.

---

## 2. Características y Mecánicas Implementadas

* **Diseño del Mundo, Gráficos y Parallax Multicapa:**
  * Escenarios temáticos organizados en 5 capas independientes: `Fondo_Lejano` (`0.2x`), `Fondo_Medio` (`0.5x`), `Fondo_Cercano` (`0.8x`), capa base (`1.0x`) y `UI` para mantener fijo el HUD durante el desplazamiento de cámara.
  * Sincronización vertical de cámara (`CameraY("", 0)`) en las capas de fondo para evitar desfases al saltar o cambiar de altura.
  * Niebla ambiental con desplazamiento continuo horizontal (`XOffset` mediante `TimeDelta()`): en `Nivel1_Bosque` se combina `Parallax_Medio_Bosque` (`Fondo_Medio`), `Parallax_Cercano_Fog` (`- 35 * TimeDelta()` en `Fondo_Cercano`) y arbustos decorativos (`Parallax_Cercano_Bosque` a `Parallax_Cercano_Bosque5`) anclados en la capa base; en `Nivel2_Ruinas` operan dos planos de niebla (`Parallax_Lejano_Fog2` a `- 15 * TimeDelta()` en `Fondo_Medio` y `Parallax_Cercano_Fog` a `- 35 * TimeDelta()` en `Fondo_Cercano`).
  * Avatar jugable con máquina de estados de animación (`Idle`, `Run`, `Jump`, `Fall`), escala de velocidad `1.4x` al correr y volteo horizontal dinámico.
* **Interacción y Mecánicas de Juego (3 Tipos de NPCs):**
  * **NPC 1 — Golem Sombrío (Terrestre):** Patrullaje autónomo delimitado por topes invisibles. Inflige daño por contacto lateral y es eliminado al caer sobre él (generando rebote y `+50` puntos).
  * **NPC 2 — Espectro Alado (Aéreo):** Centinela volador con desplazamiento oscilatorio vertical continuo.
  * **NPC 3 — Sabio Eldar (Aliado Pacífico):** Detección por proximidad (`<= 130 px`), indicador visual flotante (`E`) y cuadro de diálogo narrativo que desbloquea el portal de salida (`+100` puntos).
  * **Entorno y Supervivencia:** Plataformas sólidas (`Plataforma_Tierra`), plataformas atravesables (*Jumpthru* `Plataforma_Mistica` con transparencia `.png`), carrera (*sprint*) con la tecla `Z` (`MaxSpeed` de `350` a `520`), runas coleccionables (`+10` puntos), tótems de *checkpoint* mediante variables globales de coordenadas, sensor invisible de caída al vacío (`Zona_Muerte` con opacidad `0`) y gestión de vidas persistentes entre escenas.
* **Sonido y Ambientación:**
  * Música ambiental en bucle dedicada por nivel en el canal `2` (`Ambient Bongos.aac` a volumen `35` en `Nivel1_Bosque` y `Sea Of Sound.ogg` a volumen `30` en `Nivel2_Ruinas`).
  * Temporizador dinámico (`TimerPasos`) gobernado por la variable de escena `IntervaloPasos` (`0.38 s` caminando y `0.22 s` al correr con `Z`) para sincronizar las pisadas únicamente al desplazarse sobre el suelo.
  * Pisadas diferenciadas por superficie mediante detección puntual bajo el personaje (`Avatar.CenterX()`, `Avatar.BoundingBoxBottom() + 4`): `Jump_Land_02.wav` sobre `Plataforma_Tierra` y `Jump_Start_02.wav` sobre `Plataforma_Mistica`, con modulación dinámica de tono (*pitch*) según `Avatar.PlatformerObject::CurrentSpeed()`.
  * Efectos sonoros dedicados para salto, recolección de runas, activación de *checkpoints*, diálogos, derrota de enemigos y daño.
* **Estructura y Transiciones entre Niveles:**
  * Flujo completo de escenas: `Nivel1_Bosque`, `TransicionCinematica`, `Nivel2_Ruinas`, `GameOver` y `Victoria`.
  * Transición narrativa automatizada mediante video entre el Nivel 1 y el Nivel 2.
  * Botón interactivo `Btn_Reiniciar` en `GameOver` (activado al liberar el clic izquierdo con el cursor sobre el botón) que restablece `Vidas = 3`, `Puntaje = 0`, `CheckpointX = 115`, `CheckpointY = 527` y `MisionSabioCumplida = False` antes de volver a `Nivel1_Bosque`.

---

## 3. Estructura del Repositorio

```text
Hola-mundo-juego/
├── .gitignore
├── README.md
├── Hola mundo.json            # Archivo principal de configuración y lógica de GDevelop
└── assets/                    # Recursos multimedia (sprites, texturas, audio y cinemática)
```

---

## 4. Requisitos y Ejecución del Proyecto

### Requisitos Previos
* **GDevelop Desktop:** Versión `5.6.289` (Windows 10/11).

### Instrucciones de Ejecución
1. Clona este repositorio o descárgalo desde el botón verde **Code > Download ZIP**:
   ```bash
   git clone [https://github.com/Latirsde/Hola-mundo-juego.git](https://github.com/Latirsde/Hola-mundo-juego.git)
   ```
2. Abre **GDevelop**.
3. Selecciona **"Open a project"** y carga el archivo `Hola mundo.json`.
4. Selecciona la escena inicial (`MenuPrincipal` o `Nivel1_Bosque`) y presiona el botón **Preview** en la barra superior.

---

## 5. Mapeo de Controles

| Tecla / Acción | Función en Juego |
| :--- | :--- |
| `Flecha Izquierda` / `A` | Desplazamiento hacia la izquierda (con efecto espejo en el sprite). |
| `Flecha Derecha` / `D` | Desplazamiento hacia la derecha. |
| `Z` (mantener) | Carrera (*sprint*): aumenta la velocidad máxima, acelera la animación y acorta el intervalo de pisadas. |
| `Espacio` | Salto. |
| `E` | Interactuar con el Sabio Místico (en rango de proximidad). |

## 6. Adicional

Nyan Cat!
