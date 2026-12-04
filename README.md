# 📡 Identificador de Radar Automático

Dispositivo compacto para o painel do carro que **avisa quando você se aproxima de um radar de velocidade**, mostra o limite da via numa tela redonda e bipa cada vez mais rápido se você estiver acima do limite.

> **Status:** projeto em desenvolvimento. O hardware foi todo modelado em 3D e as peças estão sendo compradas; o firmware ainda não foi escrito.

## 🕹️ Protótipo 3D interativo

**[▶ Abrir o modelo 3D no navegador](https://thuts071.github.io/identificador-radar/)**

![Vista explodida do modelo 3D](docs/preview-explodido.png)

No modelo dá para:
- girar e dar zoom no aparelho;
- ver por dentro (**Raio-X**), separar as peças (**Explodido**) ou cortar a carcaça ao meio (**Corte**);
- clicar em cada componente para ver o que ele faz e como é fixado;
- **simular a aproximação de um radar**: a tela mostra a placa de limite, a distância e o arco que vai fechando, com o bipe progressivo;
- ajustar o suporte articulado (inclinação de 25° a 75° e extensão de 15 mm).

## ⚙️ Como funciona

```
GPS BN-220 ──UART──► ESP32-C3 ──SPI──► Tela redonda GC9A01
                        │  ▲
                        │  └── banco de radares gravado na flash (LittleFS)
                        └────► transistor ──► buzzer (bipe progressivo)
```

1. O **GPS** informa posição, velocidade e direção até 10 vezes por segundo.
2. O **ESP32-C3** procura, num banco de radares gravado na própria memória, o radar mais próximo **à frente e no mesmo sentido** em que o carro está andando.
3. A **zona de alerta** é dinâmica: cerca de 20 segundos antes do radar (mínimo 300 m, máximo 1000 m).
4. A **tela** mostra a placa de velocidade (R-19), a distância em metros e a velocidade atual (verde, amarelo ou vermelho).
5. Se a velocidade estiver acima do limite, o **buzzer** bipa cada vez mais rápido (de 1000 ms até 80 ms entre bipes) e vira tom contínuo nos últimos 50 m.
6. Depois de passar pelo radar, o alerta some e a tela volta a ser um velocímetro GPS.

**Importante:** o aparelho **não detecta sinal de radar**. Ele só compara a posição do GPS com um banco público de localizações, o mesmo princípio do Waze. Detectores de radar são proibidos pelo CTB; este projeto não é um.

## 🧰 Materiais

| Componente | Modelo | Função |
|---|---|---|
| Microcontrolador | ESP32-C3 Super Mini (USB-C, 4 MB) | Lê o GPS, busca radares, desenha a tela |
| Tela | Display redondo 1,28" GC9A01, 240×240, SPI | Placa de limite, distância e velocidade |
| GPS | Beitian BN-220 (u-blox M8) | Posição, velocidade e direção |
| Som | Buzzer passivo magnético 12 mm | Alerta sonoro com tom variável (PWM) |
| Driver do som | Transistor S8050 + resistor 1 kΩ + diodo 1N4148 | Protege o pino do ESP |
| Botão | Chave táctil 6×6 mm | Toque curto silencia, toque longo marca um radar novo |
| Brilho automático | LDR 5 mm + resistor 10 kΩ | Escurece a tela à noite |
| Estabilização | Capacitor 470 µF + 100 nF | Evita reinício na partida do motor |
| Carcaça e suporte | Impressão 3D em **PETG ou ASA** (não PLA: o painel passa de 70 °C) | ø46 × 22 mm, suporte com dobradiça e rótula de 17 mm |
| Fixação | Parafusos M2 e M3, fita 3M VHB | |
| Alimentação | Cabo USB-C em L + carregador veicular 12 V → USB | ~100–150 mA a 5 V |

Custo estimado para montar: **R$ 200 a 360**.

## 🔌 Pinagem (ESP32-C3 Super Mini)

| Componente | Pino | ESP32-C3 |
|---|---|---|
| Tela GC9A01 | SCL / SDA / CS / DC / RST / BLK | GPIO4 / GPIO6 / GPIO7 / GPIO5 / GPIO1 / GPIO3 |
| GPS BN-220 | TX / RX | GPIO20 / GPIO21 |
| Buzzer (via transistor) | base | GPIO10 |
| Botão | | GPIO2 (pull-up 10 kΩ) |
| LDR | divisor de tensão | GPIO0 (ADC) |

## 🗺️ Banco de radares

- **ANTT – Dados Abertos** (radares em rodovias federais concedidas, com coordenadas e limite)
- **OpenStreetMap** (`highway=speed_camera`) para completar as cidades
- Um script em Python filtra só os radares ativos, remove duplicados e gera um arquivo binário compacto (12 bytes por radar: 30 mil radares ≈ 360 KB) gravado na flash do ESP.

## 🛣️ Próximos passos

- [x] Definir componentes e pinagem
- [x] Modelar a carcaça e o suporte em 3D
- [ ] Testar tela, GPS e buzzer na protoboard
- [ ] Script do banco de radares
- [ ] Firmware: busca de radar, filtro de direção e bipe progressivo
- [ ] Interface da tela
- [ ] Imprimir a carcaça e instalar no carro

## 🧠 O que estou aprendendo

Sistemas embarcados com ESP32, comunicação UART e SPI, leitura de GPS (NMEA/UBX), geolocalização (distância e rumo entre coordenadas), tratamento de dados abertos e projeto de carcaça para impressão 3D.

## 👤 Autor

**Arthur Pereira dos Santos**, estudante de Engenharia da Computação no UniCEUB
[LinkedIn](https://www.linkedin.com/in/arthurps) · [Portfólio](https://thuts071.github.io/portfolio_arthurps)
