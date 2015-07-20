#Turnstile controller class **TController**

unit [uController](https://github.com/lotltd/TurnstileModbusSDK/blob/master/TurnstileDelphi/source/uController.pas)

**TController**

## Получение состояния турникета

Получение состояния антипаники на турникете

`function GetAntiPanicState(Addr: byte; var Value: word): TModbusError;`

Получение кода носителя (карты или штрихкода), поднесенного на входной считыватель турникета

`function GetEnterCard(Addr: byte; var IsNew: boolean; var CardNum: TAr; var Count: byte): TModbusError;`

Получение кода носителя (карты или штрихкода), поднесенного на выходной считыватель турникета

`function GetExitCard(Addr: byte; var IsNew: boolean; var CardNum: TAr; var Count: byte): TModbusError;`

function GetEnter(Addr: byte; var Value: word): TModbusError;

function GetExit(Addr: byte; var Value: word): TModbusError;

function GetPassState(Addr: byte; var Value: word): TModbusError;

function GetErrorState(Addr: byte; var Value: word): TModbusError;

## Получение счетчиков проходов

Количество проходов в направлении вход

function GetEnterCount(Addr: byte; var Value: longword): TModbusError;

Количество проходов в направлении выход

function GetExitCount(Addr: byte; var Value: longword): TModbusError;

## Управление постоянными режимами работы турникета

режим входа
* 0 - Проход в направлении вход свободен
* Не 0 – позиция(наличие) объекта с направления вход

function GetEnterState(Addr: byte; var Value: word): TModbusError;

режим выхода
* 0 - Проход в направлении выход свободен
* Не 0 – позиция(наличие) объекта с направления выход

function GetExitState(Addr: byte; var Value: word): TModbusError;

Разрешение накопления проходов
* 0 – Накопление проходов запрещено
* 1 - Накопление проходов разрешено

function SetAccumulPas(Addr: byte; State: byte): TModbusError;

* 0 - Установить нормальный режим
* 1 - Установить режим Блокировки
* 2 - Установить режим Антипаники

function SetPassState(Addr: byte; State: byte): TModbusError;

скорость обмена контроллера

function SetControllerSpeed(Addr: byte; State: longword): TModbusError;

## Однократный проход через турникет

* 0	– проход закрыт;
* (1-$FFFЕ) – количество разрешенных проходов
* $FFFF – разрешен свободный проход

function SetEnter(Addr: byte; State: word): TModbusError;

* 0	– проход закрыт;
* (1-$FFFЕ) – количество разрешенных проходов
* $FFFF – разрешен свободный проход

function SetExit(Addr: byte; State: word): TModbusError;

## Управление таймаутами прохода

Время необходимое для прохода после разрешения, секунд

function SetAfterPermissionPassTime(Addr: byte; State: byte): TModbusError;

Время необходимое после начала прохода, секунд

function SetAfterStartPassTime(Addr: byte; State: byte): TModbusError;

Таймаут работы двигателя, секунд

function SetEngineTime(Addr: byte; State: byte): TModbusError;

Зеленый Вход: длительность включения сигнала, в 100 мс интервалах (t)

## Управление индикацией

function SetEnterGreen_t(Addr: byte; Value: word): TModbusError;

Зеленый Вход: длительность выключения сигнала, в 100 мс интервалах (T)

function SetEnterGreen_t2(Addr: byte; Value: word): TModbusError;

Зеленый Вход: Общая длительность цикла индикации, в 100 мс интервалах (time)

Значение 0xFFFF – Соответствуют бесконечному времени.

function SetEnterGreen_time(Addr: byte; Value: word): TModbusError;

Красный Вход: длительность включения сигнала, в 100 мс интервалах (t)

function SetEnterRed_t(Addr: byte; Value: word): TModbusError;

Красный Вход: длительность выключения сигнала, в 100 мс интервалах (T)

function SetEnterRed_t2(Addr: byte; Value: word): TModbusError;

Красный Вход: Общая длительность цикла индикации, в 100 мс интервалах (time)

Значение 0xFFFF – Соответствуют бесконечному времени.

function SetEnterRed_time(Addr: byte; Value: word): TModbusError;

Зеленый Выход: длительность включения сигнала, в 100 мс интервалах (t)

function SetExitGreen_t(Addr: byte; Value: word): TModbusError;

Зеленый Выход: длительность выключения сигнала, в 100 мс интервалах (T)

function SetExitGreen_t2(Addr: byte; Value: word): TModbusError;

Зеленый Выход: Общая длительность цикла индикации, в 100 мс интервалах (time)
Значение 0xFFFF – Соответствуют бесконечному времени.

function SetExitGreen_time(Addr: byte; Value: word): TModbusError;

Красный Выход: длительность включения сигнала, в 100 мс интервалах (t)

function SetExitRed_t(Addr: byte; Value: word): TModbusError;

Красный Выход: длительность выключения сигнала, в 100 мс интервалах (T)

function SetExitRed_t2(Addr: byte; Value: word): TModbusError;

Красный Выход: Общая длительность цикла индикации, в 100 мс интервалах (time)

Значение 0xFFFF – Соответствуют бесконечному времени.

function SetExitRed_time(Addr: byte; Value: word): TModbusError;
