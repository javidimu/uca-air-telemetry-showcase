# UCA&Air · Enlace de telemetría LoRa (433 MHz)

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-2ea043) ![Hardware](https://img.shields.io/badge/ESP32--C3%20%2B%20DX--LR02-LoRa%20433%20MHz-informational) ![Código](https://img.shields.io/badge/código-abierto%20(del%20club)-2ea043)

> El primer enlace de radio entre un nodo que va en el avión y una estación de tierra, para el equipo de aeromodelismo **UCA&Air** de la Universidad de Cádiz.

## El problema

Para probar aviones y drones de competición hay que **ver qué pasa a bordo en tiempo real**: altitud, velocidad, actitud, cargas y batería.
Eso exige un enlace de radio fiable, legal (banda ISM, ciclo de trabajo) y fácil de configurar en el campo, sin portátil, con solo tres botones.

## Qué hice yo

Dentro del área de electrónica del club:

- Monté la **estructura de los repositorios de software del club** (telemetría, multirrotor y cohetes): licencia, `CODEOWNERS`, plantilla de PR y normas de contribución.
- Diseñé y programé la **v1 del enlace LoRa** (~2.400 líneas):
  - **Nodo de vuelo**: firmware en C++ portable (PlatformIO) para ESP32-C3 SuperMini + DX-LR02, con pantalla de 0,66" y un menú de 10 páginas con 3 botones.
  - **Estación de tierra** en Python: consola en vivo, diagnóstico del módulo y registro en CSV.
  - **Protocolo binario propio** con CRC y un **cambio de canal o nivel negociado**: el nodo propone, la estación acusa, los dos cambian a la vez, y se vuelve atrás solo si se pierde el contacto.
  - **Pruebas sin hardware**: emulador de dos LR02, nodo compilado para PC y una prueba completa con un 5 % de pérdidas simuladas.

Después, el equipo amplió el proyecto con la caja de telemetría del avión probada en placa, el programa del portátil y una web de telemetría.

## Arquitectura

```mermaid
sequenceDiagram
    participant N as Nodo de vuelo<br/>(ESP32-C3 + LR02)
    participant E as Estación de tierra<br/>(LR02 + USB · Python)
    loop cada ~1 s (SF7) … ~27 s (SF12)
        N->>E: 0xD2 datos del avión
        N->>E: 0xD3 IMU
        E-->>N: 0xE1 informe (recibidas, perdidas, CRC malos)
    end
    Note over N: El usuario cambia de canal o de nivel con los botones
    N->>E: 0xE2 propuesta
    E-->>N: 0xE3 acuse
    Note over N,E: Los dos cambian a la vez
    E-->>N: 0xE1 primer informe → «CAMBIO OK»
    Note over N,E: Sin informe → VUELTA ATRÁS en los dos extremos
```

Mientras no hay sensores, el nodo **simula un vuelo coherente**: un viraje de 25° da 1,10 g, la presión baja con la altura y la batería se gasta. Así el formato real de las tramas se valida antes de tener el avión listo.

## Stack

C++ (PlatformIO / Arduino, U8g2), ESP32-C3, módulo LoRa DX-LR02 (433 MHz), Python (pyserial) y pytest.

## Resultados

Prueba completa (nodo C++ ↔ emulador ↔ estación, con un 5 % de pérdidas):

- Emparejamiento ✔
- Cambio a nivel 4 con los botones ✔
- Vuelta atrás cuando la estación no sigue ✔
- Rechazo del canal ilegal 00 ✔

El firmware respeta el **ciclo de trabajo máximo del 10 %**: cada extremo espacia sus tramas solo.

## Qué aprendí

- **Sin RSSI ni SNR** (el LR02 en modo transparente no los da), la calidad del enlace se mide por las pérdidas. Por eso el protocolo cuenta cada trama.
- Un cambio de configuración por radio necesita un **apretón de manos y una vuelta atrás**: si no, un cambio fallido deja los dos extremos sin hablarse.
- Detalles de hardware que no salen en el datasheet. Por ejemplo, **el GPIO21 del C3 escupe los mensajes de arranque**, y el LR02 los emitiría por radio.
- Las pruebas con **emulador** dejan avanzar el software sin depender del hardware.

## Código

Este proyecto es del club y su código **es abierto**: [UCAnAIR/telemetry-sw](https://github.com/UCAnAIR/telemetry-sw).

## Estado actual

🟢 **En desarrollo.** La v1 del enlace funciona y el equipo ya tiene la caja de telemetría probada en placa. Siguiente paso: sensores reales y vuelos de prueba.

## Contacto

Si te interesa este proyecto o algo parecido, escríbeme:

- ✉️ **frjadimu06@gmail.com**
- 💼 [LinkedIn · Francisco Javier Díaz Muñoz](https://www.linkedin.com/in/francisco-javier-d%C3%ADaz-mu%C3%B1oz-183b7a363/)

---

<sub>Parte de mi portfolio → [github.com/javidimu](https://github.com/javidimu)</sub>
