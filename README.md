# Contador bidireccional módulo 4 con flip-flops JK

Diseño e implementación de un **circuito secuencial sincrónico**: un contador reversible de 2 bits (4 estados) con flip-flops JK. Muestra el estado en un **display de 7 segmentos** y en **LEDs indicadores**.

Trabajo práctico de **Sistemas Digitales**, Facultad de Ingeniería de la UBA (2025).

📄 **[Informe completo (PDF)](docs/TP_sistemas.pdf)**

![Circuito funcionando](img/circuito_s0.png)

---

## Funcionamiento

| Entrada | Función |
|---|---|
| `D` (x1) | Dirección: `1` = incrementa, `0` = decrementa |
| `E` (x2) | Habilitación: `1` = cuenta, `0` = mantiene el estado |
| `RESET` | Vuelve al estado inicial S0 (activo en alto) |
| `CLK` | Reloj |

| Salida | Función |
|---|---|
| `Q1 Q0` | Estado actual en binario |
| `a`–`g` | Segmentos del display (muestra 0 a 3) |
| LEDs S0–S3 | Un LED encendido por estado |

**Componentes:** 2 flip-flops JK, 5 AND, 4 NOR, 1 NAND.

## Diseño

### Diagrama de estados

![Diagrama de estados](img/diagrama_estados.png)

| Estado | Q1 Q0 |
|---|---|
| S0 | 00 |
| S1 | 01 |
| S2 | 10 |
| S3 | 11 |

Con `E = 1`, el contador avanza S0 → S1 → S2 → S3 → S0 si `D = 1` y retrocede si `D = 0`. Con `E = 0` se queda en el estado actual.

### Ecuaciones de excitación

Las ecuaciones salen de la tabla de excitación de los flip-flops JK, simplificada con mapas de Karnaugh:

```
J0 = K0 = E
J1 = K1 = E · (Q0 ⊙ D)        ⊙ = XNOR
```

Los dos flip-flops quedan configurados como **flip-flops T**: el bit menos significativo cambia en cada pulso habilitado, y el más significativo cambia cuando `Q0` y `D` coinciden.

### Decodificador a 7 segmentos

| Segmento | Ecuación |
|---|---|
| a | Q1 + Q0' |
| b | 1 |
| c | Q0 + Q1' |
| d | Q1 + Q0' |
| e | Q0' |
| f | Q1' · Q0' |
| g | Q1 |

### LEDs de estado

```
S0 = Q1'·Q0'    S1 = Q1'·Q0    S2 = Q1·Q0'    S3 = Q1·Q0
```

### Reset

El botón de reset va a las entradas `CLR` de los dos flip-flops y lleva el sistema a S0 en cualquier momento.

## Resultados

| S0 | S1 | S2 | S3 |
|---|---|---|---|
| ![](img/circuito_s0.png) | ![](img/circuito_s1.png) | ![](img/circuito_s2.png) | ![](img/circuito_s3.png) |

También se verificó la cuenta descendente y que el contador mantiene su estado con `E = 0` (las capturas están en el informe).

## Estructura del repositorio

```
├── docs/
│   └── TP_sistemas.pdf      # Informe completo
├── latex/                   # Fuente del informe (Overleaf)
├── img/                     # Diagramas y capturas
└── README.md
```

## Conceptos aplicados

Máquinas de estados · Flip-flops JK · Tablas de excitación · Mapas de Karnaugh · Lógica combinacional · Decodificación a 7 segmentos · Diseño sincrónico

---

**Autor:** Pedro Labollita · Estudiante de Ingeniería Electrónica, UBA
