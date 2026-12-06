---
tipo: estado
actualizado: 2026-11-08 23:32
metodologia: 1
---
# Estado

## Qué es
Software del Rover Rural Autónomo: Axial AX10, MATEK H743-WLITE y ArduRover 4.7.2. Proyecto a dos, en el repo compartido `Gonellarro/RRA`. **Juanjo** (socio y cuñado) lleva el hardware, la H743 y un Companion *provisional* (Orange Pi Zero 2W con ROS 2 Lyrical y MAVROS). **El usuario y Claude hacen el Companion definitivo**: el ordenador de a bordo que da las órdenes autónomas, ve con la cámara y recibe órdenes por Internet. ArduRover conserva siempre el control directo y los failsafes.

## Dónde estamos
- **Rover físico (Juanjo):** MANUAL/RC, HOLD y una misión AUTO de 3–4 waypoints probados. Telemetría real por la Orange Pi, sonar HC-SR04 y ESP32 DroneBridge. Inventario: `docs/INVENTARIO_HARDWARE_COMPANION.md`. Paquete para el usuario, con contrato y rosbag real: `docs/companion_handoff_martin_2026-11-08/`.
- **Companion definitivo (T-015, 70 %):** seleccionado el **Xiaomi 14T** (`docs/companion_movil.md`). Qwen2.5-VL-3B en 10–15 s por imagen. Enlace: el móvil crea la WiFi y el ESP32 de Juanjo se conecta a ella. Propuesta: MAVLink directo, sin ROS 2, pendiente de acordar con Juanjo. Faltan las pruebas P1–P3 (T-019 a T-021).
- **Portátil:** Ubuntu 26.04, repo clonado y ArduPilot descargado en `~/Herramientas/RRA/ardupilot`. Pendiente compilar `Rover-4.7.2` (T-012, aplazada). Tutorial: `docs/instalacion_portatil.md`.
- **Repo sincronizado** con los cambios de Juanjo (falta `git pull` en el portátil).
- El plan antiguo (roadmap, T-003 a T-010) supone empezar de cero y está a medio replantear (T-017).

## Próximos pasos
1. Hablar con Juanjo: las preguntas de `docs/companion_movil.md` §7 y las reglas del acceso remoto (T-022, fase 0).
2. T-019 · Prueba de aguante de Termux 24 h en el móvil.
3. T-020 · LLM en el móvil: modelo, tiempo, calor y batería.
4. T-017 · Acabar de replantear tareas y roadmap con la situación real.
5. T-012 → T-021 · SITL 4.7.2 en el portátil y después el móvil hablando con el simulador.

## Riesgos y dudas
- **Seguridad física:** nada de órdenes de movimiento al rover real sin Juanjo presente con la emisora. Desde casa (VPN), solo lectura.
- Móvil: que Android pare los procesos en segundo plano, el calor y la batería. Se comprueba con P1 y P2.
- MAVLink directo frente al contrato ROS 2 de Juanjo: decisión pendiente.
- Faltan el `.param` completo de la H743 y varios documentos que el README y el roadmap enlazan. Están en el equipo de Juanjo.
- Juanjo también edita el README, el roadmap y ESTADO: hay que acordar quién toca qué (T-009).
- La WiFi de la Orange Pi tiene cortes sin causa conocida.
- `CLAUDE.md` apunta a `/home/marti/HQ/...`; en el portátil falta HQ (T-013). El código de HQ sigue sin commit ni remoto.
