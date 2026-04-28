# Limpieza de commits con git rebase interactivo

## Objetivo

El objetivo de esta tarea fue aprender a limpiar el historial de commits utilizando git rebase -i.

## Situación inicial

Primero creé varios commits con mensajes poco claros para simular un historial desordenado. Algunos de los mensajes utilizados fueron:

- Cambios
- Arreglos
- Actualización de cosas

Estos mensajes no eran adecuados porque no explicaban de forma clara qué modificación se había realizado en cada commit.

## Proceso realizado

Para limpiar el historial utilicé el comando:

git rebase -i HEAD~3

Este comando abrió el editor interactivo de Git y me permitió modificar los últimos tres commits.

Durante el rebase cambié mensajes poco descriptivos por mensajes más claros y fusioné commits que no aportaban valor por separado.

## Decisiones tomadas

Decidí cambiar el mensaje del commit "Cambios" por un mensaje más descriptivo relacionado con la modificación del README.md.

También decidí fusionar los commits relacionados con el archivo REBASE.md, ya que formaban parte de una misma tarea y no era necesario mantenerlos separados.

## Aprendizaje

Con esta práctica he aprendido que git rebase -i permite mejorar el historial de un proyecto antes de compartirlo o actualizarlo en GitHub. También he aprendido que los mensajes de commit deben ser claros, descriptivos y explicar el motivo del cambio realizado.

## Resultado final

Después del rebase, el historial quedó más limpio, con mensajes claros y con commits fusionados cuando tenía sentido hacerlo.
