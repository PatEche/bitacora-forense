---
title: 'Por qué un analista en sistemas se mete en informática forense'
date: 2026-11-27
tags: ['presentacion', 'plan']
summary: 'Sé construir sistemas. No sé probar qué pasó en uno. Esa distancia es la que voy a cubrir, y este sitio es el registro.'
---

Construyo sistemas. Paso los días pensando en cómo hacer que algo funcione: que
el dato llegue, que el servicio responda, que el despliegue no rompa nada.

El problema es que un sistema que funciona correctamente no dice nada
interesante. Lo interesante empieza cuando algo salió mal y hay que demostrar
qué pasó, cuándo y quién lo hizo. Y demostrarlo no es lo mismo que averiguarlo.

## La diferencia que me hizo cambiar el foco

Cualquiera con experiencia en sistemas puede entrar a una máquina y encontrar
cosas. Un proceso raro, un archivo que no debería estar, un usuario conectado a
las tres de la mañana.

Encontrarlas no sirve de nada si no podés sostener tres afirmaciones:

1. Que lo que estás mirando es lo mismo que había en el momento del hecho.
2. Que cualquiera que aplique tu método llega al mismo resultado.
3. Que lo que afirmás no excede lo que la evidencia permite.

Ninguna de las tres es una habilidad de sistemas. Son metodología, integridad y
límites. Cadena de custodia, hashes, informe reproducible.

Ahí entendí que sabía construir sistemas pero no sabía probar nada. Y que la
distancia entre las dos cosas no se cubre leyendo artículos sueltos.

## El plan

Tres cosas en paralelo:

- Un **laboratorio propio**, aislado, con máquinas virtuales y datasets
  públicos. Doce casos progresivos, del más aburrido —adquirir un pendrive y
  verificar un hash— al más completo.
- La **diplomatura "Perito en Informática Forense"** de la Universidad Kennedy,
  que arranca en marzo de 2027. La dirigen María Elena Darahuge y Luis Enrique
  Arellano González, autores del *Manual de Informática Forense*.
- **Este sitio**, que es la parte que me obliga. Publicar un caso por vez, con
  el informe adjunto.

## Por qué público

Porque un informe que nadie va a leer se escribe distinto que uno que se
publica. Y porque el registro de fechas no se puede simular: en dos años se va a
ver si sostuve el ritmo o no.

## Qué vas a encontrar acá

Cada entrada es un caso. Siempre la misma estructura: objetivo, entorno,
procedimiento, evidencia, hallazgos, limitaciones, qué haría distinto. Al final,
el PDF del informe.

La sección que más me interesa escribir es **limitaciones**. Es donde se ve si
uno entendió lo que hizo.

## Qué no vas a encontrar

- Casos reales. Nunca.
- Datos de terceros.
- Muestras de malware.
- Asesoramiento legal.

Y una aclaración que va en serio: **no soy perito**. Estoy en formación. El rol
de perito lo asigna un tribunal o un registro profesional; esto es práctica
documentada, no ejercicio de la profesión.

El primer caso es adquirir un pendrive y verificar su integridad. Suena poco
emocionante. Es exactamente por dónde se empieza.
