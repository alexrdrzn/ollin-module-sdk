# CLAUDE.md · ollin-module-sdk

Este repositorio es el SDK para fabricantes de módulos de expansión (Oubliq y terceros) y contiene los firmwares de ejemplo de los primeros módulos.

## Alcance de este repositorio

- **Sí:** OllinBus del lado módulo (identificación, enumeración por línea de habilitación encadenada, parámetros, intercambio cíclico, watchdog con valores de sustitución, diagnóstico); librerías de referencia en C y Rust; firmwares de ejemplo (DI16, DO16, AI4 sobre STM32G0 con FDCAN); descriptores de esos módulos; herramienta de conformidad.
- **No:** el maestro del bus en la CPU (`ollin-plc`).

## Conceptos clave (detalle en el roadmap y decisiones de `ollin`)

- **Bus:** CAN-FD con protocolo propio **OllinBus** (D11), inspirado en conceptos de CANopen; Cyphal como referencia de diseño.
- **Posición en el rack:** línea de habilitación encadenada; la CPU asigna la dirección = slot en orden físico.
- **Identidad:** `vendor_id` + `product_id` + revisión de hardware + versión de firmware + número de serie. Los `vendor_id` se registran en `ollin/registry/vendors.yaml`.
- **Seguridad:** si no hay tráfico en el bus durante `watchdog_ms`, las salidas van a su valor de sustitución.

## Especificaciones que implementa

| Especificación | Papel |
|---|---|
| [0002 Descriptores](https://github.com/alexrdrzn/ollin/blob/main/docs/specs/0002-device-descriptor.md) | Publica los descriptores de los módulos |
| 0005 OllinBus *(pendiente)* | Esclavo |

## Ecosistema Ollin

Ollin es una plataforma abierta para programar PLCs: IDE, runtime, simulador, vPLC, HMI y hardware modular. Está repartida en varios repositorios:

| Repositorio | Contenido |
|---|---|
| [`ollin`](https://github.com/alexrdrzn/ollin) | **Fuente de verdad**: visión, roadmap, decisiones, matriz de compatibilidad y especificaciones compartidas |
| [`ollin-studio`](https://github.com/alexrdrzn/ollin-studio) | IDE (Tauri, escritorio y web): editores PLC (LD, FBD, SFC, ST), HMI, variadores y servos; compilador; simulador; MCP |
| [`ollin-link`](https://github.com/alexrdrzn/ollin-link) | Protocolo entre clientes (Studio, HMI, MCP) y dispositivos (PLC, vPLC, simulador): especificación y librería |
| [`ollin-runtime`](https://github.com/alexrdrzn/ollin-runtime) | Motor de ejecución WASM, ciclo de scan, forzado y watchdog; sin hardware. Incluye el vPLC |
| [`ollin-plc`](https://github.com/alexrdrzn/ollin-plc) | Firmware del PLC (ESP32-S3), OllinBus del lado CPU, hardware y descriptores de las CPUs Oubliq |
| [`ollin-module-sdk`](https://github.com/alexrdrzn/ollin-module-sdk) | SDK de módulos de expansión, OllinBus del lado módulo, firmwares de ejemplo, herramienta de conformidad |

## Reglas para trabajar en el ecosistema

1. **`ollin` es la fuente de verdad.** Antes de implementar algo que toque un contrato entre repositorios (formato de proyecto, descriptores, ABI, ollin-link, OllinBus), lee la especificación vigente en [`ollin/docs/specs`](https://github.com/alexrdrzn/ollin/tree/main/docs/specs). Si la sesión no tiene `ollin` conectado y hace falta, conéctalo en modo solo lectura en vez de suponer.
2. **Primero la especificación, después el código.** Si un cambio altera un contrato, primero se actualiza la especificación (en `ollin` o en el repositorio dueño de esa especificación) y se registra la decisión en `ollin/docs/decisions.md`.
3. **No duplicar documentación entre repositorios.** Se enlaza a la especificación; no se copia.
4. **Idioma:** documentación y especificaciones en español; código, identificadores, nombres de crates y mensajes de commit en inglés.
5. **Licencia:** MIT/Apache-2.0. No agregar dependencias GPL o AGPL.
6. **Ramas:** el trabajo va en ramas y se integra a `main` por pull request.
