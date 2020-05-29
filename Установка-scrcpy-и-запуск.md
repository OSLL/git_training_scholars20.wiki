![img](https://github.com/Genymobile/scrcpy/blob/master/assets/screenshot-debian-600.jpg)

## Windows

### Простой путь

1. Загрузите zip архив по [ссылке](https://github.com/Genymobile/scrcpy/releases/download/v1.14/scrcpy-win64-v1.14.zip)
2. Распакуйте архив
3. Подключите телефон к компьютеру и запустите `scrcpy.exe` или `scrcpy-noconsole.exe`

### Немного более сложные варианты (использование консоли)

#### [Chocolatey](https://chocolatey.org/)
```
choco install scrcpy
choco install adb    # если не установлен
```

#### [Scoop](https://scoop.sh/)
```
scoop install scrcpy
scoop install adb    # если не установлен
```
#### Сборка из исходного кода
Для желающих есть возможность сборки из исходного кода. Инструкция представлена по [ссылке](https://github.com/Genymobile/scrcpy/blob/master/BUILD.md) (на английском).

#### Запуск
Подключите телефон и выполните в командой строке(cmd) или PowerShell `scrcpy`

## Linux
Debian and Ubuntu (18.04/20.04):
```
apt install scrcpy
```
Так же есть Snap пакет: [`scrcpy`](https://snapstats.org/snaps/scrcpy)

Для Arch Linux доступен AUR пакет: [`scrcpy`](https://aur.archlinux.org/packages/scrcpy/)


Также можно собрать из исходного кода. [Ссылка](https://github.com/Genymobile/scrcpy/blob/master/BUILD.md) на инструкцию.

#### Исходный код, оригинал инструкции и доп. информацию можно найти по [ссылке](https://github.com/Genymobile/scrcpy)