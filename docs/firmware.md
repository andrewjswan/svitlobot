<style>
.md-typeset__table {
    min-width: 100%;
}
.md-typeset__table table:not([class]) {
    display: table;
    width: 100%;
}
</style>

# Прошивка

!!! info "Що потрібно для прошивки"

    * **Пристрій:** комп'ютер (**Windows**, **macOS**, **Linux** або **ChromeOS**). Смартфони та планшети (**Android**, **iPhone**, **iPad**) не підходять.
    * **Браузер:** актуальна версія **Google Chrome**, **Microsoft Edge** або **Opera** (з підтримкою **Web Serial**).
    * **Кабель:** якісний **USB-кабель із лініями передачі даних** (багато кабелів від зарядок мають лише живлення).

    ??? tip "Якщо пристрій не визначається (не з'являється порт)"

        1. Спробуйте підключити плату в **інший USB-порт** комп'ютера або замініть **USB-кабель**.
        2. На деяких платах потрібно затиснути кнопку **BOOT** перед підключенням кабелю.
        3. Встановіть драйвери для USB-UART перетворювача (зазвичай це чіпи **CP2102** або **CH340 / CH343 / CH9102**):
            * **CP2102 (Silicon Labs):** [Windows та macOS](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)
            * **CH342, CH343, CH9102:** [Windows](https://www.wch.cn/downloads/CH343SER_ZIP.html) | [macOS](https://www.wch.cn/downloads/CH34XSER_MAC_ZIP.html) *(завантаження через синю кнопку з іконкою)*
            * **CH340, CH341:** [Windows](https://www.wch.cn/downloads/CH341SER_ZIP.html) | [macOS](https://www.wch.cn/downloads/CH341SER_MAC_ZIP.html) *(завантаження через синю кнопку з іконкою)*

!!! example "Варіанти прошивок"

    | Версія | Опис | Посилання |
    | :--- | :--- | :--- |
    | **Svitlo**Bot | Базова версія **(Рекомендовано)** | [SvitloBot - ESP Web Tools](svitlobot-firmware.md) |
    | **Health**Сheck | Моніторинг зв'язку | [HealthСheck - ESP Web Tools](healthcheck-firmware.md) |
    | **Custom**URL | Індивідуальний моніторинг  | [Custom URL - ESP Web Tools](custom-url-firmware.md) |
    | **All**-in-**One** | Комбінована прошивка | [All-in-One - ESP Web Tools](all-in-one-firmware.md) |

!!! info "Період надсилання HeartBeat"

    Період надсилання "сигналу життя" (heartbeat) в поточній прошивці дорівнює 55с.

!!! note "Опис прошивок"

    [Опис прошивок](index.md#варіанти-прошивки)

!!! tip "ESPHome: Adopt"

    [ESPHome: Інструкція з налаштування](adopt.md)

*[heartbeat]: "Сигнал життя" - Регулярний запит від вашої системи, що підтверджує її коректну роботу, або сповіщає про збій у разі відсутності сигналу.
