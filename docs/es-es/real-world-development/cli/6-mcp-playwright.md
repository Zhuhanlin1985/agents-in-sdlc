---
title: "Lección 6 - Validar la funcionalidad con Playwright MCP"
description: "Inspecciona o configura Playwright MCP en Copilot CLI y úsalo para explorar la funcionalidad de filtrado en un navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Escribir código no es la única parte del trabajo. También hay que trabajar con datos, servicios externos y automatizaciones que Copilot pueda utilizar. Aquí es donde entran los servidores MCP.

En esta lección:

- comprenderás qué es Model Context Protocol (MCP) y cómo Copilot CLI lo utiliza;
- añadirás el servidor MCP de Playwright si todavía no está disponible;
- pedirás al agente que conduzca un navegador y explore el filtrado.

## Qué es Model Context Protocol (MCP)?

[Model Context Protocol (MCP)][mcp-blog-post] permite a los agentes de IA comunicarse con herramientas y servicios externos. Los servidores MCP funcionan como puente entre Copilot CLI y esos recursos.

Dos servidores habituales son:

- **[Servidor MCP de GitHub][github-mcp]**: proporciona acceso a API para gestionar repositorios, incidencias y solicitudes de incorporación de cambios.
- **[Servidor MCP de Playwright][playwright-mcp-server]**: proporciona automatización de navegador mediante Playwright.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Antes de utilizarlos, revisa el código fuente, verifica el editor y considera las implicaciones de seguridad.

## Añade el servidor MCP de Playwright

Si el servidor MCP de Playwright todavía no está disponible, añádelo.

> [!NOTE]
> Si Playwright MCP ya está configurado en Copilot CLI, omite estos pasos de configuración.

1. Regresa al codespace.
2. Abre el diálogo para añadir un servidor MCP ejecutando:

   ```plaintext
   /mcp add
   ```

3. Como nombre, introduce `playwright` y pulsa <kbd>Tab</kbd>.
4. Confirma el tipo **STDIO** y pulsa <kbd>Enter</kbd>.
5. Pega el siguiente comando:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Pulsa <kbd>Control</kbd>+<kbd>S</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) para guardar.
7. Pulsa <kbd>Esc</kbd> para salir del diálogo.

## Pide a Copilot que explore el filtrado con Playwright

1. Envía este mensaje:

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

2. Observa los pasos que Copilot realiza en el navegador.
3. Lee el informe y confirma que todo se comporta según lo esperado.

## Resumen y próximos pasos

Has utilizado Playwright MCP para explorar el filtrado desde Copilot CLI. A continuación, [crearás un agente personalizado de QA][next-lesson].

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
