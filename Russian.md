# Описание
Драйвер для [Wine](https://www.winehq.org/). Драйвер позволяет использовать оригинальное программное обеспечение [Hantek](http://hantek.com/en/index.html) совместно с любимым Linux-дистрибутивом.

Процесс сборки создаёт два бинарных файла: 'hantekdso.sys.fake' и 'hantekdso.sys.so'. Первый это фейковая DLL, которая должна располагаться в '_drivers_dir_' в директории соответствующего WINEPREFIX (без расширения .fake). Второй это разделяемая библиотека для Linux, которая должна располагаться в директории, куда установлен Wine.

Прогрманое обеспечение Hantek 32-битное поэтому '_drivers_dir_' это директория, содержащая 32-битные драйвера для Windows. Обычно это директория `WINEPREFIX/drive_c/windows/syswow64/drivers/`. Так же '_libraries_dir_' должна быть директорией, хранящей 32-битные библиотеки для Wine. Например, в дистрибутиве KDE Neon (основан на Ubuntu) при использовании APT-репозитория от разработчиков Wine стабильный релиз будет усатновлен в '/opt/wine-stable/'. В этом случае '_libraries_dir_' это `/opt/wine-stable/lib/wine/`.

# Использование
## Активация драйвера
Необходимо создать подключ в ключе 'HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services\' реестра Windows. Например (в формате REAGEDI4):
```
[HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services\HantekDSO]
"Description"="Hantek DSO Oscilloscope Driver"
"DisplayName"="Hantek DSO Oscilloscope Driver"
"ErrorControl"=dword:00000001
"ImagePath"="C:\\windows\\syswow64\\drivers\\hantekdso.sys"
"ObjectName"="LocalSystem"
"PreshutdownTimeout"=dword:0002bf20
"Start"=dword:00000002
"Type"=dword:00000001
```
"ImagePath" это путь к фейковой DLL драйвера. Путь должен быть представлен в 'Windows style'. Диску "C:" в представлении 'Windows style' соотвествует путь 'WINEPREFIX/drive_c' в представлении 'Linux-style'.
## Заполнение базы известных устройств
Драйвер использует, так называемую, базу известных устройств. Это список устройств с настройками, которые драйвер будет обслуживать. База данных располагается в ключе 'HKEY_LOCAL_MACHINE\Software\Wow6432Node\Hantek\Devices' реестра Windows. Для каждого устройства должен быть создан ключ с именем, которое используется драйверами из оригинального ПО для создания устройства. А так же заданы значения 'VendorID' и 'ProductID'. Пример (в формате REAGEDI4):
```
[HKEY_LOCAL_MACHINE\Software\Wow6432Node\Hantek\Devices\D6081]
"VendorID"=dword:000004b5
"ProductID"=dword:00006081
"Name"="Hantek 6082BE"

[HKEY_LOCAL_MACHINE\Software\Wow6432Node\Hantek\Devices\d6cde]
"VendorID"=dword:000004b5
"ProductID"=dword:00006cde
"Name"="Hantek 6074BD"
```
## Прошивка осциллографов
Некторые устройства требуют загрузку дополнительных прошивок в память устройства. Например, Hantek DSO 6082BE. Такие прошивки обычно идут в составе оригинального драйвера и могут быть загружены в память при помощи утилиты fxload. Для автоматической загрузки прошивок в устройство можно настроить правила для Udev:
```
# Hantek Hantek6082BE
SUBSYSTEM=="usb", ACTION=="add", ENV{DEVTYPE}=="usb_device", ENV{PRODUCT}=="4b4/6081/*", RUN+="/sbin/fxload -t fx2 -I /opt/Hantek/Hantek6082BEAMD641.sys.0x17C0.hex -s /opt/Hantek/Hantek6082BEAMD641.sys.0x1290.hex -D $env{DEVNAME}"
```
Файлы прошивок должны располагаться в соответствующем каталоге, в представленом примере это каталог `/opt/Hantek`.