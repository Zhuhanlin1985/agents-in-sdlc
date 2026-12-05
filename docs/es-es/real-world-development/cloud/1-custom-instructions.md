---
title: "Ejercicio 1: Instrucciones personalizadas"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Requisitos previos][previous-lesson] · [Siguiente ejercicio: Agente en la nube →][next-lesson]

El contexto es fundamental cuando se trabaja con IA generativa. Cuando una tarea debe realizarse de una manera concreta, la orientación debe estar disponible para Copilot. Los [archivos de instrucciones][instruction-files] explican qué quieres que haga Copilot y cómo debe hacerlo.

En este ejercicio:

- explorarás cómo las instrucciones del repositorio llegan al agente;
- añadirás una norma nueva en `.github/copilot-instructions.md`.

## Archivos de instrucciones

Los archivos de instrucciones permiten proporcionar contexto y preferencias al código generado por Copilot.

- `.github/copilot-instructions.md` contiene instrucciones para todo el repositorio y se aplica a todas las solicitudes.
- `.github/instructions/*.instructions.md` contiene instrucciones para tipos de archivos, idiomas o tareas concretas.

> [!NOTE]
> Las instrucciones de los IDE también pueden afectar al completado de código y al modo de chat. El agente en la nube utiliza las instrucciones del repositorio cuando trabaja desde una rama.

## Explora los archivos de instrucciones del proyecto

1. Abre `.github/copilot-instructions.md`.
2. Revisa la sección **Code formatting requirements** y los estándares del proyecto.
3. Abre `.github/instructions` y examina las instrucciones disponibles para Astro, Drizzle y las pruebas.
4. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`.

## Añade una norma al repositorio

1. Crea una rama nueva:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Abre `.github/copilot-instructions.md`.
3. Debajo de **Code formatting requirements**, añade:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda el archivo y confirma los cambios:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   git push -u origin custom-instructions-cloud
   ```

5. Crea una solicitud de incorporación de cambios desde `custom-instructions-cloud` hacia `main` y combínala. El agente en la nube leerá estas instrucciones desde la rama configurada en cada incidencia.

> [!TIP]
> Los archivos de instrucciones son activos normales del repositorio. Confirma y combina el cambio para que todas las ramas principales puedan utilizarlo.

## Resumen

Has añadido una norma nueva para comentarios TSDoc y cabeceras de archivo. El agente en la nube tendrá esta información cuando trabajes con incidencias posteriores.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/reference/custom-instructions-support
