[![License][license-shield]][license]
[![ESPHome release][esphome-release-shield]][esphome-release]

[license-shield]: https://img.shields.io/static/v1?label=License&message=MIT&color=orange&logo=license
[license]: https://opensource.org/licenses/MIT
[esphome-release-shield]: https://img.shields.io/github/v/release/esphome/esphome?label=ESPHome&color=green&logo=esphome
[esphome-release]: https://GitHub.com/esphome/esphome/releases/

<div align="center">
  <h1>🔌 Connect‑in</h1>
  <p><strong>Встраиваемое реле в подрозетник с энергомониторингом</strong></p>
  <br/>
</div>

> ⚠️ **Важно**: Перед прошивкой на ESPHome обязательно посмотрите LOG устройства и сделайте **резервную копию (backup)**.

---

## 📌 Характеристики

| Параметр | Значение |
|----------|----------|
| **Тип** | Встраиваемое реле в подрозетник |
| **Макс. нагрузка** | **16А** |
| **Энергомониторинг** | ✅ (ток, напряжение, мощность, энергия) |
| **Управление** | Wi-Fi + внешний выключатель |

---

## ✨ Особенности

| № | Особенность |
|:--:|-------------|
| 1 | Встраивается в **стандартный подрозетник** (за выключателем/розеткой) |
| 2 | Управление через **Wi-Fi** (ESPHome) |
| 3 | Подключение **внешнего выключателя** (физическая кнопка) |
| 4 | Измерение энергопотребления подключённой нагрузки |

---

## 🖼️ Внешний вид

<div align="center">

| Плата ESP | Общий вид | Монтаж |
|:---:|:---:|:---:|
| <img src="./images/esp_connect.png" width="250"> | <img src="./images/connect_in.jpg" width="250"> | <img src="./images/connect_in2.jpg" width="250"> |

</div>

---

## 🔧 Управление

| Способ | Описание |
|--------|----------|
| 📱 **Wi-Fi** | Через ESPHome / Home Assistant / MQTT |
| 🔘 **Внешний выключатель** | Физическая кнопка (обычная или сенсорная) |

> 💡 Управление с выключателя работает даже при отсутствии Wi-Fi!

---

## 📊 Функции энергомониторинга

| Измеряемый параметр | Доступность |
|---------------------|:-----------:|
| ⚡ Ток | ✅ |
| 🔌 Напряжение | ✅ |
| 💪 Мощность | ✅ |
| ⏱️ Потреблённая энергия | ✅ |

---
##  Прошивка 
1. **Подключите USB-UART программатор** к контактам ESP8266 на плате:


   | Программатор | Плата  |
   | :--- | :--- |
   | GND | GND |
   | TX  | RX  |
   | RX  | TX  |
   | 3.3V  | 3.3V  |



2. **Переведите ESP8266 в режим загрузчика**: зажмите кнопку SW1  подайте питание

3. **Считайте дамп** с помощью `esptool.py
`. Для ESP8266 с 4 МБ флеш-памяти (стандартный объём для этой модели) команда будет такой:

```
   
bash esptool.py --port COM4 read_flash 0x0 0x400000 factory_backup.bin

```

   * Замените `COM4` на ваш порт.
   * `0x400000` — это 4 МБ.

<img src="./images/firmware.jpg" width="300">
<img src="./images/adapter.jpg" width="150">

<div align="center">
  <sub>
    💡 Разработано для ESPHome | 
    📦 Требуется ESPHome 2026.4+
  </sub>
</div>
