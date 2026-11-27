---
title: 'Laboratorio'
description: 'Cómo está armado el entorno de práctica: virtualización aislada, herramientas forenses y reglas de trabajo.'
---

Todo lo que publico acá sale de este entorno. No hay evidencia real en ningún
paso del proceso.

## Regla de oro

**Nunca trabajo sobre el original.** Siempre sobre una copia, y siempre
verificando el hash antes de tocarla.

## Hardware

16 GB de RAM, 4 núcleos, SSD con espacio libre de sobra y un disco externo para
imágenes. Las imágenes forenses crecen rápido: un caso de 40 GB produce una
imagen de 40 GB más el espacio de trabajo.

## Virtualización

VirtualBox con todas las máquinas en **red host-only**. Nada de bridge. La razón
es simple: en el laboratorio se ejecutan muestras de malware y máquinas
deliberadamente vulnerables. Si eso toca la red doméstica, el problema deja de
ser un ejercicio.

Snapshot antes de cada caso.

## Máquinas

| Máquina | Rol |
|---|---|
| Kali Linux | Estación de análisis |
| Windows 10/11 | Generación y análisis de artifacts |
| SIFT Workstation | Stack forense sobre Ubuntu |
| REMnux | Análisis de malware |
| Ubuntu Server | Logs y escenarios de red |

## Herramientas

**Adquisición:** FTK Imager, Guymager, `dd`, `dcfldd`, `sha256sum`.

**Disco:** Autopsy, The Sleuth Kit (`mmls`, `fls`, `icat`, `fsstat`), `plaso`.

**Artifacts de Windows:** Registry Explorer, `RegRipper`, `EvtxECmd`, `PECmd`,
`MFTECmd`, `JLECmd`, `LECmd`, `RBCmd`, `AmcacheParser`.

**Memoria:** Volatility 3, `winpmem`, `LiME`.

**Red:** Wireshark, `tshark`, Zeek.

**Utilidades:** CyberChef, YARA, `ExifTool`, HxD.

## Una limitación que declaro siempre

No tengo **write blocker de hardware**. En una pericia real es obligatorio, y su
ausencia se declara en el informe. Acá trabajo sobre imágenes de máquinas
virtuales, donde el problema no se presenta, pero lo dejo escrito en cada
informe de práctica porque el hábito de declarar lo que no se pudo hacer es
parte del método.

## Datasets

Solo fuentes públicas: Digital Corpora, los datasets de referencia del NIST
(CFReDS), CyberDefenders, MemLabs y los desafíos de Ali Hadi.

## Estructura del informe

La misma en todos los casos:

1. Introducción
2. Objeto de la pericia
3. Elementos ofrecidos
4. Operaciones realizadas
5. Conclusiones
6. Observaciones
7. Sugerencia de nuevas pericias
