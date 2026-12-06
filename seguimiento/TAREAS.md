---
tipo: tareas
---
# Tareas · Rover Rural Autónomo — Software

## T-001 · Poner el proyecto al día
- estado: hecha
- importante: sí
- urgente: no
- cuando:
- vence:
- estimacion: 1h
- avance: 100%
- inicio: 2026-11-08 12:39
- fin: 2026-11-08 12:45
- depende:
- origen: humano

Alcance: leer README y código, escribir ESTADO.md y partir el trabajo pendiente en tareas.
Hecho cuando: ESTADO.md describe dónde estamos y hay al menos tres tareas con estimación.

## T-002 · .gitignore y primer commit del seguimiento HQ
- estado: hecha
- importante: sí
- urgente: sí
- cuando:
- vence:
- estimacion: 20min
- avance: 100%
- inicio: 2026-11-08 12:46
- fin: 2026-11-08 12:49
- depende: T-001
- origen: maquina

Alcance: crear `.gitignore` (tlog, parm temporales, logs voluminosos, entornos virtuales, secretos/NTRIP), hacer commit de `CLAUDE.md`, `seguimiento/` y `.gitignore`, y subirlo a GitHub para que el socio lo tenga. Configurar `pull.rebase true` en el repo.
Hecho cuando: `git status` limpio y `origin/main` contiene el seguimiento.

## T-003 · Completar el registro del entorno de desarrollo
- estado: pendiente
- importante: sí
- urgente: no
- cuando:
- vence:
- estimacion: 30min
- avance: 0%
- inicio:
- fin:
- depende: T-012
- origen: maquina

Alcance: añadir a `docs/entorno_de_desarrollo.md` lo que falta para reproducir el entorno: ruta y commit de ArduPilot (`~/src/ardupilot`, `eb8b5180a1`), venv (`~/venv-ardupilot`), versiones de MAVProxy (1.8.75) y pymavlink (2.4.50), kernel actual, y que el instalador no llegó a escribir el PATH en `~/.profile`. Entregable «lista de herramientas y versiones» de la etapa 0.
Hecho cuando: otra persona podría reconstruir el entorno leyendo solo ese documento.

## T-004 · Glosario del proyecto
- estado: pendiente
- importante: no
- urgente: no
- cuando:
- vence:
- estimacion: 45min
- avance: 0%
- inicio:
- fin:
- depende:
- origen: maquina

Alcance: `docs/glosario.md` con los términos de las etapas 0–2 (SITL, MAVLink, ArduRover, HEARTBEAT, modo, failsafe, waypoint, GNSS/RTK, fix_type, telemetría, estación de control…). Entregable de la etapa 0.
Hecho cuando: el glosario existe y cubre los términos usados en el diario y en el roadmap hasta la etapa 2.

## T-005 · Arranque y parada repetibles de SITL
- estado: pendiente
- importante: sí
- urgente: sí
- cuando:
- vence:
- estimacion: 1h30
- avance: 0%
- inicio:
- fin:
- depende: T-012
- origen: maquina

Alcance: `scripts/sitl.sh` (arrancar con/sin consola y mapa, parar, reiniciar desde cero con `-w`) y guía `docs/sitl.md` con los pasos, el puerto `tcp:127.0.0.1:5760` y cómo comprobar que funciona. Solo simulación. Entregable principal de la etapa 1.
Hecho cuando: SITL se arranca y se para tres veces seguidas con el script, siguiendo solo la guía.

## T-006 · Guardar parametría inicial y evidencia de conexión
- estado: pendiente
- importante: sí
- urgente: no
- cuando:
- vence:
- estimacion: 30min
- avance: 0%
- inicio:
- fin:
- depende: T-005
- origen: maquina

Alcance: copiar a `config/` los parámetros de partida de SITL (con fecha y commit de ArduPilot) y guardar en `logs/` un registro corto que demuestre conexión y estado. Entregables de la etapa 1.
Hecho cuando: los archivos están versionados y el diario/devlog los cita.

## T-007 · Elegir y conectar la estación de control
- estado: pendiente
- importante: sí
- urgente: no
- cuando:
- vence:
- estimacion: 1h
- avance: 0%
- inicio:
- fin:
- depende: T-005
- origen: maquina

Alcance: decidir si basta MAVProxy o se añade QGroundControl (el roadmap propone Mission Planner o QGroundControl; en Linux, QGC). Si se elige QGC, conectarlo a SITL y ver modo, posición y avisos. Registrar la decisión como «seleccionada».
Hecho cuando: hay una decisión escrita y la estación elegida muestra modo efectivo y avisos de SITL.

