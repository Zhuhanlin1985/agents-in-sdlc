---
title: "Lección 7 - Crear y utilizar un agente de QA"
description: "Crea un agente personalizado de QA que combine requisitos de la incidencia, la habilidad quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ya has utilizado la habilidad `quality-checks` y Playwright MCP. Ahora reunirás esas capacidades en un agente personalizado con un proceso de QA claramente definido.

En esta lección:

- explorarás cómo un agente personalizado utiliza instrucciones, habilidades y herramientas MCP;
- crearás e inspeccionarás un perfil reutilizable de aseguramiento de la calidad;
- seleccionarás el agente de QA y revisarás sus resultados frente a la incidencia.

## Crea el perfil de QA

1. Confirma que la conversación de filtrado está en modo Interactive.
2. Pide al agente predeterminado que cree el perfil:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Inspecciona el perfil

1. Introduce `/diff` y abre `.github/agents/qa.agent.md`.
2. Lee el frontmatter y confirma que `description` está presente.
3. Revisa las instrucciones y verifica que QA comprueba requisitos, sigue las instrucciones, ejecuta la habilidad y utiliza Playwright MCP.
4. Confirma que solicita permiso antes de cambiar código, que no confirma cambios ni abre solicitudes de incorporación de cambios y que aporta evidencia.

## Ejecuta QA contra la incidencia

1. Reanuda la conversación de filtrado y activa el agente:

   ```plaintext
   /agent QA
   ```

2. Pide al agente que revise la funcionalidad:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. Lee el informe y decide si la funcionalidad está lista para abrir una solicitud de incorporación de cambios.

## Resumen y próximos pasos

Has añadido un perfil especialista reutilizable y has revisado su trabajo. A continuación, [reunirás todo en una solicitud de incorporación de cambios y usarás Agent Merge][next-lesson].

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
