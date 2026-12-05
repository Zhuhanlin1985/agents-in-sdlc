---
title: "Ejercicio 3: Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Los [agentes personalizados][custom-agents] permiten crear asistentes especializados para tareas concretas. Se definen mediante archivos Markdown en `.github/agents/` y pueden incluir instrucciones, conocimientos de dominio y patrones de trabajo reutilizables.

## Revisa el agente de accesibilidad

El taller incluye un agente personalizado de accesibilidad. Abre `.github/agents/accessibility.md` y revisa:

- los campos `name` y `description`;
- las responsabilidades principales;
- las mejores prácticas de accesibilidad;
- los ejemplos de código;
- los errores frecuentes que debe evitar.

> [!CAUTION]
> Los campos `name` y `description` son obligatorios en el frontmatter del agente.

## Crea y asigna una incidencia

1. Abre el repositorio y crea una incidencia titulada `Add high contrast mode to website`.
2. Solicita un modo de alto contraste configurable que se guarde en el almacenamiento local del navegador.
3. Selecciona **Assign to Copilot**.
4. Elige el agente de **Accesibilidad**.

    ![Selección del agente de accesibilidad](../../../_images/ex5-select-custom-agent.png)

## Resumen

Los agentes personalizados permiten convertir requisitos especializados y estándares del equipo en perfiles reutilizables.

[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