## T-008 · Revisar los avisos pendientes de SITL
- estado: pendiente
- importante: no
- urgente: no
- cuando:
- vence:
- estimacion: 45min
- avance: 0%
- inicio:
- fin:
- depende: T-005
- origen: maquina

Alcance: investigar los avisos del primer arranque (ModemManager, error UTF-8 al leer la lista SRTM3, `MAV Errors: 3`) y los mensajes de salud del autopiloto. Cierra el criterio de la etapa 1 «identificar los avisos del autopiloto».
Hecho cuando: cada aviso está explicado o descartado en el devlog.

## T-009 · Propuesta de cambios al README
- estado: pendiente
- importante: no
- urgente: no
- cuando:
- vence:
- estimacion: 20min
- avance: 0%
- inicio:
- fin:
- depende:
- origen: maquina

Alcance: propuesta en `seguimiento/propuestas/` para: (1) diario `docs/diario.md` vs devlog de HQ; (2) numeración de etapas 1–9 del README frente a 0–9 del roadmap; (3) sección «Uso con Codex» frente a /empezar y /cerrar; (4) cómo se coordina el repo con el socio (pull --rebase, carpetas); (5) ROS 2 Jazzy → Lyrical Luth y Ubuntu 26.04 (decisión del socio del 2026-11-08), en el README y en el roadmap.
Hecho cuando: la propuesta existe y el usuario la ha aceptado o descartado.

## T-010 · Programa de lectura de estado (etapa 2)
- estado: pendiente
- importante: sí
- urgente: no
- cuando:
- vence:
- estimacion: 1d
- avance: 0%
- inicio:
- fin:
- depende: T-005, T-007
- origen: maquina

Alcance: programa Python de solo lectura que se conecta a SITL y muestra conexión, modo, armado, posición, velocidad, batería y avisos; marca datos antiguos y guarda un log con hora y estado de conexión. Sin enviar órdenes. Se partirá en subtareas cuando empiece.
Hecho cuando: cumple el criterio de la etapa 2 del roadmap (no presenta como actual un dato perdido y el log permite reconstruir una desconexión).

## T-011 · Preparar el portátil (SO y base)
- estado: hecha
- importante: sí
- urgente: sí
- cuando:
- vence:
- estimacion: 2h
- avance: 100%
- inicio: 2026-11-08 17:26
- fin: 2026-11-08 18:06
- depende:
- origen: maquina

Alcance: pasos 0 a 3 de `docs/migracion_portatil.md`: apuntar los datos del portátil, decidir e instalar el SO (propuesta: Ubuntu 24.04 LTS), paquetes base, git, clave SSH para GitHub y clonar RRA en `~/Documentos/Personal/RRA`.
Hecho cuando: en el portátil, `git pull` funciona en RRA y los datos del equipo y la decisión del SO están escritos.

## T-012 · ArduPilot SITL en el portátil y verificación
- estado: en-curso
- importante: sí
- urgente: sí
- cuando:
- vence:
- estimacion: 2h
- avance: 10%
- inicio: 2026-11-08 18:25
- fin:
- depende: T-011
- origen: maquina

Versión resuelta (2026-11-08): **Rover-4.7.2**, la de la H743-WLITE de Juanjo (Mission Planner: compilación `fb773567`). Los parámetros completos de su H743 aún no están; se cargarán cuando lleguen.

Alcance: pasos 4 y 5 de `docs/migracion_portatil.md`: decidir la versión de ArduPilot (mismo commit o la estable de Rover, consultándolo con el socio), instalar las dependencias, compilar SITL y pasar la lista de verificación. Solo simulación.
Hecho cuando: todas las casillas del paso 5 están marcadas y el resultado está en el devlog.

## T-013 · Flujo HQ en el portátil y sincronización con el panel
- estado: pendiente
- importante: sí
- urgente: no
- cuando:
- vence:
- estimacion: 1h
- avance: 0%
- inicio:
- fin:
- depende: T-011
- origen: maquina

Alcance: pasos 6 y 7 de `docs/migracion_portatil.md`: Claude Code, `/empezar` y `/cerrar` en el portátil, resolver la ruta de `METODOLOGIA.md` (propuesta: dar a HQ un commit y un remoto privado) y comprobar el ciclo portátil → push → pull en el PC principal → panel.
Hecho cuando: una sesión cerrada en el portátil aparece en el panel HQ del PC principal.

