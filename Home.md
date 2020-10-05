# Альтернативная плата сенсора CO2 ([modkam.ru](https://modkam.ru/?p=1715))

![](https://github.com/egony/MODKAM-CO2-SENSOR/blob/main/images/Sensor_CO2_with_UART.jpg)

Модификация платы созданы на основе схемы [оригинального датчика](https://modkam.ru/?p=1715).

Отличия:
1. Плата может работать как с ZigBee модулем, так и через UART (НЕ ОДНОВРЕМЕННО, или-или). Режим UART нужен для работы с [программным обеспечением Senseair](https://senseair.com/support/download/software) - через него можно калибровать датчики S8 и сбрасывать их к заводским значениям.
2. Датчик CO2 устанавливается "вверх ногами".
3. Датчик температуры и давления BME280 исключен - это не DIY.
4. Светодиоды уровня CO2 перенесены в сторону антенны zigbee модуля.
5. Исключена кнопка калибровки, ибо нефиг туда лезть. Если очень хочется проблем - есть два контакта, помеченные CAL.
6. Стандартный [для прошлых проектов modkam.ru] размер посадочных мест под Debug разьем.

![](https://github.com/egony/MODKAM-CO2-SENSOR/blob/main/images/Sensor_CO2.jpg)
![](https://github.com/egony/MODKAM-CO2-SENSOR/blob/main/images/Sensor_CO2_sch.png)

[Герберы](https://github.com/egony/MODKAM-CO2-SENSOR/raw/main/files/CO2_Sensor_egony_rev1.3.zip) этой платы.
