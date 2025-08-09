# LoRaBot Alert – Receptor

## 📌 Descrição
Este projeto implementa um **Receptor LoRa** baseado na plataforma **BitDogLab (RP2040)** e no módulo **RFM95W (SX1276)** para receber e interpretar dados de **Roll** e **Pitch** transmitidos via LoRa.  
A aplicação foi desenvolvida no contexto da disciplina **Comunicação em IoT – Parte 5**, seguindo a prática proposta em 05/08/2025.  
O sistema exibe no **Monitor Serial** e no **display OLED SSD1306** as medições recebidas, classificando-as como:
- **OK** – operação normal  
- **RAMPA** – inclinação frontal/aclive/declive acentuado  
- **RISCO_TOMBAR** – inclinação lateral excessiva  
- **QUEDA** – inclinação extrema indicando capotamento ou queda

---

## 🛠️ Hardware Utilizado
- **Placa**: BitDogLab com RP2040  
- **Módulo LoRa**: RFM95W (SX1276) – SPI  
- **Display OLED**: SSD1306 – I²C  
- **Cabos jumper** para conexões SPI e I²C  
- **Fonte de alimentação**: USB ou bateria (5V)

---

## 🔌 Conexões

### SPI – LoRa RFM95W
| RFM95W | BitDogLab (RP2040) |
|--------|-------------------|
| MISO   | GP16 |
| MOSI   | GP19 |
| SCK    | GP18 |
| CS     | GP17 |
| RST    | GP20 |
| GND    | GND  |
| VCC    | 3V3  |

### I²C – Display OLED SSD1306
| OLED   | BitDogLab (RP2040) |
|--------|-------------------|
| SDA    | GP14 |
| SCL    | GP15 |
| GND    | GND  |
| VCC    | 3V3  |

---