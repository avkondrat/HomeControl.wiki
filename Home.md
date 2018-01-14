Устройство предназначено для контроля и управления различным оборудованием пользователя. Взаимодействие с устройством может быть как с [панели управления](https://github.com/avkondrat/HomeControl/blob/Test/IMG/img_1.jpg), так и с использованием 
<a href="/avkondrat/HomeControl/wiki/Description-of-control-commands" class="wiki-page-link">смс команд</a>. Базовая версия ограничена шестью каналами управления. Питание устройства осуществляется от источника бесперебойного питания на 12 вольт. Ознакомьтесь с подробным [описанием](/avkondrat/HomeControl/wiki/Device-description).

В составе устройства используются готовые компоненты, что существенно упрощает сборку:
* [MCU](https://github.com/avkondrat/HomeControl/blob/Test/IMG/img_arduino-pro-mini.jpg)
* [GSM](https://github.com/avkondrat/HomeControl/blob/Test/IMG/img_SIM800L_ROHS.jpg)
* [OLED](https://github.com/avkondrat/HomeControl/blob/Test/IMG/img_OLED_I2C.jpg)
* [DC-DC](https://github.com/avkondrat/HomeControl/blob/Test/IMG/img_DC-DC.jpg)

Ознакомьтесь [схемой устройства](https://github.com/avkondrat/HomeControl/blob/Test/IMG/SH.png).

[Программа контроллера](https://github.com/avkondrat/HomeControl) тестировалась с Arduino UNO, nano, mini на базе 328 чипа и 5-ти вольтовой версиях.
Финальная редакция устройства на базе Arduino mini pro имеет несколько инсталляций c бесперебойной работой в течении года. При настройке обратите внимание на корректную работу WD вашего контроллера. 

Дополнительные материалы WiKi:
* [Basic screen views](/avkondrat/HomeControl/wiki/Basic-screen-views)
* [Basic Assignments](/avkondrat/HomeControl/wiki/Basic-Assignments)
* [Description of control commands](/avkondrat/HomeControl/wiki/Description-of-control-commands)
* [Example of installation in 3DIN box](/avkondrat/HomeControl/wiki/Example-of-installation-in-3DIN-box)

Сложность проекта: medium

Рассматриваются предложения коммерческой реализации и развития с учетом IoT тренда.