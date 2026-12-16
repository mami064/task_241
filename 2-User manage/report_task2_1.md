### управление пользователями

#### 1. создание user1 (bash), user2 (sh) и установка паролей
```bash
sudo useradd -m -s /bin/bash user1 2>/dev/null || sudo usermod -s /bin/bash user1
sudo useradd -m -s /bin/sh user2 2>/dev/null || sudo usermod -s /bin/sh user2
echo 'user1:Pass123!' | sudo chpasswd
echo 'user2:Pass123!' | sudo chpasswd
getent passwd user1 user2
```

```text
usermod: изменения не внесены
user1:x:1001:1001::/home/user1:/bin/bash
user2:x:1002:1002::/home/user2:/bin/sh
```

у `user1` установлена оболочка `/bin/bash`, у `user2` — `/bin/sh`

#### 2. создание группы labusers и добавление пользователей
```bash
sudo groupadd -f labusers
sudo usermod -aG sudo,labusers user1
sudo usermod -aG labusers user2
id user1 && id user2
```

```text
uid=1001(user1) gid=1001(user1) группы=1001(user1),27(sudo),1003(labusers)
uid=1002(user2) gid=1002(user2) группы=1002(user2),1003(labusers)
```

`user1` добавлен в группу администраторов `sudo` и в `labusers`, `user2` — в `labusers`

#### 3. что такое права доступа и пример в домашнем каталоге user1
права доступа определяют, какие действия разрешены владельцу, группе и остальным пользователям над файлом или каталогом

* `r` (read) — для файла: чтение содержимого, для каталога: просмотр списка файлов
* `w` (write) — для файла: изменение содержимого, для каталога: создание, удаление и переименование файлов внутри
* `x` (execute) — для файла: запуск как программы или скрипта, для каталога: вход в каталог (`cd`) и доступ к его файлам

```bash
sudo ls -la /home/user1
```

```text
итого 36
drwxr-x--- 4 user1 user1 4096 дек 17 02:15 .
drwxr-xr-x 5 root  root  4096 дек 17 02:20 ..
-rw-r--r-- 1 user1 user1  220 мар 31  2024 .bash_logout
-rw-r--r-- 1 user1 user1 3771 мар 31  2024 .bashrc
drwxr-xr-x 3 user1 user1 4096 янв  8  2026 .config
-rw-r--r-- 1 user1 user1   22 сен  8  2011 .gtkrc-2.0
-rw-r--r-- 1 user1 user1  516 дек 18  2013 .gtkrc-xfce
drwxr-xr-x 3 user1 user1 4096 янв  8  2026 .local
-rw-r--r-- 1 user1 user1  807 мар 31  2024 .profile
```

#### 4. создание файла с правами 644, временный перевод в 777 и возврат к 644
```bash
sudo touch /tmp/lab_file.txt
sudo chmod 644 /tmp/lab_file.txt && ls -l /tmp/lab_file.txt
sudo chmod 777 /tmp/lab_file.txt && ls -l /tmp/lab_file.txt
sudo chmod 644 /tmp/lab_file.txt && ls -l /tmp/lab_file.txt
```

```text
--- 644 ---
-rw-r--r-- 1 root root 0 дек 17 02:20 /tmp/lab_file.txt
--- 777 ---
-rwxrwxrwx 1 root root 0 дек 17 02:20 /tmp/lab_file.txt
--- возврат 644 ---
-rw-r--r-- 1 root root 0 дек 17 02:20 /tmp/lab_file.txt
```

права `777` избыточны и небезопасны, потому что любой пользователь в системе может изменить, перезаписать или удалить файл, а также запустить его как исполняемый, что нарушает принцип минимальных привилегий

#### 5. встроенная учетная запись администратора в linux
`root` (uid `0`)

#### 6. как выполнить одну команду с административными правами
через `sudo <команда>`, например `sudo ls /root`

#### 7. есть ли ограничения у суперпользователя root
да, даже `root` не может обойти некоторые ограничения на уровне ядра или фс, например:

* неизменяемый атрибут файла (`chattr +i`), который не даст даже `root` удалить или изменить файл без снятия атрибута
* файловая система, смонтированная в режиме только для чтения (`ro`)
* мандатный контроль доступа (selinux / apparmor) или ограничения в контейнерах и cgroups

#### 8. удаление user2 с сохранением домашнего каталога
```bash
sudo userdel user2 && (id user2 2>&1 || true) && sudo ls -ld /home/user2
```

```text
id: «user2»: такого пользователя нет
drwxr-x--- 4 1002 1002 4096 дек 17 02:20 /home/user2
```

пользователь `user2` удален, а его каталог `/home/user2` сохранился на диске

#### 9. изменение владельца и группы файла
```bash
sudo chown user1:labusers /tmp/lab_file.txt && ls -l /tmp/lab_file.txt
```

```text
-rw-r--r-- 1 user1 labusers 0 дек 17 02:20 /tmp/lab_file.txt
```

#### 10. uid, основной gid и дополнительные группы user1
```bash
id user1
```

```text
uid=1001(user1) gid=1001(user1) группы=1001(user1),27(sudo),1003(labusers)
```