## T-014 · Limpiar ArduPilot del PC principal
- estado: pendiente
- importante: no
- urgente: no
- cuando:
- vence:
- estimacion: 20min
- avance: 0%
- inicio:
- fin:
- depende: T-012, T-006
- origen: maquina

Alcance: paso 9 de `docs/migracion_portatil.md`: después de confirmarlo, borrar `~/src/ardupilot` y `~/venv-ardupilot` (3,5 GB). No se tocan los paquetes de apt.
Hecho cuando: el PC principal ya no tiene ArduPilot y el portátil sigue pasando la verificación.

## T-015 · Estudiar el móvil (u otro hardware) como Companion definitivo
- estado: en-curso
- importante: sí
- urgente: no
- cuando:
- vence:
- estimacion: 3h
- avance: 70%
- inicio: 2026-11-08 22:54
- fin:
- depende: T-012
- origen: maquina

Alcance: estudio, sin implementar todavía. Idea del usuario y su socio: un móvil a bordo, con Termux y un LLM con visión pequeño, que mira con la cámara y **pide** acciones a la H743 por MAVLink (por ejemplo, HOLD si hay un obstáculo). Nunca controla directamente el motor ni la dirección: ArduRover conserva el control y los failsafes. Revisar: (1) la conexión con la H743, por WiFi con un puente ESP32 en un puerto serie libre (propuesta) o por USB OTG (difícil en Termux sin root); (2) pymavlink en Termux; (3) qué LLM con visión cabe en el móvil y cuánto tarda por imagen; (4) calor y batería; (5) qué puerto libre y qué módulo propone el socio. Primera prueba prevista: el móvil conectado por WiFi a SITL en el portátil. Es la etapa 8 del roadmap («solo si aporta una mejora demostrable»).
Hecho cuando: hay un documento en `docs/` con la arquitectura propuesta, las opciones de conexión, la latencia medida o estimada del LLM y las preguntas para el socio, y el usuario lo ha revisado.
Decisión (2026-11-08, acordada con Juanjo): **el Companion definitivo lo hacemos el usuario y Claude**. El móvil es el candidato porque ya lo tiene; otra opción tendría que ser claramente mejor, porque habría que comprarla. El estudio compara el móvil con alternativas y tiene en cuenta el contrato de Juanjo (`docs/companion_handoff_martin_2026-11-08/CONTRATO_INTEGRACION_COMPANION.md`).

## T-016 · Sincronizar el repo con los cambios de Juanjo
- estado: en-curso
- importante: sí
- urgente: sí
- cuando:
- vence:
- estimacion: 45min
- avance: 90%
- inicio: 2026-11-08 22:33
- fin:
- depende:
- origen: maquina

Alcance: Juanjo subió 6 commits el 2026-11-08 (de `efcdea6` a `9a11cc8`, 172 archivos: `codex_handoff/`, paquete del Companion, inventario de hardware, cambios en README, roadmap, `docs/diario.md` y `seguimiento/ESTADO.md`). En el PC principal hay un commit local (`f238957`) y cambios sin commit de las sesiones del 2026-11-08. Conflictos previstos: `README.md` (el usuario y Juanjo cambiaron la misma línea de ROS 2) y `seguimiento/ESTADO.md` (Juanjo añadió un aviso; aquí se regeneró). Hacer commit de lo local, `git pull --rebase`, resolver los conflictos con el usuario (el README es suyo) y `git push`. Después, `git pull` en el portátil.
Hecho cuando: `main` local y `origin/main` coinciden en el PC principal y en el portátil.

## T-017 · Revisar el paquete de Juanjo y replanificar
- estado: en-curso
- importante: sí
- urgente: sí
- cuando:
- vence:
- estimacion: 2h
- avance: 50%
- inicio: 2026-11-08 22:42
- fin:
- depende: T-016
- origen: maquina

Alcance: leer con el usuario `docs/INVENTARIO_HARDWARE_COMPANION.md`, `docs/companion_handoff_martin_2026-11-08/` (sobre todo `CONTRATO_INTEGRACION_COMPANION.md`, con 7 acuerdos pendientes con Martín) y `codex_handoff/ESTADO_ACTUAL.md` y `PLAN_SIGUIENTES_PASOS.md`. Novedades: H743-WLITE (no WING V3) con ArduRover 4.7.2, rover físico con AUTO probado, Companion provisional (Orange Pi Zero 2W, Ubuntu 26.04, ROS 2 Lyrical, MAVROS) conectado por TELEM2, HC-SR04, ESP32 DroneBridge y pruebas SITL de las fases 3 y 4 ya hechas por Juanjo. Replantear ESTADO.md y las tareas T-003 a T-015 (qué sobra, qué cambia y qué falta), y decidir el papel del usuario («Companion definitivo»).
Hecho cuando: el usuario entiende el paquete, ESTADO.md y TAREAS.md reflejan la situación real y hay una lista de respuestas o preguntas para Juanjo sobre los acuerdos pendientes.

