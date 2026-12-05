---
title: "Ejercicio 5: Iteración sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Ejercicio anterior: Gestión de agentes][previous-lesson] |
| :-- |

## Revisa el trabajo generado

Revisa los cambios de código y solicita ajustes cuando sea necesario. La combinación debe seguir el proceso normal de DevOps y los controles de seguridad del equipo.

## Revisa la documentación

1. Abre la solicitud de incorporación de cambios que añade documentación.
2. Selecciona **Files changed** y revisa los comentarios TSDoc y las cabeceras de archivo.
3. Aprueba los flujos de trabajo si están a la espera de autorización.
4. Confirma que las comprobaciones del proyecto pasan.

## Solicita cambios

Puedes mencionar a `@copilot` en un comentario o en una línea concreta del código para pedir otra sesión de actualización.

Ejemplos:

- Añade cabeceras de comentario a los archivos de código.
- Añade comentarios TSDoc a los archivos TypeScript y Astro.
- Crea un README que describa la estructura de la aplicación Astro.

Después, revisa el nuevo commit y continúa iterando hasta que el cambio esté listo.

## Revisa la funcionalidad de juegos relacionados

Abre la solicitud de incorporación de cambios correspondiente y confirma que:

- el ayudante de acceso a datos devuelve juegos de la misma categoría;
- se excluye el juego actual;
- se muestra la sección **Related games**;
- existe el caso sin juegos relacionados;
- las pruebas unitarias cubren el ayudante.

## Revisa las funciones de accesibilidad

Revisa la solicitud de incorporación de cambios creada por el agente de accesibilidad y comprueba el modo de alto contraste, el modo claro, el almacenamiento local y los atributos ARIA.

## Resumen

El agente en la nube admite una revisión iterativa. Utiliza comentarios precisos, revisa cada commit y conserva la autorización humana para combinar las solicitudes de incorporación de cambios.

[previous-lesson]: ../4-managing-agents/
