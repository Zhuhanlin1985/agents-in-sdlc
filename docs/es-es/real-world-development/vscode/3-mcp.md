---
title: "Ejercicio 3 - Probar la funcionalidad con el servidor MCP de Playwright"
description: "Añade Playwright MCP a VS Code y usa Copilot para probar el filtrado en un navegador."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Modo agente][previous-lesson] · [Siguiente ejercicio: Agentes personalizados →][next-lesson]

Antes de abrir una solicitud de incorporación de cambios, tienes que confirmar que el filtrado funciona en el navegador. Conectarás el servidor MCP de Playwright y dejarás que Copilot lo pruebe.

## Qué es Model Context Protocol (MCP)?

Model Context Protocol (MCP) permite que Copilot comunique con herramientas y servicios externos. Un servidor MCP proporciona herramientas y recursos que el agente puede utilizar.

![Diagrama del modo agente y sus conexiones con contexto, LLM y herramientas MCP](../../../_images/ex1-mcp-diagram.png)

## Revisa la configuración MCP

El archivo `.vscode/mcp.json` configura los servidores disponibles en el espacio de trabajo.

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    }
  }
}
```

## Añade Playwright MCP

Añade el servidor `playwright` junto a `github`:

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

Guarda el archivo. VS Code solicitará confianza la primera vez que Copilot utilice el servidor.

> [!NOTE]
> Si falta el navegador, pide a Copilot que ejecute `npx playwright install chromium`.

## Prueba el filtrado

Con el servidor conectado y la aplicación ejecutándose, envía a Copilot:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Revisa el resumen frente a los criterios de aceptación. Si algo no funciona, pide a Copilot que corrija el código antes de abrir la solicitud de incorporación de cambios.

## Publica la rama y crea la solicitud

1. Abre el panel **Control de código fuente** y revisa los cambios.
2. Añade los cambios y genera un mensaje de confirmación.
3. Selecciona **Publicar** para enviar la rama.
4. Pide a Copilot que cree la solicitud de incorporación de cambios para la rama actual y la asocie con la incidencia correspondiente.

> [!IMPORTANT]
> No combines la solicitud todavía.

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
