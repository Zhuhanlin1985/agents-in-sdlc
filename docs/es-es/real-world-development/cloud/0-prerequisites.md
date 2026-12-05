---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de comenzar los ejercicios con el agente de GitHub Copilot en la nube, tienes que preparar todo. Crearás tu propia copia del repositorio Tailspin Toys, iniciarás un [codespace][codespaces] y podrás revisar el trabajo que produce el agente en la nube.

## Configura el repositorio del taller

Para crear una copia del repositorio, utiliza la [plantilla][template-repository]. La nueva instancia contendrá todos los archivos necesarios y la usarás a lo largo de los ejercicios.

1. Abre una nueva ventana del navegador y accede a la [plantilla de Tailspin Toys][tailspin-template].
2. Crea tu propia copia del repositorio mediante el botón **Usar esta plantilla** y después selecciona **Crear un repositorio nuevo**.

    ![Botón Usar esta plantilla](../../../_images/ex0-use-template.png)

3. Si participas en un evento dirigido por GitHub o Microsoft, sigue las instrucciones de los mentores. En otro caso, puedes crear el repositorio en una organización en la que tengas acceso a GitHub Copilot.

    ![Configuración del repositorio creado a partir de la plantilla](../../../_images/ex0-repository-settings.png)

4. Anota la ruta del repositorio creado (**nombre-de-organización-o-usuario/nombre-del-repositorio**), porque la necesitarás más adelante.

## Crear un codespace

Usarás el codespace para completar los ejercicios.

[GitHub Codespaces][codespaces] es un entorno de desarrollo basado en la nube que permite escribir, ejecutar y depurar código directamente desde el navegador.

1. Abre el repositorio que acabas de crear.
2. Selecciona el botón verde **Código**.

    ![Botón Código](../../../_images/ex0-code-button.png)

3. Selecciona la pestaña **Codespaces** y el botón **+** para crear un codespace.

    ![Crear un codespace](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> Regresarás a este codespace en un ejercicio posterior. Por ahora, déjalo abierto en una pestaña del navegador.

> [!NOTE]
> Este taller puede ejecutarse dentro de un codespace o de un [contenedor de desarrollo][dev-containers] local. Ambos entornos incluyen los requisitos necesarios para una experiencia fluida.

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## Resumen

Has creado una copia del repositorio del taller y has iniciado el proceso de creación de tu codespace, que usarás junto al agente de GitHub Copilot en la nube.

## Siguiente paso

Añade las instrucciones personalizadas que seguirá el agente en la nube. Continúa con el [Ejercicio 1: Instrucciones personalizadas][next-lesson].

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[next-lesson]: ../1-custom-instructions/
