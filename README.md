# 📐 Ball and Beam PID Controller (Arduino UNO)

Protótipo de sistema de controle em malha fechada **Bola e Viga (Ball and Beam)** utilizando **Arduino UNO**, sensor ultrassônico **HC-SR04** e micro servo **SG90**, com estrutura mecânica de pivô central e atuação por tração via fio.

## Visão Geral do Sistema

O controlador lê continuamente a posição da bola ao longo da viga por meio do sensor ultrassônico, calcula o erro em relação ao `setpoint` definido e ajusta o ângulo do servo motor por meio de um **controlador PID** discreto com anti-windup simples e limitação de atuação.

- **Sensor:** HC-SR04 (medição de distância em centímetros)
- **Atuador:** Micro servo SG90 (tração por linha/fio sobre viga com pivô central)
- **Frequência de controle:** ~33 Hz (`dt >= 30 ms`)
- **Telemetria:** Monitor / Plotter Serial a `115200` baud

## Hardware e Pinagem

| Componente | Pino / Conexão | Observação |
| :--- | :--- | :--- |
| HC-SR04 `TRIG` | Pino `9` | Saída de pulso de disparo |
| HC-SR04 `ECHO` | Pino `10` | Entrada de pulso de retorno |
| HC-SR04 `VCC` / `GND` | `5V` / `GND` | Manter referência de terra comum |
| SG90 Sinal | Pino `3` | Controle PWM via biblioteca `Servo.h` |
| SG90 Alimentação / `GND` | Fonte estável / `GND` comum | Evita quedas de tensão e esforço excessivo |

## Estrutura do Repositório

```text
.
├── README.md
└── firmware/
    └── ball_and_beam_pid.ino
