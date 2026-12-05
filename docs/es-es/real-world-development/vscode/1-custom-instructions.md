---
title: "Ejercicio 1 - Instrucciones personalizadas"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Requisitos previos][previous-lesson] · [Siguiente ejercicio: Modo agente →][next-lesson]

El contexto es fundamental cuando se trabaja con IA generativa. Los [archivos de instrucciones][instruction-files] permiten explicar qué quieres que haga Copilot y cómo debe hacerlo.

En este ejercicio:

- explorarás las instrucciones del repositorio;
- generarás una primera versión del ayudante de editores;
- añadirás una norma nueva para comentarios TSDoc;
- volverás a ejecutar el mismo mensaje y compararás el resultado.

## Explora las instrucciones

1. Abre `.github/copilot-instructions.md`.
2. Revisa las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`.
4. Abre `.github/instructions/drizzle.instructions.md` y revisa las referencias a otras instrucciones.

## Crea una rama

1. Vuelve al codespace.
2. Abre una terminal y crea una rama nueva:

   ```bash
   git checkout -b custom-instructions
   ```

## Ejecuta el mensaje antes de cambiar las instrucciones

1. Abre `src/lib/publishers.ts`.
2. Selecciona **Agent** en el menú de Copilot Chat.
3. Envía este mensaje:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Copilot explorará el proyecto y propondrá cambios.
5. Observa si el archivo contiene comentarios TSDoc y una cabecera de archivo.

> [!CAUTION]
> Copilot es probabilista. Puede incluir documentación aunque todavía no se haya añadido la norma.

## Añade una norma nueva

1. Abre `.github/copilot-instructions.md`.
2. Añade al final de **Code formatting requirements**:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

3. Guarda el archivo.

## Vuelve a ejecutar el mensaje

1. Inicia un chat nuevo.
2. Selecciona de nuevo el archivo `src/lib/publishers.ts`.
3. Envía el mismo mensaje que antes.
4. Revisa la cabecera del archivo y el comentario TSDoc de la función.

> [!TIP]
> Si el resultado no incorpora la norma, añade una instrucción más concreta al archivo de instrucciones y vuelve a ejecutar el mensaje.

## Confirma y combina

1. Comprueba los cambios con `git status`.
2. Añade y confirma los archivos modificados:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   git push -u origin custom-instructions
   ```

3. Crea una solicitud de incorporación de cambios y combínala en `main`.

## Resumen

Has observado cómo las instrucciones personalizadas afectan al código generado y has aplicado una nueva norma al repositorio.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
