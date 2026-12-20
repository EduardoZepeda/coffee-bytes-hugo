---
date: '2026-12-18T23:20:12-06:00'
title: 'La configuración de Linux que más necesitaba pero no lo sabía'
categories:
- linux
- opinion
coverImage: "images/linux-config-that-i-didnt-know-i-needed.jpg"
description: 'Cómo automatizar a ciertas horas el modo de Luz nocturna en el entorno de escritorio Gnome en Linux'
keyword: ''
keywords:
- ''
authors:
- 'Eduardo Zepeda'
slug: /opinion/la-configuracion-de-linux-que-mas-necesitaba-pero-no-lo-sabia/
---

Esta es una entrada diminuta a manera de recordatorio para quien lea esto, es sobre algo muy importante, un problema que ignoramos frecuentemente y que solo toma unas lineas de código corregir.

El otro día estaba jugando en Android y logre configurar mi celular para que cambiara la pantalla a esa configuración de pantalla nocturna, que elimina todos los tonos azules, ya sabes para evitar eso de la luz es suele en la noche. Siempre me pareció muy natural que Android tuviera una función para automatizar el proces, pero la verdad es que nunca me tomé la molestia de asegurarme de si Linux contaba con algo parecido. 

Me lleve una sorpresa al asegurarme de que Linux sí contaba con una función así y cual va haciendo mi sorpresa que sí, efectivamente por lo menos Gnome, el entorno de escritorio, permite configurar la hora a la que tu pantalla pasa a modo nocturno y también el momento en el que lo desactiva.

Para lograrlo simplemente se ejecuta el comando de abajo, se puede apreciar cómo puedes fijar la hora en en la que es la computadora va a activar el modo nocturno y la hora en la que lo va a desactivar. 

## Deshazte de la luz azul durante la noche en Gnome

Si van a navegar de noche, asegúrense de evitar la luz azul, lo cual es bastante sencillo, solo falta darle click en el botón de "Luz nocturna", de la esquina superior derecha. Lo que realmente vale la pena es que esto se realice de manera automática todos los días.

Para ello basta el comando que escribo a continuación. El comando solo necesita ejecutarse una vez, ni siquiera necesitas usar un [crontab y cron](/es/linux/programa-tareas-periodicas-facil-en-linux-con-cron-y-crontab/). 

Esto es solo para Gnome, pero seguro que tu entorno de escritorio tiene algo parecido, de cualquiera manera abajo pongo las instrucciones para KDE.

``` bash
#!/usr/bin/env bash

# Enable Night Light
gsettings set org.gnome.settings-daemon.plugins.color night-light-enabled true

# Disable automatic sunset-to-sunrise schedule
gsettings set org.gnome.settings-daemon.plugins.color night-light-schedule-automatic false

# Set start time to 10:00 PM (22.0 in 24-hour decimal format)
gsettings set org.gnome.settings-daemon.plugins.color night-light-schedule-from 22.0

# Set end time to 6:00 AM (6.0 in 24-hour decimal format)
gsettings set org.gnome.settings-daemon.plugins.color night-light-schedule-to 8.0

# Optional: Set color temperature in Kelvin (default is ~2700, lower is warmer)
gsettings set org.gnome.settings-daemon.plugins.color night-light-temperature 2700
```

## Como usar el modo nocturno en KDE para reducir la luz azul

Vas a abrir:

System Settings > Display and Monitor > Night Color (o busca "Night Color" en las aplicaciones) and marca Activate Night Color to permitir KDE Plasma's built-in blue light filter de manera programada, siguiendo un horario

### Establece Night Color & Periodic Schedule

Primero actóvalo: Marca Activate Night Color y dale aplicar.

Posteriormente, elige la temperatura de color: y ajusta la transición si quieres que los cambios pasen gradualmente y no de golpe, a mi me da igual, la verdad. 

El último paso es configurar el horario en el que queremos que se active: Elige un cambio de acuerdo a tu ubicación, basado en la puesta de sol y el amanecer o coloca un horario en System Settings > Language & Time > Day-Night Cycle.
