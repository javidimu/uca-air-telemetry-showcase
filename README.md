# UCA&Air: enlace de telemetría LoRa a 433 MHz

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-2ea043) ![Hardware](https://img.shields.io/badge/ESP32--C3%20%2B%20DX--LR02-LoRa%20433%20MHz-informational) ![Código](https://img.shields.io/badge/código-abierto%20(del%20club)-2ea043)

Primer enlace de radio entre un nodo embarcado y una estación de tierra, desarrollado para el equipo de aeromodelismo **UCA&Air** de la Universidad de Cádiz.

## Problema

Las pruebas de aviones y drones de competición requieren **telemetría en tiempo real**: altitud, velocidad, actitud, cargas y batería.

El enlace de radio tiene que cumplir tres condiciones:

- Ser fiable.
- Cumplir la normativa de la banda ISM, incluido el ciclo de trabajo.
- Poder configurarse en campo sin ordenador, con solo tres botones.

## Contribución propia

En el área de electrónica del club, me encargué de lo siguiente:

- **Estructura de los repositorios de software del club** (telemetría, multirrotor y cohetes): licencia, `CODEOWNERS`, plantilla de pull request y normas de contribución.
- **Diseño e implementación de la versión 1 del enlace LoRa**, con unas 2.400 líneas:
  - **Nodo embarcado**: firmware C++ portable (PlatformIO) para ESP32-C3 SuperMini y módulo DX-LR02. Tiene pantalla de 0,66" y un menú de 10 páginas que se maneja con 3 botones.
  - **Estación de tierra** en Python: consola en tiempo real, diagnóstico del módulo y registro en CSV.
  - **Protocolo binario propio** con CRC y **cambio de canal o nivel negociado**. El nodo propone el cambio, la estación lo confirma y ambos extremos cambian a la vez. Si se pierde el contacto, los dos vuelven a la configuración anterior.
  - **Pruebas sin hardware**: emulador de dos módulos LR02, nodo compilado para PC y una prueba de extremo a extremo con un 5 % de pérdidas simuladas.

El resto del equipo amplió después el proyecto con la caja de telemetría embarcada (validada en placa), el software de la estación en portátil y una web de telemetría.

## Arquitectura

```mermaid
sequenceDiagram
    participant N as Nodo embarcado<br/>(ESP32-C3 + LR02)
    participant E as Estación de tierra<br/>(LR02 + USB · Python)
    loop cada ~1 s (SF7) … ~27 s (SF12)
        N->>E: 0xD2 datos de vuelo
        N->>E: 0xD3 IMU
        E-->>N: 0xE1 informe (recibidas, perdidas, CRC erróneos)
    end
    Note over N: El operador cambia de canal o de nivel con los botones
    N->>E: 0xE2 propuesta
    E-->>N: 0xE3 confirmación
    Note over N,E: Cambio simultáneo en ambos extremos
    E-->>N: 0xE1 primer informe → cambio confirmado
    Note over N,E: Sin informe → retorno a la configuración anterior
```

Mientras no hay sensores instalados, el nodo **simula un vuelo físicamente coherente**: un viraje de 25° produce 1,10 g, la presión disminuye con la altitud y la batería se descarga. Así se valida el formato real de las tramas antes de disponer de la aeronave.

## Stack

C++ (PlatformIO / Arduino, U8g2), ESP32-C3, módulo LoRa DX-LR02 (433 MHz), Python (pyserial) y pytest.

## Resultados

Prueba de extremo a extremo (nodo C++, emulador y estación, con un 5 % de pérdidas):

- Emparejamiento: superado.
- Cambio a nivel 4 desde los botones: superado.
- Retorno a la configuración anterior cuando la estación no confirma: superado.
- Rechazo del canal no permitido 00: superado.

El firmware respeta el **ciclo de trabajo máximo del 10 %**: cada extremo espacia sus transmisiones de forma autónoma.

## Conclusiones técnicas

- **Sin RSSI ni SNR**, que el LR02 no proporciona en modo transparente, la calidad del enlace se mide por la tasa de pérdidas. Por eso el protocolo contabiliza cada trama.
- Cualquier cambio de configuración por radio necesita un **protocolo de confirmación con retorno automático**. Sin él, un cambio fallido deja ambos extremos incomunicados.
- Hay comportamientos del hardware que no recoge la hoja de datos. Por ejemplo, **el GPIO21 del ESP32-C3 emite los mensajes de arranque**, que el LR02 transmitiría por radio.
- Las pruebas con **emulador** permiten avanzar en el software sin depender del hardware.

## Código

Este proyecto pertenece al club y su código es **abierto**: [UCAnAIR/telemetry-sw](https://github.com/UCAnAIR/telemetry-sw).

## Estado

**En desarrollo.** La versión 1 del enlace está operativa y la caja de telemetría del equipo está validada en placa. Los próximos pasos son la integración de sensores reales y los vuelos de prueba.

## Contacto

- Correo: [frjadimu06@gmail.com](mailto:frjadimu06@gmail.com)
- LinkedIn: [Francisco Javier Díaz Muñoz](https://www.linkedin.com/in/francisco-javier-d%C3%ADaz-mu%C3%B1oz-183b7a363/)

---

<sub>Portfolio: [github.com/javidimu](https://github.com/javidimu)</sub>
