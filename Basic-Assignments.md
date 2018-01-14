#define pin_GUARD_in    3 // петля + GND
#define pin_GUARD_led   11 // световой оповещатель + GND
#define pin_GUARD_horn  10 // звуковой оповещатель + GND
#define pin_BAT_in      16 // 16 - A2 номер входа контроля BAT
#define pin_OUT         {5, 12, 13, 4, 6, 7} // пины каналов управления
#define i_count_HORN    40 // количество циклов работы сирены. если 10 то 15 секунд
#define iDiff           1  // зазор на устранение дребезга термостатирования 
#define mOFF            "OFF" // отключено
#define mON             "ON" // включено
#define mERR            "ERR" // ошибка
#define mXX             "XX" // не определено
#define inVERT          "!" //знак инверсии на экране