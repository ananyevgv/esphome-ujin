[![License][license-shield]][license]
[![ESPHome release][esphome-release-shield]][esphome-release]

[license-shield]: https://img.shields.io/static/v1?label=License&message=MIT&color=orange&logo=license
[license]: https://opensource.org/licenses/MIT
[esphome-release-shield]: https://img.shields.io/github/v/release/esphome/esphome?label=ESPHome&color=green&logo=esphome
[esphome-release]: https://GitHub.com/esphome/esphome/releases/

<div align="center">
  <h1>🔄 Альтернативная плата для Ujin EKF</h1>
  <p><strong>Замена платы для Aqua / Pulse / Heat с поддержкой 3 реле и 2 внешних устройств</strong></p>
  <br/>
</div>

---

## 📌 Совместимость

Данная плата предназначена для замены штатной платы в устройствах:

| Устройство | Тип |
|------------|-----|
| 💧 **Aqua EKF** | Контроллер протечки воды |
| ⚡ **Pulse EKF** | Управление светом / диммер |
| 🌡️ **Heat EKF** | Термостат |

---

## 🧩 Возможности платы

| Параметр | Значение |
|----------|----------|
| **Реле** | **3 шт.** (IO33, IO25, IO27) |
| **Внешние устройства** | **2 шт.** (I38, I35) |

---

## 🔌 Подключение внешних устройств

В зависимости от типа подключаемого устройства, необходимо установить соответствующий резистор:

| Тип устройства | Pins | Резистор | Действие |
|----------------|------|----------|----------|
| 💧 **Проводной датчик протечки** | R8 (I38), R7 (I35) | 100 Ом | установить **PR5V** |
| 🌡️ **NTC датчик температуры** | R8 (I38), R7 (I35) | 10 кОм | установить **PR3V** |
| 🔘 **Внешний выключатель** | R8 (I38), R7 (I35) | 10 кОм | установить **PR3V** |

---

## ⚡ Реле

| Номер | GPIO | Назначение |
|:-----:|:----:|------------|
| **K1** | IO33 | Реле 1 |
| **K2** | IO25 | Реле 2 |
| **K3** | IO27 | Реле 3 |

---

## 🖼️ Внешний вид платы

<div align="center">
  <img src="/board/board.jpg" width="500">
  <br/>
  <sub>Альтернативная плата для Ujin EKF</sub>
</div>

---

> ⚠️ **Важно**: Правильный выбор резистора **обязателен** для корректной работы подключаемого устройства!

---


<div align="center">
  <sub>
    💡 Разработано для ESPHome | 
    📦 Требуется ESPHome 2026.4+
  </sub>
</div>



