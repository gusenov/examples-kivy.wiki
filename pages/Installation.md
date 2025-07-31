# Installing Kivy

| Platform          | Installation       | pre-compiled wheels |
| ----------------- | ------------------ | ------------------- |
| Windows           | pip                | available           |
| macOS             | pip, Kivy.app      | available           |
| Linux             | pip, PPA           | available           |
| *BSD (FreeBSD,..) | pip                | —                   |
| RPi               | pip                | available           |
| Android           | python-for-android |                     |
| iOS               | kivy-ios           |                     |
| Anaconda          | conda              |                     |

# Using pip

The easiest way to install Kivy is with ```pip```, which installs Kivy using either a [pre-compiled wheel](https://kivy.org/doc/stable/gettingstarted/installation.html#pip-wheel), if available, otherwise from source (see below).

Kivy provides [pre-compiled wheels](https://kivy.org/doc/stable/gettingstarted/installation.html#kivy-wheel-install) for the supported Python versions on Windows, macOS, Linux, and RPi.

If no wheels are available ```pip``` will build the package from sources (i.e. on *BSD).

Alternatively, installing [from source](https://kivy.org/doc/stable/gettingstarted/installation.html#kivy-source-install) is required for newer Python versions not listed above or if the wheels do not work or fail to run properly.

On RPi, when using a 32 bit OS, wheels are provided for Python 3.9 (Raspberry Pi OS Bullseye) and Python 3.11 (Raspberry Pi OS Bookworm) via the [PiWheels](https://www.piwheels.org/) project.

For other Python versions, on 32 bit OSes, you will need to install from source.

## Setup terminal and pip

In the terminal, update ```pip``` and other installation dependencies so you have the latest version as follows (for linux users you may have to substitute ```python3``` instead of ```python``` and also add a ```--user``` flag in the subsequent commands outside the virtual environment):

```
python -m pip \
    install --upgrade \
        pip \
        setuptools \
        virtualenv
```

- ```python -m``` — это способ запускать модули Python как самостоятельные программы.
   - ```python -m pip``` — запускает менеджер пакетов pip через Python.
   - ```python -m http.server``` — запускает встроенный HTTP-сервер.
- ```install``` — команда pip для установки пакетов.
- ```--upgrade``` — указание pip обновить указанные пакеты до последних версий (если они уже установлены).
- ```pip``` — сам менеджер пакетов pip.
- ```setuptools``` — утилита для упаковки и распространения Python-проектов.
- ```virtualenv``` — инструмент для создания изолированных виртуальных окружений Python.

## Install Kivy

### Pre-compiled wheels

Note

When using Raspberry Pi OS Lite or similar Linux-based headless systems, it may be necessary to install additional dependencies to ensure Kivy functions properly.

For instance, on Raspberry Pi OS Lite, you will be required to install the following dependencies:

```apt-get install libgl1-mesa-glx libgles2-mesa libegl1-mesa libmtdev1```

[🔗](https://kivy.org/doc/stable/gettingstarted/installation.html)
