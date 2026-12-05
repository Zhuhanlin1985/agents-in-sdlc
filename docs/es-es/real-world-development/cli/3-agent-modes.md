---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Usa Plan para acordar un enfoque, Autopilot para crear el filtrado desde una incidencia y Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Los cambios mayores requieren un proceso más sólido. GitHub Copilot CLI se integra con el flujo de trabajo existente de una organización para ayudarte a construir las cosas adecuadas de la manera adecuada.

En esta lección:

- iniciarás una conversación nueva desde una incidencia de GitHub;
- definirás los requisitos en modo Plan;
- implementarás la funcionalidad en modo Autopilot;
- revisarás el código;
- validarás la funcionalidad manualmente en un navegador reenviado.

> [!NOTE]
> Continuarás con la misma conversación y rama mientras sigues el flujo de filtrado.

## Escenario

El catálogo de Tailspin Toys crece y las visitas necesitan filtrar los juegos por categoría y editor. La incidencia describe la funcionalidad, pero las decisiones sobre combinaciones requieren acuerdo antes de escribir código. Usarás modo Plan para resolverlas y después autorizarás una implementación limitada con Autopilot.

## Modos de conversación

El **modo de conversación** controla el nivel de autonomía del agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar de modo:

- **Interactive**: tú y el agente trabajáis juntos y el agente espera tu intervención antes de continuar.
- **Plan**: el agente crea primero un plan y no puede editar los archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma y ejecuta código, pruebas y iteraciones hasta completar la tarea.

## Empieza desde la incidencia

1. Regresa al codespace y confirma que el repositorio y el terminal están listos.
2. Confirma que la solicitud de valoración está combinada.
3. Actualiza `main` y crea una rama:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

4. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

5. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
6. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
7. Selecciona la incidencia **Allow users to filter games by category and publisher**.
8. Pulsa <kbd>C</kbd> para añadirla al mensaje y vuelve a **Session**.

## Planifica la funcionalidad

1. Cambia a modo Plan con <kbd>Shift</kbd>+<kbd>Tab</kbd>.
2. Después de la referencia a la incidencia, envía:

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Revisa el plan y responde las preguntas sobre la combinación de filtros.
4. Pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para ampliar el plan.
5. Pide al agente que revise cualquier decisión que no coincida con tus elecciones.

## Autoriza Autopilot

Selecciona **Accept plan and build on autopilot (recommended)** o la opción equivalente de tu versión instalada. Confirma que el indicador muestra **Autopilot** y revisa mientras el agente genera código y ejecuta pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato. Revisa el plan primero y resuelve las dependencias o conflictos de puerto antes de considerar completas las comprobaciones.

## Revisa y verifica la implementación

1. Cambia a modo Interactive.
2. Introduce `/diff` y revisa la implementación y las pruebas.
3. Compara el resultado con la incidencia y las decisiones del plan.
4. Revisa los resultados de las comprobaciones y pide correcciones si alguna falla.

## Explora la nueva funcionalidad

Inicia la aplicación y abre el puerto reenviado:

```plaintext
Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
```

Prueba el filtrado por categoría, por editor y las combinaciones acordadas. Confirma el comportamiento de reinicio y de resultados vacíos.

## Resumen y próximos pasos

Has utilizado distintos modos de conversación para crear y revisar una funcionalidad:

- comenzaste una conversación desde una incidencia;
- definiste requisitos en modo Plan;
- implementaste la funcionalidad en modo Autopilot;
- revisaste el código;
- validaste la funcionalidad en el navegador.

A continuación, profundizarás en cómo el código sigue las prácticas documentadas mediante [instrucciones personalizadas][next-lesson].

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
