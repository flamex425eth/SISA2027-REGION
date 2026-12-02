### Задание:

1.    Настройка базовых параметров:

- c.    Обеспечьте административный доступ по протоколу SSH:
    - i.    Для доступа используйте доменные имена согласно таблице 4;
    - ii.    Требуется возможность подключения к сетевым устройствам с COD-ADMIN:
        - 1.    Используйте встроенную консоль (cmd);
        - 2.    Используйте учётную запись master.

**Таблица 4 – Описание доменной зоны ssa.prof:**

|   |   |   |   |
|---|---|---|---|
|Устройство|Полное доменное имя|Тип записи|Адрес, который был назначен на интерфейс|
|GW-CORE|gw-core.ssa.prof|A|dummy/loopback|
|GW-1|gw-1.ssa.prof|A|loopback|
|GW-2|gw-2.ssa.prof|A|loopback|
|GW-3|gw-3.ssa.prof|A|loopback|
|COD-GW|cod-gw.ssa.prof|A|loopback|
|PROVIDER-GW|provider-gw.ssa.prof|A|подключенный к внешней сети|
|PROVIDER-SW|provider-sw.ssa.prof|A|подключенный к внешней сети|
|ZSPD-FW|zspd-fw.ssa.prof|A|подключенный к внешней сети|
|ZSPD-SW|zspd-sw.ssa.prof|A|подключенный к внешней сети|
|PUB|pub.ssa.prof|A|из сети PUBLIC|

### Вариант реализации:

#### GW-1 (EcoRouterOS-Pesto):

- Переключаемся на профиль безопасности **none** (где разрешено всё, в том числе и SSH):

```
gw-1>enable 
gw-1#configure terminal 
Enter configuration commands, one per line.  End with CNTL/Z.
gw-1(config)#security none 
gw-1(config)#exit
gw-1#write memory 
Building configuration...

gw-1#
```

#### GW-2 (EcoRouterOS-Pesto):

- Переключаемся на профиль безопасности **none** (где разрешено всё, в том числе и SSH):

```
gw-2>enable 
gw-2#configure terminal 
Enter configuration commands, one per line.  End with CNTL/Z.
gw-2(config)#security none 
gw-2(config)#exit
gw-2#write memory 
Building configuration...

gw-2#
```

#### GW-3 (EcoRouterOS-Pesto):

- Переключаемся на профиль безопасности **none** (где разрешено всё, в том числе и SSH):

```
gw-3>enable 
gw-3#configure terminal 
Enter configuration commands, one per line.  End with CNTL/Z.
gw-3(config)#security none 
gw-3(config)#exit
gw-3#write memory 
Building configuration...

gw-3#
```

#### PROVIDER-GW (EcoRouterOS-Pesto):

- Переключаемся на профиль безопасности **none** (где разрешено всё, в том числе и SSH):

```
provider-gw>enable 
provider-gw#configure terminal 
Enter configuration commands, one per line.  End with CNTL/Z.
provider-gw(config)#security none              
provider-gw(config)#exit
provider-gw#write memory 
Building configuration...

provider-gw#
```

#### PUB (Альт Сервер 11):

- Создаём учётную запись **master** с паролем **P@ssw0rd**:

```
[root@pub ~]# useradd master
[root@pub ~]# passwd master
passwd: updating all authentication tokens for user master.

You can now choose the new password or passphrase.

A valid password should be a mix of upper and lower case letters, digits, and
other characters.  You can use a password containing at least 7 characters
from all of these classes, or a password containing at least 8 characters
from just 3 of these 4 classes.
An upper case letter that begins the password and a digit that ends it do not
count towards the number of character classes used.

A passphrase should be of at least 3 words, 11 to 72 characters long, and
contain enough different characters.

Alternatively, if no one else can see your terminal now, you can pick this as
your password: "Stiff=Focal*Hope".

Enter new password: 
Weak password: based on a dictionary word and not a passphrase.
Re-type new password: 
passwd: all authentication tokens updated successfully.
[root@pub ~]# 
```

#### COD-ADMIN (Альт Рабочая станция 11):

- Проверяем доступы по SSH:
    - **gw-core.ssa.prof**:

