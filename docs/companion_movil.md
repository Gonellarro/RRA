# Companion definitivo: el móvil como ordenador de a bordo

**Estado:** seleccionada (2026-11-08), pendiente de las pruebas de la sección 6. Tarea: T-015.

## 1. Qué es el Companion y quién lo hace

El **Companion** es el ordenador de a bordo que va junto a la H743. La H743 (ArduRover) conduce: motor, dirección, modos y failsafes. El Companion **decide adónde ir y lo pide** por MAVLink.

Acordado con Juanjo (2026-11-08): **el Companion definitivo lo hacen Martí y Claude.** La Orange Pi Zero 2W de Juanjo es el Companion *provisional* (ver `docs/companion_handoff_martin_2026-11-08/`).

## 2. Requisitos

| # | Requisito | Qué exige en realidad |
|---|---|---|
| 1 | Dar órdenes a ArduRover de forma **autónoma**, sin depender de Internet | Poca potencia; mucha **fiabilidad** (el programa no se puede parar) |
| 2 | **LLM con visión** para detectar obstáculos | Mucha potencia y control del calor |
| 3 | **Internet** para recibir órdenes a distancia («ve aquí», «sigue esta ruta») | Datos móviles y un canal **autenticado** |
| 4 | Cámara, GPS, brújula, acelerómetros | La **cámara** es imprescindible. GPS, brújula e IMU ya los tiene la H743; la posición de referencia será la suya, y los sensores del móvil quedan de apoyo |

## 3. Opciones estudiadas

| Opción | LLM con visión | Internet | Calor con trabajo continuo | Coste extra | Veredicto |
|---|---|---|---|---|---|
| **Xiaomi 14T** | Qwen2.5-VL-3B en 10–15 s por imagen (probado) | Incluido (4G/5G) | Punto débil | 0 € | **Seleccionada** |
| Raspberry Pi 5 + ventilador | El mismo modelo, bastante más lento (estimado de 30 s a más de 1 min) | Módem aparte | Bien | ~100–150 € + cámara + módem | Alternativa si el móvil falla |
| Pi 5 + acelerador de IA | Por confirmar qué VLM admite | Módem aparte | Muy bien | ~250 € + cámara + módem | Solo si hiciera falta |
| Jetson Orin Nano | Muy bien | Módem aparte | Bien | ~400 €+ | Cara; su Ubuntu no encaja con ROS 2 Lyrical |
| Arduino UNO Q | No le cabe (2–4 GB) | Módem aparte | Bien | ~50 € | Descartada para el LLM |
| Orange Pi Zero 2W (la de Juanjo) | No le llega | WiFi | Bien | 0 € | Descartada para el LLM |

Precios aproximados, sin confirmar.

**Por qué el móvil:** para un proyecto de afición, ninguna opción de pago supera a la vez su potencia, su cámara y su conexión. En un producto industrial no sería aceptable (vida útil, Android y homologación), pero aquí no es el objetivo.

## 4. Arquitectura propuesta

```text
  Internet (órdenes remotas, autenticadas)
          │
          ▼
  ┌──────────────── Móvil (Termux) ────────────────┐
  │  programa de misión (.py, pymavlink)           │
  │  detector rápido de objetos (continuo, ligero) │
  │  LLM con visión (solo cuando el detector avisa)│
  └───────────────┬────────────────────────────────┘
                  │ MAVLink por WiFi: el móvil crea la red y el ESP32 de Juanjo se conecta a ella
                  ▼
  H743-WLITE · ArduRover 4.7.2 ── motor, dirección, failsafes, RC
          │
          └── sonar HC-SR04: freno de proximidad, sin depender del móvil
```

Principios:
- **ArduRover manda.** El móvil pide modo, misión o destino, y nunca controla el motor ni la dirección.
- **Capas de seguridad contra obstáculos:** el sonar en la H743 (lo más cercano y rápido), después el detector rápido y por último el LLM, que solo interpreta lo que ve.
- **El LLM, solo cuando hace falta**, para limitar el calor y el consumo de batería.
- **Sin Internet, el rover sigue siendo seguro.** Internet solo sirve para dar órdenes nuevas.

## 5. Riesgos

| Riesgo | Por qué | Mitigación |
|---|---|---|
| Android para el programa en segundo plano | Ahorro de batería (Doze, el gestor de Xiaomi) | Wakelock de Termux, quitar optimizaciones de batería; prueba P1 |
| Calor | Sol, caja y LLM; el móvil se frena solo | LLM ocasional, NPU si es posible, sombra y ventilación; prueba P2 |
| Batería | LLM, pantalla y datos | Medirlo; no cargar mientras trabaja a tope; limitar la carga al 80 % si el móvil lo permite |
| Enlace con la H743 | USB es difícil sin root | **Resuelto (2026-11-08):** el móvil crea un punto de acceso WiFi y el ESP32 que ya tiene Juanjo se conecta a él como cliente. Comprobar: que DroneBridge funciona en modo cliente, que el punto de acceso de Android no se apaga solo y cómo se conecta entonces Mission Planner (uniéndose a la WiFi del móvil). Si se cae la WiFi, la H743 debe aplicar su failsafe. Prueba P3 |
| Sin ROS 2 en Android | El contrato de Juanjo está pensado en ROS 2 | Proponer MAVLink directo para el Companion (sección 7) |
| Órdenes remotas | Un canal abierto es peligroso | Canal autenticado, sin puertos abiertos; se diseñará aparte |

## 6. Pruebas antes de darlo por bueno

- **P1 · Aguante (T-019):** un `.py` en Termux durante 24 h con la pantalla apagada, que escribe un registro cada minuto. Pasa si no hay huecos.
- **P2 · LLM, calor y batería (T-020):** documentar el modelo y el programa (Qwen2.5-VL-3B, ¿ollama?), medir tiempo por imagen, temperatura y batería durante 1 h con una consulta por minuto, y otra hora al sol.
- **P3 · Enlace (T-021):** el móvil, por WiFi, con pymavlink contra SITL 4.7.2 en el portátil: leer el estado y pedir un cambio de modo. Después de la T-012.

## 7. Preguntas para Juanjo

1. ~~¿Cómo conectamos el móvil con la H743?~~ Resuelto: el ESP32 de Juanjo se conecta a la WiFi del móvil. Falta confirmar con él cómo queda Mission Planner y el failsafe por pérdida de enlace.
2. ¿Aceptamos que el Companion definitivo hable **MAVLink directo** y no ROS 2? Afecta a los puntos 1, 2 y 6 de su contrato.
3. ¿Dónde y cómo se fija el móvil (vibraciones, orientación de la cámara, alimentación desde el rover)?
4. ¿El sonar HC-SR04 puede hacer de freno de proximidad en ArduRover (`AVOID_*`)? Su plan dice que antes hay que probarlo en SITL.
5. Archivo completo de parámetros de la H743 y los documentos que se han quedado en su ordenador.
