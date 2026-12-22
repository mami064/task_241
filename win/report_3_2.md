### структура каталогов (`task3_2`)

#### 1. структура каталогов и список объектов в корне `/`
в linux используется древовидная иерархия каталогов с единым корнем `/`

```bash
ls -la /
```

```text
итого 2324576
drwxr-xr-x  22 root root       4096 дек 17 00:01 .
drwxr-xr-x  22 root root       4096 дек 17 00:01 ..
lrwxrwxrwx   1 root root          7 дек 16 23:57 bin -> usr/bin
drwxr-xr-x   2 root root       4096 фев 26  2024 bin.usr-is-merged
drwxr-xr-x   4 root root       4096 дек 17 00:10 boot
drwxr-xr-x   2 root root       4096 дек 17 00:01 cdrom
drwxr-xr-x  19 root root       4120 дек 22 22:16 dev
drwxr-xr-x 144 root root      12288 дек 17 02:21 etc
drwxr-xr-x   5 root root       4096 дек 17 02:20 home
lrwxrwxrwx   1 root root          7 дек 16 23:57 lib -> usr/lib
lrwxrwxrwx   1 root root          9 дек 16 23:57 lib64 -> usr/lib64
drwxr-xr-x   2 root root       4096 апр  8  2024 lib.usr-is-merged
drwx------   2 root root      16384 дек 16 23:56 lost+found
drwxr-xr-x   2 root root       4096 янв  8  2026 media
drwxr-xr-x   2 root root       4096 янв  8  2026 mnt
drwxr-xr-x   2 root root       4096 янв  8  2026 opt
dr-xr-xr-x 241 root root          0 дек 22 22:16 proc
drwx------   4 root root       4096 дек 17 00:08 root
drwxr-xr-x  35 root root        940 дек 22 22:18 run
lrwxrwxrwx   1 root root          8 дек 16 23:57 sbin -> usr/sbin
drwxr-xr-x   2 root root       4096 мар 31  2024 sbin.usr-is-merged
drwxr-xr-x   2 root root       4096 янв  8  2026 srv
-rw-------   1 root root 2380267520 дек 16 23:56 swapfile
dr-xr-xr-x  13 root root          0 дек 22 22:16 sys
drwxrwxrwt  17 root root       4096 дек 22 22:21 tmp
drwxr-xr-x  12 root root       4096 янв  8  2026 usr
drwxr-xr-x  11 root root       4096 дек 17 00:08 var
```

#### 2. домашние каталоги обычных пользователей
обычно лежат в `/home`, у меня там /home/pavel

#### 3. домашний каталог суперпользователя
находится в /root

#### 4. основные конфиги системы
обычно хранятся в `/etc`

#### 5. назначение каталогов
* `/bin` - базовые команды для всех пользователей
* `/sbin` - системные утилиты для администрирования
* `/usr/bin` - основные пользовательские программы и утилиты
* `/usr/sbin` - системные утилиты и службы
* `/etc` - конфигурационные файлы системы и программ
* `/var` - изменяемые данные (логи, кэш, очереди)
* `/tmp` - временные файлы
* `/home` - домашние папки пользователей
* `/root` - домашняя папка root
* `/proc` - виртуальная фс с данными о процессах и ядре
* `/sys` - виртуальная фс с информацией об устройствах и драйверах

#### 6 проверка `/bin` и `/sbin`
```bash
ls -ld /bin /sbin /usr/bin /usr/sbin
```

```text
lrwxrwxrwx 1 root root     7 дек 16 23:57 /bin -> usr/bin
lrwxrwxrwx 1 root root     8 дек 16 23:57 /sbin -> usr/sbin
drwxr-xr-x 2 root root 69632 дек 17 01:39 /usr/bin
drwxr-xr-x 2 root root 20480 дек 17 01:39 /usr/sbin
```

видно по букве `l`, что `/bin` и `/sbin` - это символические ссылки на `usr/bin` и `usr/sbin`

#### 7 поиск исполняемого файла команды
```bash
which ls bash ssh; command -v ls
```

```text
/usr/bin/ls
/usr/bin/bash
/usr/bin/ssh
/usr/bin/ls
```

#### 8. чем отличаются обычный каталог, симлинк и виртуальная фс
```bash
stat -f -c '%n -> %T' / /proc /sys /tmp
```

```text
/ -> ext2/ext3
/proc -> proc
/sys -> sysfs
/tmp -> ext2/ext3
```

* обычный каталог - реальный объект на диске со списком файлов и вложенных папок
* символическая ссылка - файл-указатель на другой путь
* виртуальная фс - не лежит на диске, собирается ядром в памяти на лету (`/proc`, `/sys`)