# 📐 Ball and Beam Control System (Arduino + HC-SR04 + SG90)

Protótipo de um sistema clássico de controle **Ball and Beam (Bola e Viga)** utilizando **Arduino UNO**, sensor ultrassônico **HC-SR04**, micro servo motor **SG90** e estrutura de gangorra com pivô central e acionamento por fio/linha.

## Visão Geral do Projeto

O sistema mede continuamente a posição de uma esfera ao longo de uma viga inclinável por meio de um sensor ultrassônico e ajusta o ângulo da viga via controlador **PID** para manter a esfera próxima à posição desejada (`SETPOINT`).

A montagem adota um **pivô central** para sustentar o peso da viga e da esfera, enquanto o micro servo atua por **tração via fio/linha**, reduzindo o esforço direto no eixo do motor.

## Hardware Utilizado

- **Microcontrolador:** Arduino UNO
- **Sensor de posição:** Ultrassônico HC-SR04
- **Atuador:** Micro servo motor SG90
- **Estrutura mecânica:** Viga com calha lateral, suporte com pivô central e fio/linha de acionamento
- **Alimentação e prototipagem:** Protoboard, jumpers e alimentação estável com **GND comum** entre os componentes

## Pinagem

| Componente | Pino do Componente | Pino no Arduino UNO |
| :--- | :--- | :--- |
| HC-SR04 | `VCC` | `5V` |
| HC-SR04 | `GND` | `GND` |
| HC-SR04 | `TRIG` | `D9` |
| HC-SR04 | `ECHO` | `D10` |
| Servo SG90 | Sinal | `D3` |
| Servo SG90 | `GND` | `GND` (comum) |

## Como Calibrar e Executar

1. **Monte a estrutura física:** Fixe o pivô central, posicione a viga com bordas laterais, conecte o fio de acionamento ao servo e alinhe o HC-SR04 ao longo da viga.
2. **Carregue o código de calibração:** Abra o **Serial Monitor** a `115200` baud e utilize os comandos disponíveis (`c`, `+`, `-`, `v`, `s`) para encontrar o `ANGULO_NIVEL` e validar as leituras de distância.
3. **Configure o PID:** Atualize `ANGULO_NIVEL` e `SETPOINT` no código PID de acordo com a geometria da sua viga, carregue o sketch e faça o ajuste fino de `Kp`, `Ki` e `Kd` observando o Serial Monitor / Serial Plotter.

## Estrutura do Repositório

- `calibracao_ball_and_beam.ino` — Rotina interativa para nivelamento, varredura e teste de leitura/resposta.
- `controle_pid_ball_and_beam.ino` — Malha de controle PID para posicionamento da esfera.
- `README.md` — Documentação do projeto.
