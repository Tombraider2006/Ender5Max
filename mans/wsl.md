## Прошивка картографера с помощью Wsl из Windows
#### Устарело. прошивать можно из принтера по статье [отсюда](https://pellcorp.github.io/creality-wiki/cartographer_flashing/)

### Установка wsl


Открываем командную строку windows пишем `cmd` в поиске правой кнопкой мыши на иконке и ищем строку **запуск с правами администратора**

```
wsl --install
```
*Примечание:
Приведенная выше команда работает только в том случае, если WSL не установлен вообще. Если вы запускаете `wsl --install` и видите текст справки WSL, попробуйте `wsl --list --online` просмотреть список доступных дистрибутивов и запустить `wsl --install -d <DistroName>` для установки дистрибутива.*

Подробно про  установку можно [почитать тут](https://learn.microsoft.com/ru-ru/windows/wsl/install) 

**После установки обязательно перезагрузить компьютер!**
иначе будет у вас ошибка вылезать.

### Устанавливаем ubuntu 
вполне возможно что при установке wsl у вас и так установилась ubuntu. но чтобы быть уверенными поставим более правильный пакет.
```
wsl.exe --install Ubuntu-24.04
```

![](/images/wsl_install.jpg)

после установки вероятнее всего запустится автоматически и предложит ввести имя и потом пароль дважды. если не запустилось : 


#### Запуск Ubuntu
```
wsl.exe -d Ubuntu-24.04
```

 вписываем имя пользователя и пароль, пароль отображаться не будет, это нормально, повторяем ввод пароля

будет правильным сразу проверить и установить обновления

```
sudo apt update && sudo apt upgrade -y
```

выходим пока из установленного дистрибутива, так как нам надо еще доустановить пакет для usb подключения.  

```
exit
```
### Увидеть USB в Linux 

Устанавливаем пакет для того чтобы видеть подключенные usb устройства 

```
winget install --interactive --exact dorssel.usbipd-win
```

Список всех USB-устройств, подключенных к Windows, откройте PowerShell **в режиме администратора** и введите следующую команду. После перечисления устройств выберите и скопируйте идентификатор шины устройства, который вы хотите подключить к WSL.
```
usbipd list
```

![](/images/pid_list.jpg)

**Обратите внимание на номер BUSID у себя, он может отличаться от того что в мануале**

Перед присоединением USB-устройства необходимо использовать команду usbipd bind для совместного использования устройства, что позволяет подключить его к WSL. Для этого требуются права администратора. Выберите идентификатор шины устройства, который вы хотите использовать в WSL, и выполните следующую команду. После выполнения команды убедитесь, что устройство используется совместно, повторно выполнив команду `usbipd list`.


```
usbipd bind --busid 1-2
```

![](/images/bind_usb.jpg)

1. Чтобы подключить USB-устройство, выполните следующую команду. (Вам больше не нужно использовать командную строку администратора с повышенными привилегиями.) Убедитесь, что командная строка WSL открыта, чтобы поддерживать работу  виртуальной машины WSL 
2. Обратите внимание, что до тех пор, пока USB-устройство подключено к WSL, оно не может использоваться Windows. После подключения к WSL USB-устройство может использоваться любым дистрибутивом, работающим как WSL 
3. Убедитесь, что устройство подключено с помощью `usbipd list`. В командной строке WSL выполните команду lsusb , чтобы убедиться, что USB-устройство отображается и может взаимодействовать с помощью средств Linux.

*Если например при выводе*:

```
BUSID  VID:PID    DEVICE
1-2    1d50:614e  Cartographer
```
то вписываем 1-2 в команде. **Внимание номер должен быть ваш а не из примера!**

```
usbipd attach --wsl --busid 1-2 --auto-attach
```

*не забываем заменить `<busid>` на свое значение*

![](/images/usb_attach.jpg)


Если появилась надпись красным. 

![](/images/error_usb.jpg)

Не переживаем и в соседнем окне просто включаем наш линукс.
```
wsl.exe -d Ubuntu-24.04
```
и повторяем попытку запуска в предыдущем окне

```
usbipd attach --wsl --busid <ваш номер> --auto-attach
```

*не забываем заменить `<ваш номер>` на свое значение*

Важно! мы специально добавили `--auto-attach` он пригодится нам в дальнейшем при запуске скрипта.


### Откройте Ubuntu 

```
wsl.exe -d Ubuntu-24.04
```

установим утилиты usb 

```
sudo apt install usbutils
```
затем проверим наконец что же у нас на портах usb

```
lsusb
```

![](/images/lsusb_.jpg)


Вы увидите только что подключенное устройство и сможете взаимодействовать с ним с помощью обычных средств Linux. 

подробно можно [почитать тут](https://learn.microsoft.com/ru-ru/windows/wsl/connect-usb)


### Прошивка картографера

Вам необходимо выполнить следующие команды для установки необходимых пакетов.

```
sudo apt-get install virtualenv python3-dev python3-pip python3-setuptools libffi-dev build-essential git dfu-util
```

ПО для картографера

```
git clone "https://github.com/Klipper3d/klipper" $HOME/klipper
git clone "https://github.com/Cartographer3D/cartographer-klipper.git" $HOME/cartographer-klipper
```
чтобы прошить прошивку 5.1.0, вам нужно скачать последнюю версию master и переключиться на нее. Это можно сделать следующим образом:

```
cd $HOME/cartographer-klipper
git fetch
git switch master
git reset --hard origin/master
```
Настройка виртуального окружения Klipper

```
virtualenv --system-site-packages $HOME/klippy-env
$HOME/klippy-env/bin/pip3 install -r $HOME/klipper/scripts/klippy-requirements.txt
```

**проверяем что все сделано правильно:**

```
lsusb
```
должен появится вывод что то типа `1d50:614e` в списке id

### Прошивка 

```
CARTO_DEV=$(ls /dev/serial/by-id/usb-* | grep -E "IDM|Cartographer" | head -1) && cd $HOME/klipper/scripts && sudo -E $HOME/klippy-env/bin/python -c "import flash_usb as u; u.enter_bootloader('$CARTO_DEV')" && echo "⏳ Ждём переподключение устройства..." && sleep 3 && for i in {1..20}; do KATAPULT_DEV=$(ls /dev/serial/by-id/usb-katapult* 2>/dev/null) && [ -n "$KATAPULT_DEV" ] && break; sleep 0.5; done && sudo -E $HOME/klippy-env/bin/python $HOME/klipper/lib/katapult/flashtool.py -f $HOME/cartographer-klipper/firmware/v2-v3/survey/5.1.0/Survey_Cartographer_K1_USB_8kib_offset.bin -d $KATAPULT_DEV
```

**Что в данной команде.**

Устройство работает как usb-Cartographer

Скрипт делает enter_bootloader

Устройство переподключается как usb-katapult

Windows автоматически делает attach в WSL

Скрипт ловит новый /dev/serial/by-id

Прошивка через Katapult



Вы должны увидеть примерно такой вывод:

```
Connecting to Serial Device /dev/serial/by-id/usb-katapult_stm32f042x6_2F003D001653584833373720-if00, baud 250000
Detected USB device running Katapult
Attempting to connect to bootloader
Katapult Connected
Software Version: ?
Protocol Version: 1.0.0
Block Size: 64 bytes
Application Start: 0x8002000
MCU type: stm32f042x6
Flashing '/home/ujif8/cartographer-klipper/firmware/v2-v3/survey/5.1.0/Survey_Cartographer_K1_USB_8kib_offset.bin'...

[##################################################]

Write complete: 22 pages
Verifying (block count = 351)...

[##################################################]

Verification Complete: SHA = E0F7104BECCF44EDBB9346C237C28A42AF072BEC
Programming Complete

```

![](/images/complete.jpg)

Подробнее можно [прочитать тут](https://pellcorp.github.io/creality-wiki/cartographer_V3_flashing/) 

