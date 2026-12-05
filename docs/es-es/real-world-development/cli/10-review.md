---
title: "Lección 10 - Resumen y próximos pasos"
description: "Recapitula el flujo de trabajo de Copilot CLI, las dos solicitudes de incorporación de cambios, las personalizaciones reutilizables y los recursos adicionales."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI en un flujo continuo de Tailspin Toys:

- preparaste un codespace e instalaste Copilot CLI;
- añadiste valoraciones y combinaste una solicitud;
- definiste el enfoque de filtrado en Plan, lo construiste en Autopilot y lo revisaste en Interactive;
- utilizaste instrucciones personalizadas y la habilidad `quality-checks`;
- validaste el filtrado con Playwright MCP;
- creaste un agente personalizado de QA;
- revisaste el cambio completo y autorizaste Agent Merge;
- exploraste comandos de barra para contexto, modelos, uso compartido y delegación.

## Buenas prácticas

El contexto y las herramientas que proporcionas determinan el trabajo de Copilot. Reutiliza las instrucciones, habilidades, agentes personalizados y servidores MCP, y ajústalos a las necesidades del equipo.

Empareja el modo y el modelo con la tarea:

- usa **Plan** para acordar el enfoque;
- usa **Interactive** para cambios donde quieras mantenerte en el ciclo;
- usa **Autopilot** para tareas acotadas;
- elige modelos más rápidos para cambios rutinarios y modelos con más capacidad para trabajo complejo.

Define claramente qué quieres construir, por qué y cómo. Describe los requisitos y las comprobaciones antes de pedir cambios.

## Más por explorar

- `/review` para analizar cambios con el agente de revisión;
- `/rubber-duck` para explorar un problema;
- `/fleet` para ejecutar subtareas independientes en paralelo;
- `/worktree` para aislar una tarea;
- `/delegate` para enviar trabajo al agente en la nube.

## Próximos pasos

La mejor manera de mejorar con cualquier herramienta es seguir utilizándola y compartir lo aprendido con tu equipo.

- Explora el taller de [VS Code](../../vscode/).
- Explora el taller de la [aplicación GitHub Copilot](../../app/).
- Explora el taller del [agente en la nube](../../cloud/).
- Continúa con la serie opcional [Foundry Backer Concierge](../8-foundry-agent/).

[previous-lesson]: ../9-cli-power-tools/
