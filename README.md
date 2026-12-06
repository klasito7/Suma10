# Sumá 10

Juego de parejas de números (tipo Number Match) sin publicidad, con 1000 niveles que van subiendo la dificultad.

- Uní dos números **iguales** o que **sumen 10**, pegados en fila, columna, diagonal o del final de una fila al comienzo de la siguiente.
- Tablero de 6 columnas, Deshacer ilimitado, pistas y "Agregar" limitados por nivel, estrellas.
- Pantalla automática, clara o negra AMOLED.
- Pensado para iPhone (Safari): instalala con **Compartir → Agregar a inicio**. Funciona sin conexión.
- El progreso se guarda en el celular.

## Versiones

Cada cambio sube el número en `index.html` (`VER`) y en `version.json`. La app revisa `version.json` al abrir, al volver a la app y cada 20 minutos; si hay una versión más nueva muestra un cartel que solo se cierra con **Actualizar ahora** (el progreso queda guardado).
