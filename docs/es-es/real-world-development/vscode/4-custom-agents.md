---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Los [agentes personalizados][custom-agents] permiten crear asistentes especializados para tareas concretas dentro del flujo de desarrollo. Se definen mediante archivos Markdown en `.github/agents/` y pueden incluir instrucciones, prácticas recomendadas y conocimientos de dominio.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Prueba, revisa e itera hasta que se adapte al entorno.

## Escenario

Tailspin Toys quiere mejorar el contraste del tema oscuro y añadir un modo de alto contraste configurable.

En este ejercicio:

- revisarás el agente personalizado de accesibilidad;
- usarás ese agente en Copilot Chat.

## Revisa el agente de accesibilidad

1. Crea una rama nueva desde `main`:

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. Abre `.github/agents/accessibility.md`.
3. Revisa el frontmatter `name` y `description`.
4. Examina las responsabilidades principales, las prácticas de accesibilidad, los ejemplos y los errores comunes.

> [!CAUTION]
> Los campos `name` y `description` son obligatorios en el frontmatter de los agentes personalizados.

## Utiliza el agente en Copilot Chat

1. Abre Copilot Chat y selecciona **New Chat**.
2. Abre el menú de agentes y selecciona **Accessibility agent**.
3. Envía el siguiente mensaje:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. Revisa las modificaciones propuestas antes de aceptarlas.

## Resumen

Los agentes personalizados permiten convertir estándares especializados del equipo en perfiles reutilizables.

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
