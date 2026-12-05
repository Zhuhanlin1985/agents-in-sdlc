---
title: "Ejercicio 2 - Añadir funcionalidades con el modo agente"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

El modo agente permite que Copilot explore el proyecto, identifique los archivos relevantes, realice cambios coordinados, ejecute pruebas y corrija los errores encontrados.

En este ejercicio:

- utilizarás el modo agente para implementar una funcionalidad;
- revisarás los cambios y las pruebas;
- confirmarás la funcionalidad en el navegador.

## Ejecuta Tailspin Toys

1. Regresa al codespace y asegúrate de estar en `main`.
2. Crea una rama nueva:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. Inicia la aplicación:

   ```bash
   npm run dev
   ```

4. Abre la URL que indique Astro, normalmente `http://localhost:4321`.

> [!NOTE]
> El sitio es una aplicación Astro que consulta una base de datos SQLite mediante Drizzle ORM.

## Implementa el filtrado

1. Abre Copilot Chat y empieza una conversación nueva.
2. Selecciona **Agent** en el menú de agentes.
3. Añade el archivo de instrucciones `ui` como contexto.
4. Envía un mensaje basado en la incidencia del backlog:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. Observa cómo Copilot localiza los archivos, modifica el código y ejecuta las pruebas.
6. Revisa las propuestas y selecciona **Keep** o **Undo** según corresponda.

> [!CAUTION]
> Copilot puede crear una solución probabilista. Revisa siempre el código y el comportamiento.

## Comprueba la funcionalidad

Abre el sitio en el navegador y prueba los filtros por categoría, editor y las combinaciones disponibles. Confirma que se muestran los resultados esperados y que las pruebas pasan.

## Resumen

El modo agente puede implementar cambios coordinados en la interfaz, la capa de datos y las pruebas. A continuación, utilizarás Playwright MCP para verificar el filtrado.

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
