---
title: "Lección 2 - Añadir valoraciones: un cambio rápido"
description: "Utiliza Copilot CLI para realizar un cambio pequeño en las tarjetas de juegos, revisarlo en un navegador reenviado y combinarlo como primera solicitud de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ya has instalado Copilot CLI y probado una conversación. Ahora realizarás tu primer cambio en el proyecto. Los juegos ya tienen una valoración en los datos, pero las tarjetas de la página principal todavía no la muestran. Pedirás al agente que la muestre, revisarás el cambio y lo combinarás como tu primera solicitud de incorporación de cambios.

En esta lección:

- iniciarás una conversación centrada de Copilot en una rama de funcionalidad;
- pedirás al agente que realice un cambio pequeño;
- revisarás el cambio con `/diff`;
- ejecutarás la aplicación y comprobarás el cambio en un navegador reenviado;
- abrirás y combinarás tu primera solicitud de incorporación de cambios.

## Escenario

Cada juego de Tailspin Toys puede tener una valoración con estrellas que ya aparece en la página de detalles. Sin embargo, las tarjetas de la página principal solo muestran el título, la categoría, el editor y la descripción. Como calentamiento, pedirás al agente que muestre la valoración existente en cada tarjeta.

## Anatomía de una conversación

Una **conversación** es el lugar donde trabajas con Copilot CLI en una tarea. Una conversación normal utiliza el repositorio y la rama de Git que están activados en el terminal. Las conversaciones guardadas permiten volver a una conversación anterior, mientras que los archivos y la rama siguen siendo estado ordinario de Git.

Dentro de una conversación verás los mensajes que envías y las respuestas, la actividad de herramientas del agente y los cambios que puedes inspeccionar con `/diff`.

## Inicia una conversación y solicita el cambio

1. Regresa a tu codespace.
2. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Inicia Copilot:

   ```bash
   copilot --yolo
   ```

4. Inicia una sesión nueva con `/new` y pulsa <kbd>Enter</kbd>.
5. Envía el siguiente mensaje:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot explora el proyecto, encuentra los archivos que muestran los detalles y crea el código necesario.

## Revisa el diff

1. Introduce `/diff` y revisa todos los archivos modificados.
2. Confirma que la tarjeta muestra la valoración numérica cuando existe y `No rating yet` cuando `starRating` es `null`.
3. Confirma que las pruebas cubren ambos estados.
4. Revisa los resultados de las comprobaciones y pide al agente que corrija los errores.

> [!NOTE]
> Copilot, como todas las herramientas de IA generativa, es probabilista y no determinista. Revisa el comportamiento en lugar de esperar una implementación exacta.

## Comprueba los cambios

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Confirma que las tarjetas muestran las valoraciones sobre cinco.
4. Pide a Copilot que detenga el servidor:

   ```plaintext
   Stop the development server you started.
   ```

## Abre y combina la primera solicitud de incorporación de cambios

1. Pide al agente que confirme el cambio:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Introduce `/pr create`. Copilot CLI envía la confirmación y muestra la URL de la solicitud.
3. Abre la solicitud mediante el enlace mostrado por Copilot CLI.
4. Revisa los archivos modificados y las comprobaciones.
5. Selecciona **Merge pull request** y confirma la combinación.
6. Sal de Copilot CLI con `/exit`.
7. Actualiza `main`:

   ```bash
   git checkout main
   git pull
   ```

## Resumen y próximos pasos

Has enviado tu primer cambio con GitHub Copilot CLI:

- iniciaste una conversación centrada en una rama de funcionalidad;
- dirigiste al agente para que modificara las tarjetas;
- revisaste el cambio con `/diff`;
- ejecutaste la aplicación y confirmaste la valoración en el navegador;
- abriste y combinaste tu primera solicitud de incorporación de cambios.

A continuación, [empezarás desde la incidencia de filtrado y utilizarás los modos Plan y Autopilot][next-lesson].

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
