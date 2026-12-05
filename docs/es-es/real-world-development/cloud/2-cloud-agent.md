---
title: "Ejercicio 2: Agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Ejercicio anterior: Instrucciones personalizadas][previous-lesson] |
| :-- |

El agente de GitHub Copilot en la nube puede realizar tareas como actualizar código y añadir funcionalidades de forma autónoma. Cuando termina el trabajo, crea una solicitud de incorporación de cambios en borrador para que un desarrollador la revise.

En este ejercicio:

- asignarás incidencias al agente en la nube;
- supervisarás su entorno de trabajo;
- revisarás las solicitudes de incorporación de cambios que genere.

## Configura el entorno

El agente en la nube utiliza GitHub Actions para preparar su entorno. La configuración del taller ya ejecuta el servicio de Node.js, instala las dependencias y prepara la base de datos SQLite utilizada por Tailspin Toys.

Revisa `.github/workflows/copilot-setup-steps.yml` y confirma que contiene los pasos necesarios para tu proyecto.

## Asigna la primera incidencia

1. Abre el repositorio en GitHub.
2. Selecciona **Incidencias** y después **Nueva incidencia**.
3. Como título, usa `Code lacks documentation`.
4. Añade una descripción que solicite comentarios TSDoc y cabeceras de archivo donde aporten claridad.
5. Selecciona **Crear** y asigna la incidencia a Copilot.

> [!NOTE]
> La solicitud de incorporación de cambios puede tardar varios minutos en aparecer. Copilot prepara el entorno, analiza el proyecto y planifica la solución.

6. Abre la solicitud de incorporación de cambios creada y revisa sus cambios.
7. Selecciona **View session** para observar el progreso del agente.

![Asignar Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

## Asigna una funcionalidad relacionada

Después, asigna al agente la creación de una sección de juegos relacionados en la página de detalles:

1. Crea una incidencia titulada `Show related games on the game details page`.
2. En la descripción, pide que se añada un ayudante de acceso a datos en `src/lib/`, que se excluya el juego actual, que se muestre una sección **Related games** y que se incluyan pruebas unitarias.
3. Asigna la incidencia a Copilot y deja que trabaje en segundo plano.

## Resumen

El agente en la nube permite delegar tareas bien delimitadas sin supervisión continua. Todavía tienes que revisar las solicitudes de incorporación de cambios y validar los cambios antes de combinarlos.

[previous-lesson]: ../1-custom-instructions/
