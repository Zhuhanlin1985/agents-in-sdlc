---
title: "Lección 8 - Crear y combinar la solicitud de incorporación de cambios"
description: "Revisa el filtrado, las instrucciones, la habilidad, el perfil de QA y las pruebas, crea una solicitud de incorporación de cambios y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de instrucciones, la habilidad, el perfil de aseguramiento de la calidad y las pruebas están guardados en una rama. Ahora revisarás todo junto y abrirás una solicitud de incorporación de cambios.

En esta lección:

- comprenderás qué es Agent Merge;
- revisarás el cambio completo y la evidencia de verificación;
- crearás la solicitud de filtrado;
- habilitarás Agent Merge únicamente después de la revisión.

## Introducción a Agent Merge

**Agent Merge** automatiza el trabajo necesario para integrar una solicitud de incorporación de cambios. Puede corregir comprobaciones de CI fallidas, responder a comentarios de revisión y rebasar cuando sea necesario. Después habilita la combinación automática si el repositorio lo permite.

## Utiliza Agent Merge

1. Regresa al codespace.
2. Abre el diálogo de agentes con `/agent`.
3. Selecciona **Default**.
4. Crea la solicitud con `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Espera a que finalicen las comprobaciones de integración continua.

> [!IMPORTANT]
> Agent Merge no omite aprobaciones requeridas, protecciones de rama, colas de combinación, configuración del repositorio ni permisos faltantes. Si queda bloqueado, lee el motivo y combina manualmente solo si el repositorio lo permite.

## Resumen y próximos pasos

Has automatizado partes del proceso de desarrollo y revisado la solicitud de filtrado. A continuación, [explorarás otros comandos de barra de Copilot CLI][next-lesson].

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
