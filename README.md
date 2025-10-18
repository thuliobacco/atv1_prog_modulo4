# atv1_prog_modulo4

# M4 · Semana 01 — Blink (Parte 1)

## ✅ Parte 1 — Blink no LED interno (LED_BUILTIN)
**O que foi feito:** piscar o LED on-board (“L”, pino 13).

**Como reproduzir:**
1. Arduino IDE → Tools: Board = **Arduino Uno**, Port = **(sua porta)**.
2. Cole o código abaixo e faça Upload.

**Código (Parte 1):**

void setup () {

  pinMode (LED_BUILTIN, OUTPUT);
  
}

void loop () {

  digitalWrite (LED_BUILTIN, HIGH);
  
  delay (1000);
  
  digitalWrite (LED_BUILTIN, LOW);

  delay (1000);
  
}

![Montagem do circuito](docs/montagem.jpg)

## ✅ Parte 2 — Blink Externo Tinkercad

## 🔗 Links
- Projeto Tinkercad: https://www.tinkercad.com/things/hhQDlEyplFy-epic-jaiks/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard%2Fdesigns%2Fcircuits&sharecode=iUnvULxyYWZ0gfh0x6NaUCsZk9vYuhotbis0CUHZLq8
- Código Tinkercad:

const int LED_PIN = 6;

const unsigned long ON_MS  = 500;

const unsigned long OFF_MS = 500;

void setup() {

  pinMode(LED_PIN, OUTPUT);
  
  digitalWrite(LED_PIN, LOW);
  
}

void loop() {

  digitalWrite(LED_PIN, HIGH);
  
  delay(ON_MS);
  
  digitalWrite(LED_PIN, LOW);
  
  delay(OFF_MS);
  
}


## ✅ Evidências (Parte 2)
- Protoboard + LED off-board + resistor + Arduino UNO montados
- Simulação executando sem erros (LED piscando)

## 🧪 Como reproduzir
1. Abra o link do Tinkercad e clique em **Start Simulation**.
2. Pino usado no LED: **D6**

## 💡 Código (resumo)
```cpp
const int LED_PIN = 6;
void setup(){ pinMode(LED_PIN, OUTPUT); }
void loop(){ digitalWrite(LED_PIN, HIGH); delay(500); digitalWrite(LED_PIN, LOW); delay(500); }
