//символы управления
#define mCMD1           '#' // префикс номера канала
#define mCMD2           ':' // префикс номера канала
#define cmdSTAT         '?' // команда запроса статуса
#define cmdOFF          '-' // знак определения OFF
#define cmdON           '+' // знак опеделения ON

// описание команд
// [cmdON][cmdON][cmdON] - постановка на охрану, [cmdOFF][cmdOFF][cmdOFF] - снятие с охраны
// [mCMD1][номер канала][mCMD2][значение] - установка значения термостатирования
// [mCMD1][номер канала][mCMD2][cmdONcmdON][cmdONcmdON] - канал включить
// [mCMD1][номер канала][mCMD2][cmdOFFcmdOFF][cmdOFFcmdOFF] - канал выключить 
// [cmdSTAT] - запрос статуса