# JammerSound

**Sistema multi-vector de intervención de bocinas no autorizadas, fundamentado en electromagnetismo de campo cercano, acústica no-lineal, procesamiento adaptativo y resonancia de cavidades.**

Proyecto de hackathon — Ingeniería Física + Telecomunicaciones.

## Tesis

Demostrar que es posible **inyectar audio arbitrario (mensaje o ruido) en una bocina ajena, sin acceso físico al equipo víctima**, atacando la capa apropiada según el tipo de conexión. El sistema clasifica autónomamente el tipo de víctima y elige el vector óptimo de intervención.

## Vectores de intervención

| Vector | Capa atacada | Mecanismo | Ecuación dominante |
|---|---|---|---|
| **A — Bluetooth** | Protocolo / RF | Hijack A2DP con ESP32 como fuente | Shannon + GFSK BER |
| **B — EM Inducción** | Cable eléctrico | Acoplamiento inductivo + demod Volterra del amp | Maxwell + Volterra orden 3 |
| **C — Paramétrico activo** | Acústica de aire | ANC anti-fase + inyección direccional | Westervelt → Berktay + FxLMS |
| **D — Helmholtz** | Acústica de cavidades | Identificación de f_H + tono resonante | Helmholtz cavity resonance |

## Equipo

| Persona | Rol | Responsabilidad |
|---|---|---|
| **A** | Teórico / Software | Whitepaper, simulaciones, firmware DSP, clasificador, documentación |
| **B** | Físico / Hardware | Circuitos RF, bobinas, array US, mediciones, integración mecánica |

## Estructura del repositorio

```
JammerSound/
├── docs/              # whitepaper LaTeX, paper, poster, pitch deck
├── sim/               # notebooks Jupyter de simulación numérica
├── firmware/
│   ├── esp32_bt/      # Vector A: hijack Bluetooth A2DP
│   ├── esp32_em/      # Vector B: generador AM para inducción
│   └── teensy_anc/    # Vector C: FxLMS + Berktay, Vector D: identificación Helmholtz
├── hardware/
│   ├── schematics/    # esquemáticos KiCad
│   ├── pcb/           # diseños PCB
│   └── bom/           # listas de materiales
├── media/             # fotos, videos, gráficas
└── scripts/           # utilidades (procesamiento audio, análisis)
```

## BOM consolidado (~$148 USD)

| Componente | Cant | Costo | Usado por |
|---|---|---|---|
| ESP32 (1 ya en stock, comprar 1 más) | 2 | $5 | Vectores A, detección, control |
| Teensy 4.1 + Audio Shield | 1 | $40 | DSP (FxLMS, Berktay), integración |
| Módulo si5351 generador RF | 1 | $5 | Vector B portadora |
| Multiplicador analógico AD633 | 1 | $3 | Vector B modulación AM |
| MOSFET RF IRF510 o RD06HHF1 | 1 | $3 | Vector B amplificador |
| Núcleo ferrita en U + alambre AWG 24 | – | $4 | Vector B bobina emisora |
| Amplificador clase D PAM8403 | 1 | $2 | Bocina víctima Vector B |
| Bocina pasiva 4Ω 3W | 1 | $4 | Víctima Vector B y D |
| Bocina BT genérica | 1 | $12 | Víctima Vector A |
| 16× transductor US MA40S4S 40 kHz | 16 | $25 | Vector C array (sourced) |
| Driver MOSFET TC4427 | 4 | $4 | Vector C driving |
| MOSFET IRLZ44N | 4 | $3 | Vector C switching |
| Step-up XL6009 24V | 1 | $3 | Vector C fuente (sourced) |
| 4× micrófono MEMS INMP441 (I²S) | 4 | $12 | Detección, mic de referencia C |
| Micrófono electret + LM386 | 1 | $3 | Mediciones SPL y barrido D |
| Display OLED 0.96" I²C | 1 | $4 | Interfaz |
| Antena PCB direccional 2.4 GHz (o Yagi DIY) | 1 | $4 | Vector A ganancia |
| Perfboard, cables, conectores, componentes pasivos | – | $20 | Varios |
| Margen para imprevistos | – | $20 | Reemplazos |
| **Total estimado** | | **~$148** | |

## Métricas de éxito por vector

- **Vector A**: hijack en < 3 s, distancia ≥ 5 m, repetibilidad > 90% sobre n=20 intentos
- **Vector B**: SPL inducido ≥ 60 dB a 30 cm del cable víctima, con TX ≤ 1 W
- **Vector C**: reducción ≥ 10 dB del audio víctima + mensaje audible a 1 m del punto objetivo, con SPL víctima ≤ 75 dB
- **Vector D**: THD ≥ 30% en víctima dentro de 30 s de barrido de identificación

## Calendario de fases

```
Sem   1    2    3    4    5    6    7    8   | 9 onsite
F0  ▓▓
F1     ▓▓▓▓▓▓▓
F2          ▓▓▓
F3             ▓▓▓▓
F4                ▓▓▓▓▓▓▓
F5                   ▓▓▓▓▓▓▓
F6                              ▓▓▓
F7                                 ▓▓▓
F8                                    ▓▓
F9                                       ▓▓▓▓
F10                                         | ▓▓▓▓▓▓▓
```

| Fase | Nombre | Duración | Líder |
|---|---|---|---|
| F0 | Setup y arranque | 3–4 días | A + B |
| F1 | Teórica y matemática | 2 sem | A + B |
| F2 | Simulación numérica | 1 sem | A + B |
| F3 | Vector A — Bluetooth | 1.5 sem | A |
| F4 | Vector B — EM Inducción | 2 sem | B |
| F5 | Vector C — Paramétrico activo | 2 sem | A + B |
| F6 | Vector D — Helmholtz | 1 sem | B |
| F7 | Detección y clasificación | 1 sem | A |
| F8 | Integración y robustez | 4–5 días | A + B |
| F9 | Documentación final y pitch | 1 sem | A + B |
| F10 | Onsite — demo final | 1 sem | A + B |

## Consideraciones éticas y regulatorias

Este proyecto es una investigación académica sobre vulnerabilidades acústicas y electromagnéticas. Las técnicas presentadas:

- Solo se ejecutan sobre **equipos propios** dentro del laboratorio
- Las emisiones RF se mantienen dentro de potencia y banda permitidas (ISM 2.4 GHz, banda AM de propósito experimental)
- No se atacan dispositivos de terceros ni infraestructura compartida
- El whitepaper documenta **mitigaciones defensivas** para cada vector (cables blindados, ferritas, encriptación BT robusta, etc.)

## Reproducibilidad

Toda la documentación, código, esquemáticos y datos de medición se publican bajo licencia abierta al final del proyecto.

## Estado

🏗️  En desarrollo — Fase 0 (Setup).

Ver `docs/whitepaper.tex` para el documento técnico vivo, y la lista de tareas activas para el progreso detallado.