## T-018 · ROS 2 Lyrical en el portátil y reproducir la grabación real del rover
- estado: pendiente
- importante: sí
- urgente: no
- cuando:
- vence:
- estimacion: 2h
- avance: 0%
- inicio:
- fin:
- depende: T-016
- origen: maquina

Alcance: instalar ROS 2 Lyrical (ros-base) y `mavros_msgs` en el portátil (Ubuntu 26.04, el mismo entorno que la Orange Pi de Juanjo), en `~/Herramientas/RRA` si procede, y reproducir la rosbag real de `docs/companion_handoff_martin_2026-11-08/` en un dominio aislado. Ver posición, estado, batería y sonar del rover real. Añadir la fase al tutorial `docs/instalacion_portatil.md`.
Hecho cuando: `ros2 bag info` y `ros2 bag play` funcionan en el portátil y se ve al menos el tópico de estado y el del sonar.

## T-019 · Prueba P1: aguante de Termux en el móvil
- estado: pendiente
- importante: sí
- urgente: no
- cuando:
- vence:
- estimacion: 1h (+24 h de espera)
- avance: 0%
- inicio:
- fin:
- depende: T-015
- origen: maquina

Alcance: en el Xiaomi 14T, un `.py` en Termux que escribe un registro con la hora cada minuto, con wakelock (`termux-wake-lock`) y sin optimización de batería para Termux. Dejarlo 24 h con la pantalla apagada. Ver `docs/companion_movil.md`, sección 6.
Hecho cuando: hay un registro de 24 h sin huecos (o los huecos están explicados) y el resultado está en el devlog.

## T-020 · Prueba P2: LLM con visión en el móvil (tiempo, calor y batería)
- estado: pendiente
- importante: sí
- urgente: no
- cuando:
- vence:
- estimacion: 2h
- avance: 0%
- inicio:
- fin:
- depende: T-015
- origen: maquina

Alcance: comprobar si sigue instalado el Qwen2.5-VL-3B del Xiaomi 14T y con qué programa (¿ollama?). Documentar el modelo, el programa y la versión. Medir el tiempo por imagen, la temperatura y la batería durante 1 h con una consulta por minuto, y repetir al sol. Mirar si se puede usar la NPU.
Hecho cuando: los datos medidos están en `docs/companion_movil.md` y en el devlog.

## T-021 · Prueba P3: el móvil habla MAVLink con SITL
- estado: pendiente
- importante: sí
- urgente: no
- cuando:
- vence:
- estimacion: 2h
- avance: 0%
- inicio:
- fin:
- depende: T-012, T-015
- origen: maquina

Alcance: pymavlink en Termux; conexión por WiFi a SITL 4.7.2 en el portátil; leer el estado (HEARTBEAT, modo, posición) y pedir un cambio de modo (HOLD). Solo simulación.
Hecho cuando: el móvil lee el estado de SITL y cambia el modo, y está documentado.

## T-022 · Acceso remoto a la Orange Pi por WireGuard (fases 0–2, solo lectura)
- estado: pendiente
- importante: sí
- urgente: no
- cuando:
- vence:
- estimacion: 3h
- avance: 0%
- inicio:
- fin:
- depende:
- origen: maquina

Alcance: conectar la Orange Pi de Juanjo al servidor WireGuard del usuario para trabajar con el rover real desde casa. Fase 0: acordar con Juanjo las reglas (es su equipo; desde casa, solo lectura; órdenes solo con él presente y con la emisora; un solo mando a la vez). Fase 1: cliente WireGuard en la Orange Pi (clave propia; AllowedIPs y cortafuegos para que solo alcance el equipo del usuario, no toda la red de casa; keepalive) y SSH desde casa. Fase 2: reenvío de MAVLink (MAVROS `gcs_url` o un repetidor) para telemetría en directo con pymavlink o Mission Planner, y **descargar el archivo completo de parámetros de la H743**. Las fases 3–4 (órdenes) quedan fuera: serán otra tarea, con procedimiento físico. No sustituye a SITL. Tener en cuenta los cortes de WiFi de la Orange Pi.
Hecho cuando: desde casa se recibe la telemetría en directo del rover por la VPN, el `.param` completo de la H743 está en el repo y las reglas acordadas están escritas.
