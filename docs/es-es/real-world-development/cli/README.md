---
slug: es-es/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Crea, verifica y entrega dos cambios en Tailspin Toys mientras aprendes los modos de Copilot CLI, sus personalizaciones, las herramientas MCP y la automatización de solicitudes de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** ofrece GitHub Copilot en el terminal como asistente de programación con agentes. Explora bases de código, genera código, ejecuta comandos y se conecta a herramientas externas desde la línea de comandos.

El taller sigue un flujo continuo de trabajo en Tailspin Toys:

1. Prepara el proyecto en GitHub Codespaces, instala Copilot CLI y orienta la sesión.
2. Realiza un cambio pequeño en las valoraciones y combina la primera solicitud de incorporación de cambios.
3. Empieza desde la incidencia de filtrado, define el enfoque en modo Plan, constrúyelo en Autopilot y revisa el resultado en modo Interactive.
4. Actualiza las instrucciones del repositorio y aplícalas al trabajo de filtrado.
5. Personaliza la habilidad `quality-checks` y úsala para ejecutar las comprobaciones del proyecto.
6. Añade el servidor MCP de Playwright y úsalo para explorar el filtrado en el navegador.
7. Crea un agente personalizado de aseguramiento de la calidad y úsalo para revisar requisitos, cobertura y evidencia.
8. Revisa el cambio completo y utiliza Agent Merge.
9. Explora comandos de barra útiles para contexto, modelos, uso compartido y delegación opcional a la nube.

## Lecciones

| Lección | Tema | Descripción |
| ------- | ---- | ----------- |
| [0. Requisitos previos][ex0] | Configuración | Crea el repositorio y el codespace |
| [1. Instalación de Copilot CLI][ex1] | Instalación | Instala y autentica Copilot CLI |
| [2. Añadir valoraciones: un cambio rápido][ex2] | Primer cambio | Muestra las valoraciones existentes y combina la primera solicitud de incorporación de cambios |
| [3. Modos de agente: Plan y Autopilot][ex3] | Modos de agente | Planifica desde la incidencia, construye con Autopilot y revisa con Interactive |
| [4. Orientar Copilot con instrucciones personalizadas][ex4] | Contexto | Actualiza las instrucciones y aplícalas al filtrado |
| [5. Personalizar la habilidad de comprobaciones de calidad][ex5] | Comprobaciones repetibles | Explora la habilidad existente, cambia su informe y ejecútalo |
| [6. Validar la funcionalidad con Playwright MCP][ex6] | Observación en navegador | Configura MCP en CLI e inspecciona el comportamiento |
| [7. Crear y usar un agente de QA][ex7] | Requisitos y cobertura | Crea un perfil especializado y reúne la evidencia de verificación |
| [8. Crear y combinar la solicitud de incorporación de cambios][ex8] | Revisión y combinación | Revisa el cambio completo, crea la solicitud y usa Agent Merge |
| [9. Comandos de barra][ex9] | Funciones de CLI | Explora contexto, modelos, uso compartido y delegación opcional |
| [10. Resumen y próximos pasos][ex10] | Resumen | Revisa el flujo de trabajo y los recursos adicionales |
| [Opcional: incorporar Foundry][foundry] | Agentes alojados | Prepara un modelo, despliega un agente conectado al catálogo y conéctalo al sitio |

## Requisitos previos

Antes de asistir al taller, asegúrate de tener:

- [ ] Una cuenta de GitHub con un plan activo de **Copilot Student, Pro, Pro+, Business o Enterprise**
- [ ] Permiso para crear un repositorio y un codespace
- [ ] Conocimientos básicos de terminal o línea de comandos

> [!TIP]
> ¿No tienes un plan de pago? Los estudiantes verificados pueden obtener GitHub Copilot gratis a través de [GitHub Education][student-plan]. El plan **Copilot Student** incluye las funciones utilizadas en este taller.

> [!NOTE]
> Si utilizas Copilot Business o Copilot Enterprise, asegúrate de que tu administrador haya habilitado Copilot CLI.

**[Comienza con los requisitos previos →][ex0]**

[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[student-plan]: https://github.com/education/students
[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
