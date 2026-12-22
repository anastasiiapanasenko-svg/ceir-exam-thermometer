# Симуляція схеми (Digital та Falstad CircuitJS)

## 1. Цифрова частина (Digital)
- `thermometer.dig` — повна схема 8-рівневого термометричного шифратора (`B0–B3`) з автоматизованим тестом **`EncoderTest`** (усі 9 валідних станів пройдено).

## 2. Аналогова частина (Falstad CircuitJS)
Модель одного каналу порогового порівняння (дільник напруги з NTC-термістором та компаратор LM393):
- **Дільник NTC:** верхній резистор `4.7k` Ом + потенціометр `10k` Ом (імітація зміни опору термістора від температури).
- **Опорна напруга:** дільник з двох резисторів по `10k` Ом ($V_{\text{ref}} = 2.5\text{ V}$).
- **Компаратор:** Op-Amp із виходом `0–5 V` (еквівалент LM393) та індикаторним світлодіодом через резистор `220` Ом.
- - `thermometer.dig` - повна схема 8-рівневого термометричного шифратора (`B0–B3`) із 7-сегментним індикатором (`Seven-Seg Hex Display`) для візуалізації цифр `0–8` та автоматизованим тестом **`EncoderTest`** (усі 9 валідних станів пройдено).

- **Скриншот робочої схеми:** `falstad_ntc_lm393.png`
- **Інтерактивне посилання на симуляцію:** [Відкрити схему у Falstad CircuitJS](https://www.falstad.com/circuit/circuitjs.html?ctz=DwYwlgTgBAZgvAIgIwKgFwM6IAwDpsEECsqYIiSeATAVQOx0DM2AHFQGwCcndqIARoiLZUAB0EJhqAG4QhqALaYhAUwC0SFAD4AUFCjBoAD0SMiVKEk4WzF+lVTwEIqHIQAWOgQQB6XfuBRNCgTBFsoKhYWKEYaKHdYxwpFAEMKQhdRAHscXG5hDMKCFCgMABtEACUVDDAMNBSAOxAVVDKwRBZffwMAdxDTc3j3aPCEh1gcbr0DY0QvdwioqAWYlnck51Q3SkJpgP7Q2Ox4pHYYofHNkT8Z4EPBu2Xw+2v9voGwuPczmLjGdhdSZbW4BSqfVZWCx0IZQzZnVC9JwuBQpIzSeSg2YQ7CLewrXGWaxvVzpPZY4Dgo6w6zxWJEiZOBFQJFTKCo9GYnrAFKfIhIGyAqD8izuEabIGo+TsjpbKAAczSyEKMgAJrkWJwiJxcQlAewCICuhSHmEhpFouMlkDke97p8rRb4pxzha3iaHS7rc7zgCbVMPaFzKMhcHre7uabVk7o3RGQHI3zIt7o1EI3c5pIBcNoiKfSS3FQaHbTWMRhcLCL0wc+dm83n3C7qx9QqtGOsCYsq8CbtyADIAUQAIrXK3W63R2CSFDkEKqVDAUgBXMpoNRlFSqvg7PjytkCNkKfjkZz4FAU+Wj4WT4XZg3+kGJ6ljmxDIiT5v25-X871j89ksr3fc5VmAz8o0JYDO1veNHx0YAfHACBdCAA)
