[![License][license-shield]][license]
[![ESPHome release][esphome-release-shield]][esphome-release]

[license-shield]: https://img.shields.io/static/v1?label=License&message=MIT&color=orange&logo=license
[license]: https://opensource.org/licenses/MIT
[esphome-release-shield]: https://img.shields.io/github/v/release/esphome/esphome?label=ESPHome&color=green&logo=esphome
[esphome-release]: https://GitHub.com/esphome/esphome/releases/

<div align="center">
  <h1>🔆 Двухканальная кнопка</h1>
  <br/>
</div>

> ⚠️ **Важно**: Перед прошивкой на ESPHome обязательно посмотрите LOG устройства и сделайте **резервную копию (backup)**.

---

## 📌 Особенности устройства

В данном выключателе **отсутствуют датчики и диммер** (шума, движения, освещённости, температуры/влажности).  


---

## ✨ Реализованные функции


### 🎨 Подсветка
| № | Функция |
|:--:|---------|
| 1 | Адресная RGB-подсветка сенсорных кнопок (цвет + яркость для состояний: нажата / включено / выключено) |
| 2 | Режим **«Ночник»** — три вертикальных адресных светодиода (настраиваемые цвет и яркость) |
| 3 | Мигание вертикальных светодиодов при подключении к Wi-Fi |

### 📶 Беспроводные интерфейсы
| № | Функция |
|:--:|---------|
| 4 | Поддержка **BLE** (Bluetooth Low Energy) |

### 🌡️ Мониторинг
| № | Функция |
|:--:|---------|
| 11 | Датчик температуры процессора |

---

## 📊 Краткая спецификация

| Параметр | Значение |
|----------|----------|
| BLE | ✅ |
| Подсветка | Адресные RGB-светодиоды |
| Мониторинг | температура процессора |


---

##  Прошивка 
1. **Подключите USB-UART программатор** к контактам ESP32 на плате:

   | Программатор | Плата  |
   | :--- | :--- |
   | GND | GND |
   | TX  | RX  |
   | RX  | TX  |
   | 5V  | 5V  |

2. **Переведите ESP32 в режим загрузчика**: замкните **DIO**  на **GND**  подайте питание

3. **Считайте дамп** с помощью `esptool.py
`. Для ESP32-PICO-V3-02 с 8 МБ флеш-памяти (стандартный объём для этой модели) команда будет такой:


```
   
bash esptool.py --port COM4 read_flash 0x0 0x800000 factory_backup.bin

```

   * Замените `COM4` на ваш порт.
   * `0x800000` — это 8 МБ. Если у вас 4 МБ, используйте `0x400000`.

<img src="./images/firmware.jpg" width="300">

<div align="center">
  <sub>
    💡 Разработано для ESPHome | 
    📦 Требуется ESPHome 2026.4+
  </sub>
</div>