```
[master@cod-admin ~]$ ssh master@gw-core.ssa.prof
The authenticity of host 'gw-core.ssa.prof (44.44.44.44)' can't be established.
ED25519 key fingerprint is SHA256:3bfdaF5xrLFfMuHLzIpAiX8Vn+TW/42NamvvqVQh/5M.
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:1: cod-srv.cod.ssa.prof
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'gw-core.ssa.prof' (ED25519) to the list of known hosts.
master@gw-core.ssa.prof's password: 
Last login: Wed Sep 30 12:49:18 2026
[master@gw-core ~]$ exit
выход
Connection to gw-core.ssa.prof closed.
[master@cod-admin ~]$ 
```

- - **gw-1.ssa.prof**:

```
[master@cod-admin ~]$ ssh master@gw-1.ssa.prof
The authenticity of host 'gw-1.ssa.prof (11.11.11.11)' can't be established.
ED25519 key fingerprint is SHA256:OyouYH6wuOJNyxZSyUHwrRDGyGlcMG9AGLL8nSXBt6o.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'gw-1.ssa.prof' (ED25519) to the list of known hosts.
(master@gw-1.ssa.prof) Password:

EcoRouterOS version Pesto 04/05/2026 14:38:48
gw-1>exit
Connection to gw-1.ssa.prof closed.
[master@cod-admin ~]$ 
```

- - **gw-2.ssa.prof**:

```
[master@cod-admin ~]$ ssh master@gw-2.ssa.prof
The authenticity of host 'gw-2.ssa.prof (22.22.22.22)' can't be established.
ED25519 key fingerprint is SHA256:OyouYH6wuOJNyxZSyUHwrRDGyGlcMG9AGLL8nSXBt6o.
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:5: gw-1.ssa.prof
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'gw-2.ssa.prof' (ED25519) to the list of known hosts.
(master@gw-2.ssa.prof) Password:

EcoRouterOS version Pesto 04/05/2026 14:38:48
gw-2>exit
Connection to gw-2.ssa.prof closed.
[master@cod-admin ~]$ 
```

- - **gw-3.ssa.prof**:

```
[master@cod-admin ~]$ ssh master@gw-3.ssa.prof
The authenticity of host 'gw-3.ssa.prof (33.33.33.33)' can't be established.
ED25519 key fingerprint is SHA256:OyouYH6wuOJNyxZSyUHwrRDGyGlcMG9AGLL8nSXBt6o.
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:5: gw-1.ssa.prof
    ~/.ssh/known_hosts:6: gw-2.ssa.prof
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'gw-3.ssa.prof' (ED25519) to the list of known hosts.
(master@gw-3.ssa.prof) Password:

EcoRouterOS version Pesto 04/05/2026 14:38:48
gw-3>exit
Connection to gw-3.ssa.prof closed.
[master@cod-admin ~]$ 
```

- - **cod-gw.ssa.prof**:

```
[master@cod-admin ~]$ ssh master@cod-gw.ssa.prof
The authenticity of host 'cod-gw.ssa.prof (55.55.55.55)' can't be established.
ED25519 key fingerprint is SHA256:OyouYH6wuOJNyxZSyUHwrRDGyGlcMG9AGLL8nSXBt6o.
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:5: gw-1.ssa.prof
    ~/.ssh/known_hosts:6: gw-2.ssa.prof
    ~/.ssh/known_hosts:7: gw-3.ssa.prof
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'cod-gw.ssa.prof' (ED25519) to the list of known hosts.
(master@cod-gw.ssa.prof) Password:

EcoRouterOS version Pesto 04/05/2026 14:38:48
cod-gw>exit
Connection to cod-gw.ssa.prof closed.
[master@cod-admin ~]$ 
```

- - **provider-gw.ssa.prof**:

