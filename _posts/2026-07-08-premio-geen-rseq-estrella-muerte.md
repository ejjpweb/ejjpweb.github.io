---
layout: post
title: "La Estrella de la Muerte gana el I Premio de Divulgación y Ciencia Ciudadana del GEEN-RSEQ"
date: 2026-07-08 
tags: [fotobaterias, perovskino, divulgacion, premios, star-wars]
---


Hace un año contábamos aquí [cómo construimos una Estrella de la Muerte que se alimenta del Sol](/2025/10/17/death-star-photobattery-post/) para la Noche de los Investigadores. Hoy toca una secuela con final feliz: **esa actividad ha recibido el I Premio de Divulgación y Ciencia Ciudadana** del Grupo Especializado de Energía y Sostenibilidad ([GEEN](https://geen.rseq.org/)) de la Real Sociedad Española de Química.

Es la primera edición del premio, así que tenemos el honor de estrenar su palmarés. Y sí, el Imperio por fin ha hecho algo bien.



![Stand de la Estrella de la Muerte](/imgs/collage-premio.png){:style="display:block; margin-left:auto; margin-right:auto"}
*El stand del INMA en la Plaza del Pilar durante la Noche de los Investigadores 2025 y la fotobatería con forma de Estrella de la Muerte.*
{: style="color:gray; font-size: 70%; text-align: center;"}




## El premio

El jurado de la convocatoria inaugural, resuelta en julio de 2026, valoró especialmente la **originalidad** de la propuesta. El premio tiene una dotación de 300 €. Toda la información oficial está en la [resolución del GEEN-RSEQ](https://geen.rseq.org/resuelto-el-premio-a-divulgacion-y-ciencia-ciudadana/) ([PDF del acuerdo](https://geen.rseq.org/wp-content/uploads/2026/07/10-A2-Acuerdo-Resolucion-premios-divulgacion-2026.pdf)).

## Recordatorio rápido: ¿qué era la Estrella de la Muerte?

Una esfera impresa en 3D que funciona como una **fotobatería** en miniatura:

- **De día**, una celda solar integrada carga la batería y enciende los leds simultaneamente.
- **De noche**, solo la energía almacenada mantiene encendidos los leds consiguiendo el funcionamiento ininterrumpido.
- Un **simulador solar "orbital"** controlado con una Raspberry Pi Pico reproduce el ciclo día/noche en pocos minutos.
- **Perovskino**, nuestro seguidor de punto de máxima potencia (MPPT) abierto y de bajo coste, mide en directo lo que ocurre ([*Cell Rep. Phys. Sci.* 2024](https://doi.org/10.1016/j.xcrp.2024.101885), [*STAR Protocols* 2024](https://doi.org/10.1016/j.xpro.2024.103394)).

El momento que más preguntas generó fue el del “LED vampiro”. Cuando el planeta tapa el Sol, la celda solar deja de generar y pasa a comportarse como un LED infrarrojo: en lugar de cargar la batería, empieza a vaciarla. La solución es un superdiodo que desconecta la celda en la oscuridad sin las pérdidas de un diodo convencional. Es un ejemplo sencillo de por qué juntar captación y almacenamiento de energía en un mismo dispositivo exige más que conectar directamente la celda a una batería.

## Lo que más nos ha gustado

Las personas que pasaron por el stand, en una noche que reunió a decenas de miles de visitantes en la carpa de la ciencia. Pero lo que de verdad nos convenció de que el mensaje había llegado fue otra cosa: **meses después, un joven asistente reprodujo una versión simplificada del kit para una actividad en su colegio**.

Para eso publicamos todo en abierto, y lo seguimos teniendo disponible:

- 💻 Código de Perovskino en [GitHub](https://github.com/ej-jp/perovskino)
- 🎬 Vídeo de la actividad en [YouTube](https://www.youtube.com/watch?v=dIh66YtGS60)
- 📝 El [making-of completo](/2025/10/17/death-star-photobattery-post/) en este blog

## Agradecimientos

Este premio es de todo el equipo del grupo [NFP](https://nfp.unizar.es/) (INMA, CSIC–Universidad de Zaragoza): **Marta Haro Remón**, que lideró la actividad conmigo, y **Alberto Lafuente**, **Martin Broens** y **Marcos Juárez**, que la hicieron posible.

La actividad está ligada a nuestra investigación en almacenamiento de energía y fotobaterías dentro de los proyectos **SOLiBAT** (CNS2023-145197) y [**VOLTA**](https://volta.unizar.es/) (PID2022-140516OB-I00).

Más detalles en la [noticia del grupo NFP](https://nfp.unizar.es/la-estrella-de-la-muerte-del-grupo-nfp-gana-el-i-premio-de-divulgacion-y-ciencia-ciudadana-del-grupo-geen-de-la-rseq/).

Que la Fuerza (fotovoltaica) os acompañe. ⚡🌟
