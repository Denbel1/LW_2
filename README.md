README — Arduino светофор

ОПИСАНИЕ
Простой контроллер светофора на Arduino с поддержкой:

* обычного цикла: GREEN -> YELLOW -> RED;
* пешеходной кнопки (короткое нажатие);
* ночного режима (удержание кнопки 5 с) — мигающий жёлтый;
* аварийного режима (отдельная кнопка) — мигающий жёлтый;
* дебаунс для кнопок и логирование в Serial.

ПИНЫ
BUTTON_PIN  = D2  (пешеходная кнопка, INPUT_PULLUP, нажата = LOW)
EMERGENCY_PIN = D3 (аварийная кнопка, INPUT_PULLUP, нажата = LOW)
GREEN_PIN  = D11
YELLOW_PIN = D12
RED_PIN    = D13

ПОВЕДЕНИЕ КНОПОК

* Короткое нажатие на BUTTON: устанавливает pedRequest — при переходе GREEN->YELLOW/ YELLOW->RED будет учтено продление RED (если нужно).
* Удержание BUTTON ≥ 5000 ms: переключает night_mode_toggle (включ/выкл ночного режима).
* Нажатие на EMERGENCY: переключает флаг emergency (вкл/выкл аварийного режима).

ТАЙМЕРЫ

* GREEN = 10000 ms
* YELLOW = 3000 ms
* RED = 10000 ms (удлинённый RED = 15000 ms, если был pedRequest)
* WARNING (мигание) — пока активен night_mode_toggle или emergency

ЛОГИ В SERIAL
Формат: [<ms>] OLD -> NEW | Reason: <текст>
Примеры:
[48033ms] RED -> GREEN | Reason: Timer expired
[49667ms] Pedestrian button pressed
[49667ms] GREEN -> YELLOW | Reason: Pedestrian request
[52671ms] YELLOW -> RED | Reason: Timer expired

КАК ИСПОЛЬЗОВАТЬ

1. Подключите светодиоды и кнопки согласно пинам.
2. Загрузите скетч в Arduino.
3. Откройте Serial Monitor (9600 baud) для просмотра логов.
4. Короткими и длинными нажатиями проверяйте работу режимов.
