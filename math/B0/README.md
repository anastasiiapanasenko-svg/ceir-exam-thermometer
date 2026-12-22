# Логічна функція для розряду B0

Розряд $B_0$ визначає непарність кількості активних компараторів (рівнів температури від $C_1$ до $C_8$).

Для побудови повної таблиці істинності в програмі **Digital** було використано 8 входів ($2^8 = 256$ комбінацій), проте в реальному термометричному коді можливі лише 9 валідних станів (від `00000000` до `11111111`).

## 1. Мінімізована ДНФ, отримана з таблиці Digital

$$
\begin{aligned}
B_0 =\;& (\overline{C_1} \land \overline{C_4} \land \overline{C_5} \land C_7 \land \overline{C_8}) \lor (\overline{C_1} \land C_3 \land \overline{C_4} \land \overline{C_6} \land \overline{C_8}) \lor (C_1 \land C_6 \land C_7 \land \overline{C_8}) \\
&\lor (\overline{C_1} \land C_2 \land \overline{C_7} \land \overline{C_8}) \lor (C_1 \land \overline{C_2} \land \overline{C_8}) \lor (C_2 \land \overline{C_5} \land C_6 \land \overline{C_8}) \lor (\overline{C_2} \land C_5 \land C_7 \land \overline{C_8})
\end{aligned}
$$

## 2. Спрощена формула для термометричного коду (використана у схемі)

Через операцію виключного АБО (`XOR`) та з урахуванням того, що в термометричному коді одиниці йдуть підряд без розривів, вираз спрощується до вигляду:

$$B_0 = \left( (C_1 \oplus C_2) \lor (C_3 \oplus C_4) \lor (C_5 \oplus C_6) \lor C_7 \right) \land \overline{C_8}$$

## Файли в цій папці
- `Схема B0.jpg` - логічна реалізація функції в Digital.
- `Таблиця №1.jpg` - `Таблиця №7.jpg` - повна таблиця істинності на 256 рядків.
- `Формула.jpg` - скріншот згенерованої формули з Digital.