```
[master@cod-admin ~]$ ssh master@provider-gw.ssa.prof
The authenticity of host 'provider-gw.ssa.prof (78.23.0.3)' can't be established.
ED25519 key fingerprint is SHA256:OyouYH6wuOJNyxZSyUHwrRDGyGlcMG9AGLL8nSXBt6o.
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:5: gw-1.ssa.prof
    ~/.ssh/known_hosts:6: gw-2.ssa.prof
    ~/.ssh/known_hosts:7: gw-3.ssa.prof
    ~/.ssh/known_hosts:8: cod-gw.ssa.prof
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'provider-gw.ssa.prof' (ED25519) to the list of known hosts.
(master@provider-gw.ssa.prof) Password:

EcoRouterOS version Pesto 04/05/2026 14:38:48
provider-gw>exit
Connection to provider-gw.ssa.prof closed.
[master@cod-admin ~]$
```

- - **provider-sw.ssa.prof**:

```
[master@cod-admin ~]$ ssh master@provider-sw.ssa.prof
The authenticity of host 'provider-sw.ssa.prof (78.23.0.2)' can't be established.
ED25519 key fingerprint is SHA256:3bfdaF5xrLFfMuHLzIpAiX8Vn+TW/42NamvvqVQh/5M.
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:1: cod-srv.cod.ssa.prof
    ~/.ssh/known_hosts:4: gw-core.ssa.prof
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'provider-sw.ssa.prof' (ED25519) to the list of known hosts.
master@provider-sw.ssa.prof's password: 
Last login: Fri Oct  2 11:11:28 2026
[master@provider-sw ~]$ exit
выход
Connection to provider-sw.ssa.prof closed.
[master@cod-admin ~]$
```

- - **zspd-fw.ssa.prof**:

```
[master@cod-admin ~]$ ssh master@zspd-fw.ssa.prof
The authenticity of host 'zspd-fw.ssa.prof (78.23.0.66)' can't be established.
ED25519 key fingerprint is SHA256:3anKdaXT/kECLX/7zEzx6LvXRyuMewoEWfC7B2BuDLU.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'zspd-fw.ssa.prof' (ED25519) to the list of known hosts.
master@zspd-fw.ssa.prof's password: 
Используйте консоль только для диагностики сетевых неполадок.
Воздержитесь от настроек и правок файлов в системе. Система рассчитана
на настройку только через веб-интерфейс. Компания Ideco не несёт
ответственности за возможные негативные последствия работы с продуктом
из консоли.

Для выхода: exit или Ctrl+d.
[master@zspd-fw ~]# exit
выход
Connection to zspd-fw.ssa.prof closed.
[master@cod-admin ~]$ 
```

- - **zspd-sw.ssa.prof**:

```
[master@cod-admin ~]$ ssh master@zspd-sw.ssa.prof
The authenticity of host 'zspd-sw.ssa.prof (78.23.0.67)' can't be established.
ED25519 key fingerprint is SHA256:3bfdaF5xrLFfMuHLzIpAiX8Vn+TW/42NamvvqVQh/5M.
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:1: cod-srv.cod.ssa.prof
    ~/.ssh/known_hosts:4: gw-core.ssa.prof
    ~/.ssh/known_hosts:10: provider-sw.ssa.prof
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'zspd-sw.ssa.prof' (ED25519) to the list of known hosts.
master@zspd-sw.ssa.prof's password: 
Last login: Fri Oct  2 11:12:51 2026
[master@zspd-sw ~]$ exit
выход
Connection to zspd-sw.ssa.prof closed.
[master@cod-admin ~]$
```

- - **pub.ssa.prof**:

```
[master@cod-admin ~]$ ssh master@pub.ssa.prof
The authenticity of host 'pub.ssa.prof (212.78.93.50)' can't be established.
ED25519 key fingerprint is SHA256:3bfdaF5xrLFfMuHLzIpAiX8Vn+TW/42NamvvqVQh/5M.
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:1: cod-srv.cod.ssa.prof
    ~/.ssh/known_hosts:4: gw-core.ssa.prof
    ~/.ssh/known_hosts:10: provider-sw.ssa.prof
    ~/.ssh/known_hosts:14: zspd-sw.ssa.prof
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'pub.ssa.prof' (ED25519) to the list of known hosts.
master@pub.ssa.prof's password: 
[master@pub ~]$ exit
выход
Connection to pub.ssa.prof closed.
[master@cod-admin ~]$ 
```