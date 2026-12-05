---
title: "Ejercicio 5 - Supervisión y gestión de agentes"
description: "Supervisa el trabajo de un agente en tiempo real, acepta o rechaza cambios y añade una nueva petición durante la sesión."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Ejercicio anterior: Agentes personalizados][previous-lesson] |
| :-- |

En el modo agente, Copilot puede explorar el código, crear cambios, ejecutar comandos y presentar resultados en tiempo real. Cada edición aparece en el chat junto a su diff.

En este ejercicio:

- supervisarás el trabajo del agente de accesibilidad;
- revisarás y aceptarás las ediciones propuestas;
- orientarás la sesión para añadir un modo claro.

## Supervisa el progreso

1. Regresa a Copilot Chat.
2. Revisa las lecturas de archivos, las ediciones y los comandos ejecutados.
3. En cada diff, selecciona **Keep** para aceptar el cambio o **Undo** para revertirlo.
4. Abre el indicador **Files changed** para ver el conjunto completo de archivos modificados.

> [!NOTE]
> Si una herramienta solicita permiso para ejecutar un comando, revisa la petición y aprueba solo si te resulta segura.

## Añade el modo claro

Envía un mensaje de seguimiento en la misma conversación:

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

Revisa cada diff nuevo y utiliza **Keep** o **Undo**. Puedes detener la sesión con **Stop** si el agente toma una dirección no deseada.

## Revisa el conjunto de cambios

1. Abre la vista **Control de código fuente**.
2. Revisa todos los archivos modificados.
3. Confirma que se mantienen atributos ARIA, navegación mediante teclado, HTML semántico y persistencia en almacenamiento local.
4. Confirma y publica los cambios en el siguiente ejercicio.

## Resumen

Has supervisado y dirigido una sesión activa, aceptando o rechazando cambios y ampliando el alcance sin perder el contexto.

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
