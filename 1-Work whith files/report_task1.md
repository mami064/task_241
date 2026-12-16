### Работа в консоли

#### 1. Переместиться между директориями
Использованная команда:
```bash
pwd && cd /tmp && pwd && cd ~ && pwd
```
Полученный результат:
```text
/home/pavel
/tmp
/home/pavel
```
Пояснение: команда `pwd` выводит текущий рабочий каталог, `cd /tmp` переводит в каталог `/tmp`, а `cd ~` возвращает в домашний каталог пользователя

#### 2. Вывести список файлов в директории
Использованная команда:
```bash
ls
```
Полученный результат:
```text
lab1_1_log.txt
lab1_1_run.sh
Видео
Документы
Загрузки
Изображения
Музыка
Общедоступные
Рабочий стол
Шаблоны
```
Пояснение: команда `ls` вывела список нескрытых файлов и каталогов в текущей директории

#### 3. Вывести список всех файлов, включая скрытые
Использованная команда:
```bash
ls -la
```
Полученный результат:
```text
итого 120
drwxr-x--- 15 pavel pavel  4096 дек 17 01:43 .
drwxr-xr-x  3 root  root   4096 дек 17 00:02 ..
-rw-r--r--  1 pavel pavel   220 дек 17 00:02 .bash_logout
-rw-r--r--  1 pavel pavel  3771 дек 17 00:02 .bashrc
drwxrwxr-x 11 pavel pavel  4096 дек 17 01:42 .cache
drwxr-xr-x 15 pavel pavel  4096 дек 17 00:13 .config
-rw-r--r--  1 pavel pavel    27 дек 17 00:09 .dmrc
-rw-r--r--  1 pavel pavel    22 дек 17 00:02 .gtkrc-2.0
-rw-r--r--  1 pavel pavel   516 дек 17 00:02 .gtkrc-xfce
-rw-rw-r--  1 pavel pavel   474 дек 17 01:43 lab1_1_log.txt
-rw-rw-r--  1 pavel pavel  1930 дек 17 01:43 lab1_1_run.sh
drwxrwxrwx  3 pavel pavel  4096 дек 17 01:28 .linuxmint
drwxr-xr-x  4 pavel pavel  4096 дек 17 00:09 .local
drwx------  4 pavel pavel  4096 дек 17 00:13 .mozilla
-rw-r--r--  1 pavel pavel   807 дек 17 00:02 .profile
-rw-r--r--  1 pavel pavel     0 дек 17 01:38 .sudo_as_admin_successful
-rw-------  1 pavel pavel    61 дек 17 01:33 .Xauthority
-rw-------  1 pavel pavel  9378 дек 17 01:34 .xsession-errors
-rw-------  1 pavel pavel 10981 дек 17 00:22 .xsession-errors.old
drwxr-xr-x  2 pavel pavel  4096 дек 17 00:09 Видео
drwxr-xr-x  2 pavel pavel  4096 дек 17 00:09 Документы
drwxr-xr-x  2 pavel pavel  4096 дек 17 00:09 Загрузки
drwxr-xr-x  2 pavel pavel  4096 дек 17 00:09 Изображения
drwxr-xr-x  2 pavel pavel  4096 дек 17 00:09 Музыка
drwxr-xr-x  2 pavel pavel  4096 дек 17 00:09 Общедоступные
drwxr-xr-x  2 pavel pavel  4096 дек 17 00:09 Рабочий стол
drwxr-xr-x  2 pavel pavel  4096 дек 17 00:09 Шаблоны
```
Пояснение: флаг `-a` включает скрытые файлы и каталоги (начинающиеся с `.`), а `-l` выводит подробный формат (права, владелец, размер, дата изменения)

#### 4. Создать папку с несколькими уровнями подпапок
Использованная команда:
```bash
mkdir -p ~/lab_test/level1/level2/level3 && ls -R ~/lab_test
```
Полученный результат:
```text
/home/pavel/lab_test:
level1

/home/pavel/lab_test/level1:
level2

/home/pavel/lab_test/level1/level2:
level3

/home/pavel/lab_test/level1/level2/level3:
```
Пояснение: ключ `-p` позволяет создать всю цепочку вложенных каталогов за один вызов, `ls -R` подтверждает созданную иерархию

