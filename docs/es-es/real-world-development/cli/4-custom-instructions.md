---
title: "Lección 4 - Orientar Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade una norma de documentación y aplícala al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El contexto es fundamental cuando se trabaja con IA generativa. Si una tarea debe hacerse de una manera concreta, esa orientación debe estar disponible para Copilot. Los [archivos de instrucciones][instruction-files] describen qué código quieres y cómo debe estructurarse.

En esta lección:

- explorarás cómo las instrucciones del repositorio llegan al agente;
- actualizarás el archivo de instrucciones;
- comprobarás el efecto de las instrucciones personalizadas.

## Archivos de instrucciones

Los archivos de instrucciones proporcionan contexto y preferencias a Copilot. Hay dos tipos principales:

- `.github/copilot-instructions.md`, que contiene información de nivel de proyecto para todas las solicitudes;
- `.github/instructions/*.instructions.md`, que aporta orientación específica para idiomas, tipos de archivo o tareas.

> [!NOTE]
> Consulta la [referencia de compatibilidad de instrucciones personalizadas][custom-instructions-support] antes de depender de un formato concreto.

## Explora los archivos del proyecto

1. Abre `.github/copilot-instructions.md`.
2. Revisa la descripción del proyecto y las normas de código.
3. Abre `.github/instructions` y busca las instrucciones de Astro, Drizzle y pruebas.
4. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`.
5. Abre `.github/instructions/drizzle.instructions.md` y revisa sus referencias a otros archivos.

## Actualiza las instrucciones

1. En `.github/copilot-instructions.md`, busca la sección **Code formatting guidance**.
2. Añade como último elemento:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

Guarda el archivo.

## Utiliza la nueva orientación

Copilot CLI carga las instrucciones al iniciar una conversación. Después de guardar el cambio:

1. Introduce `/exit` para cerrar la conversación si sigue abierta.
2. Desde la raíz del repositorio y en la rama `game-filters-cli`, ejecuta:

   ```bash
   copilot --resume
   ```

3. Pide a Copilot que aplique la nueva orientación:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Introduce `/diff` y revisa los archivos TypeScript modificados.

## Resumen y próximos pasos

Has explorado cómo Copilot CLI recoge el contexto de los archivos de instrucciones y has aplicado una norma nueva al filtrado.

A continuación, [personalizarás y ejecutarás la habilidad reutilizable quality-checks][next-lesson].

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
