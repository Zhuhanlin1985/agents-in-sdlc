---
title: "Lección 9 - Comandos de barra en GitHub Copilot CLI"
description: "Explora comandos de barra para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente a la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI incluye muchos comandos de barra que exponen funciones avanzadas e información del sistema.

En esta lección:

- utilizarás `/context` y `/compact` para gestionar el contexto;
- utilizarás `/model` para seleccionar un modelo;
- aprenderás cómo `/share` puede exportar o compartir una sesión;
- explorarás comandos opcionales para trabajo paralelo, worktrees y delegación.

## Contexto

1. Desde la raíz del repositorio, inicia Copilot CLI.
2. Introduce `/context`.
3. Revisa el modelo, el uso de tokens y la distribución del contexto.
4. Introduce `/compact` para compactar la conversación.
5. Ejecuta `/context` de nuevo y compara el resultado.

> [!NOTE]
> Copilot CLI compacta el contexto automáticamente. Utiliza `/compact` para elegir el momento o `/clear` y `/new` cuando quieras cambiar a una tarea no relacionada.

## Selecciona un modelo

1. Introduce `/model`.
2. Revisa los modelos disponibles y su uso.
3. Conserva el modelo actual, selecciona otro o pulsa <kbd>Esc</kbd>.

## Comparte una sesión

1. Introduce `/help` y revisa las opciones de `/share`.
2. Elige una opción adecuada, como `/share file` para exportar Markdown.
3. Revisa el contenido antes de enviarlo o publicarlo.

No publiques contenido del repositorio o de conversaciones que tu equipo no quiera compartir.

## Escala o delega

Los comandos opcionales incluyen:

- `/fleet` para dividir subtareas independientes entre subagentes;
- `/worktree` para crear una rama de trabajo aislada;
- `/delegate` para enviar una tarea al agente en la nube.

Empieza con una tarea nueva y bien delimitada y revisa el resultado mediante el flujo normal.

## Resumen y próximos pasos

Los comandos de barra permiten configurar Copilot CLI, compartir sesiones e inspeccionar el contexto. A continuación, [revisarás lo aprendido][next-lesson].

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