#### 5. Внутри папки создать файл и записать в него несколько строк текста
Использованная команда:
```bash
printf 'cherry\napple\nbanana\ndate\n' > ~/lab_test/level1/level2/level3/file1.txt && cat ~/lab_test/level1/level2/level3/file1.txt
```
Полученный результат:
```text
cherry
apple
banana
date
```
Пояснение: создан файл `file1.txt` с четырьмя строками, команда `cat` подтвердила его содержимое

#### 6. Переместить файл из одной директории в другую
Использованная команда:
```bash
mv ~/lab_test/level1/level2/level3/file1.txt ~/lab_test/level1/ && ls -l ~/lab_test/level1/
```
Полученный результат:
```text
итого 8
-rw-rw-r-- 1 pavel pavel   25 дек 17 01:43 file1.txt
drwxrwxr-x 3 pavel pavel 4096 дек 17 01:43 level2
```
Пояснение: файл `file1.txt` успешно перемещён в каталог `~/lab_test/level1/`

#### 7. Скопировать файл из одной директории в другую
Использованная команда:
```bash
cp ~/lab_test/level1/file1.txt ~/lab_test/file1_copy.txt && ls -l ~/lab_test/
```
Полученный результат:
```text
итого 8
-rw-rw-r-- 1 pavel pavel   25 дек 17 01:43 file1_copy.txt
drwxrwxr-x 3 pavel pavel 4096 дек 17 01:43 level1
```
Пояснение: копия файла создана в каталоге `~/lab_test/` под именем `file1_copy.txt`

#### 8. Переименовать файл
Использованная команда:
```bash
mv ~/lab_test/file1_copy.txt ~/lab_test/renamed.txt && ls -l ~/lab_test/
```
Полученный результат:
```text
итого 8
drwxrwxr-x 3 pavel pavel 4096 дек 17 01:43 level1
-rw-rw-r-- 1 pavel pavel   25 дек 17 01:43 renamed.txt
```
Пояснение: команда `mv` в пределах одного каталога переименовала `file1_copy.txt` в `renamed.txt`

#### 9. Сравнить содержимое двух файлов
Использованная команда:
```bash
printf 'cherry\napple\napricot\ndate\n' > ~/lab_test/renamed.txt && diff -u ~/lab_test/level1/file1.txt ~/lab_test/renamed.txt
```
Полученный результат:
```text
--- /home/pavel/lab_test/level1/file1.txt       2026-12-17 01:43:37.091982520 +0300
+++ /home/pavel/lab_test/renamed.txt    2026-12-17 01:43:37.120602513 +0300
@@ -1,4 +1,4 @@
 cherry
 apple
-banana
+apricot
 date
```
Пояснение: `diff -u` показал единственное отличие — строка `banana` в первом файле заменена на `apricot` во втором

#### 10. Отсортировать содержимое файла по возрастанию и убыванию
Использованная команда:
```bash
echo '--- По возрастанию ---' && sort ~/lab_test/level1/file1.txt && echo '--- По убыванию ---' && sort -r ~/lab_test/level1/file1.txt
```
Полученный результат:
```text
--- По возрастанию ---
apple
banana
cherry
date
--- По убыванию ---
date
cherry
banana
apple
```
Пояснение: `sort` сортирует строки в алфавитном порядке (по возрастанию), флаг `-r` — в обратном (по убыванию)

#### 11. Найти созданный файл по имени, не переходя вручную по всей структуре каталогов
Использованная команда:
```bash
find ~/lab_test -name 'file1.txt'
```
Полученный результат:
```text
/home/pavel/lab_test/level1/file1.txt
```
Пояснение: команда `find` рекурсивно нашла файл `file1.txt` и вывела полный путь к нему

#### 12. Удалить созданные в ходе задания файлы и каталоги
Использованная команда:
```bash
rm -rf ~/lab_test && ls -d ~/lab_test 2>&1 || true
```
Полученный результат:
```text
ls: невозможно получить доступ к '/home/pavel/lab_test': Нет такого файла или каталога
```
Пояснение: каталог `~/lab_test` со всем его содержимым удалён; последующая проверка через `ls -d` подтверждает его отсутствие
