# not_taskbar

Muestra varias tareas por jugador con progreso, tiempo e iconos. Aprende a actualizar una tarea y a liberar su espacio al terminar.

## Documentación

- [Instalación y ejemplos en Pawn](https://github.com/by-not/not_taskbar/wiki/Guia)
- [Cambios, migración y pruebas](https://github.com/by-not/not_taskbar/wiki/Cambios)
- [Referencia en español](https://github.com/by-not/not_taskbar/blob/main/README.es.md) · [English README](https://github.com/by-not/not_taskbar/blob/main/README.md)

## Mejoras de esta versión

- La actualización de la descripción omite los textos idénticos. Si se conserva la altura se cambia únicamente la cadena.
- Cuando cambia el número de líneas se reconstruyen la barra afectada y las anteriores que necesitan moverse.
- Se reutiliza `progress2` si el proyecto ya lo incluye.
