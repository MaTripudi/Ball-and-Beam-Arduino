# Ball and Beam Control System (Arduino UNO + HC-SR04 + SG90)

Protótipo didático de um sistema **Ball and Beam (Bola e Viga)** utilizando **Arduino UNO**, **sensor ultrassônico HC-SR04**, **micro servo motor SG90** e controle **PID**, montado com pivô central e acionamento por linha/fio para reduzir esforço direto sobre o eixo do servo.

## Arquitetura do Sistema

- **Sensor de posição:** HC-SR04 posicionado em uma extremidade da viga para medir a distância da bola ao longo da calha.
- **Atuação:** Micro servo SG90 conectado por linha/fio a uma extremidade da viga, que gira em torno de um apoio central (pivô).
- **Controle:** Loop PID discreto em malha fechada (`Kp`, `Ki`, `Kd`) com saturação de ângulo (`LIMITE_ANGULO`) e *anti-windup* no termo integral.

## Materiais Necessários

- 1x Arduino UNO + cabo USB
- 1x Sensor ultrassônico HC-SR04
- 1x Micro servo motor SG90 + braço/paleta
- Estrutura para viga com bordas laterais (calha), suporte central (pivô) e linha/fio de tração
- 1x Bolinha leve e lisa
- Fonte de alimentação estável (5V), protoboard, jumpers e materiais de fixação/isolamento (com **GND comum** entre fonte, servo e Arduino)

## Ligações (Pinagem)

| Componente | Pino do Componente | Conexão |
| :--- | :--- | :--- |
| HC-SR04 | `VCC` | `5V` (Arduino) |
| HC-SR04 | `GND` | `GND` comum |
| HC-SR04 | `TRIG` | Pino `9` (Arduino) |
| HC-SR04 | `ECHO` | Pino `10` (Arduino) |
| SG90 | `VCC` | Fonte externa estável (5V) |
| SG90 | `GND` | `GND` comum (Arduino + Fonte) |
| SG90 | `Sinal` | Pino `3` (Arduino) |

## Passo a Passo de Montagem e Calibração

1. **Montagem mecânica:** Construa a viga em calha com bordas baixas para evitar quedas laterais, apoie o centro sobre um pivô estável e conecte o fio de tração do braço do servo até a extremidade da viga sem folga excessiva nem tensão extrema.
2. **Conexão elétrica:** Realize as ligações com a fonte desligada, isole os contatos e garanta o aterramento comum (`GND`) entre a fonte e o Arduino.
3. **Calibração do nível:** Carregue o código na Arduino IDE, abra o **Serial Monitor** a **115200 baud**, use `+` e `-` para encontrar o ângulo em que a viga fica nivelada e atualize `ANGULO_NIVEL`.
4. **Validação do sensor e direção:** Teste a leitura da distância com a bola/objeto ao longo da viga e ative o modo espelho (`s`) para verificar a resposta. Se a inclinação ocorrer no sentido oposto ao desejado, altere `INVERTER_PID` para `true`.
5. **Ajuste do PID:** Ajuste `SETPOINT` para a posição alvo desejada na viga e envie `p` no Serial Monitor para iniciar o controle PID, refinando `Kp`, `Ki` e `Kd` gradualmente.

## Comandos no Serial Monitor (115200 baud)

- `c` — Move o servo para `ANGULO_NIVEL`
- `+` / `-` — Ajusta o ângulo em `+5` ou `-5` graus
- `v` — Executa varredura de teste do servo
- `s` — Liga/desliga o modo espelho (leitura do sensor mapeada no servo)
- `p` — Ativa o controle PID
- `m` — Retorna ao modo manual/calibração

## Código Fonte

O código completo em C++ (`Arduino`) está incluído neste repositório (ex.: `ball_and_beam_pid.ino`).
