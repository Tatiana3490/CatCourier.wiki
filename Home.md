# MiJuego - Juego 2D en LibGDX

**MiJuego** es un videojuego 2D desarrollado en Java con **LibGDX**, en el que el jugador debe superar varios niveles recogiendo paquetes, esquivando enemigos y aprovechando aliados con diferentes habilidades.

---

## Objetivo del juego
Recoger todos los paquetes de cada nivel evitando ser eliminado por los enemigos.  
El jugador dispone de 2 toques de vida (o un escudo temporal) antes de que termine la partida.

---

##  Características principales
- **4 niveles jugables** con escenarios y disposición de objetos diferente.
- **Sistema de energía y golpes** (barra de vida: 100 → 50 → 0).
- **Enemigos con diferentes IA**:
  - *EnemyWalker*: patrulla de lado a lado.
  - *EnemyFlyer*: vuela verticalmente.
  - *EnemyJumper*: salta periódicamente.
  - *EnemyDog*: persigue al jugador si está cerca.
  - *EnemyMouse*: se mueve en zig-zag.
  - *EnemyCheese*: explota al acercarse.
- **Aliados con habilidades especiales**:
  - *AllyHealer*: restaura energía.
  - *AllyShield*: activa escudo temporal.
  - *AllyScoreBonus*: añade puntos extra.
- **Contador de puntuación total acumulada** a lo largo de todos los niveles.
- **Música y efectos de sonido** (con opción de desactivar).
- **HUD** que muestra puntuación, energía, nivel y paquetes recogidos.

---

##  Controles
| Acción         | Tecla |
|----------------|-------|
| Mover izquierda | ← o A |
| Mover derecha   | → o D |
| Saltar          | Espacio |
| Salir del juego | ESC |

---

##  Cómo ejecutar
### 1. Desde IDE (IntelliJ / Eclipse)
- Clonar el repositorio.
- Ejecutar la clase `Lwjgl3Launcher` (o `DesktopLauncher` según versión).

### 2. Desde JAR
- Construir el proyecto con Gradle:
```bash
gradlew lwjgl3:jar
