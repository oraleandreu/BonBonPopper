# Bonbon Popper

Juego de romper ladrillos hecho en **Godot 3** (GDScript) para el Retro Game Dev Challenge, una gamejam de Platzi, y publicado en itch.io. Mueves la paleta para que la pelota rompa los ladrillos: cada uno da 100 puntos y empiezas con 5 vidas.

## Cómo abrirlo

1. Abre Godot 3 e importa `project.godot`.
2. Pulsa **F5**. La escena principal es `Main.tscn`, que empieza con la pantalla de bienvenida.

## Controles

| Acción | Tecla |
|---|---|
| Mover la paleta | Flecha izquierda y flecha derecha |

## Exportar

`export_presets.cfg` trae un preajuste **HTML5** para la versión web.

## Archivos

| Archivo | Qué es |
|---|---|
| `Main.tscn` / `Main.gd` | Escena principal: puntos y vidas |
| `Welcome.tscn` / `Welcome.gd` | Pantalla de bienvenida con el botón Start |
| `Game.tscn` / `Game.gd` | La partida: coloca los ladrillos y reinicia la pelota |
| `Player`, `Ball`, `Brick` | La paleta, la pelota y los ladrillos |
| `GameOverScreen.tscn` | Pantalla de Game Over |
