### скриптуем по полной (4_1)

#### 1. что такое shebang и нужно ли расширение `.sh`
* shebang - первая строка скрипта вида `#!/usr/bin/env bash`, которая указывает ядру, каким интерпретатором запускать файл
* расширение `.sh` необязательно - главное чтобы был указан shebang и выставлен бит исполнения (chmod +x)

#### 2. текст скрипта ~/lab4_1_files.sh
```bash
#!/usr/bin/env bash
set -euo pipefail
if [ "$#" -lt 1 ]; then
    echo "ошибка: укажите каталог первым аргументом" >&2
    exit 1
fi
DIR="$1"
LOG_FILE="${2:-$HOME/lab4_1_script.log}"
log_msg() { echo "$(date '+%F %T') - $1" | tee -a "$LOG_FILE"; }
if [ -d "$DIR" ] && [ "$(ls -A "$DIR" 2>/dev/null)" ]; then
    log_msg "внимание: каталог $DIR уже существует и не пуст"
else
    mkdir -p "$DIR"
    log_msg "создан каталог $DIR"
fi
if [ ! -f "$DIR/note.txt" ]; then
    printf "cherry\napple\nbanana\ndate\n" > "$DIR/note.txt"
    log_msg "создан файл $DIR/note.txt"
else
    log_msg "файл $DIR/note.txt уже существует, перезапись пропущена"
fi
cp -n "$DIR/note.txt" "$DIR/note_copy.txt" 2>/dev/null || true
sort "$DIR/note.txt" > "$DIR/note_sorted.txt"
log_msg "обновлена сортировка в $DIR/note_sorted.txt"
```

#### 3. назначение параметров set -euo pipefail
* `-e` - завершать скрипт при первой команде с ненулевым кодом возврата
* `-u` - считать обращение к неинициализированной переменной ошибкой
* `-o pipefail` - учитывать ошибку любой команды в конвейере (`|`), а не только последней

#### 4. запуск без аргумента и код возврата
```bash
chmod +x ~/lab4_1_files.sh
set +e; ~/lab4_1_files.sh; echo "rc_err=$?"; set -e
```

```text
ошибка: укажите каталог первым аргументом
rc_err=1
```

#### 5. первый запуск с аргументом и код возврата
```bash
~/lab4_1_files.sh ~/lab4_1_work ~/lab4_1_script.log; echo "rc_ok=$?"
```

```text
2026-12-23 00:26:03 - создан каталог /home/pavel/lab4_1_work
2026-12-23 00:26:03 - создан файл /home/pavel/lab4_1_work/note.txt
2026-12-23 00:26:03 - обновлена сортировка в /home/pavel/lab4_1_work/note_sorted.txt
rc_ok=0
```

#### 6. повторный запуск (защита данных)
```bash
echo "custom_line" >> ~/lab4_1_work/note.txt
~/lab4_1_files.sh ~/lab4_1_work ~/lab4_1_script.log; echo "rc_repeat=$?"
```

```text
2026-12-23 00:26:03 - внимание: каталог /home/pavel/lab4_1_work уже существует и не пуст
2026-12-23 00:26:03 - файл /home/pavel/lab4_1_work/note.txt уже существует, перезапись пропущена
2026-12-23 00:26:03 - обновлена сортировка в /home/pavel/lab4_1_work/note_sorted.txt
rc_repeat=0
```

#### 7 лог-файл скрипта (~/lab4_1_script.log)
```text
2026-12-23 00:26:03 - создан каталог /home/pavel/lab4_1_work
2026-12-23 00:26:03 - создан файл /home/pavel/lab4_1_work/note.txt
2026-12-23 00:26:03 - обновлена сортировка в /home/pavel/lab4_1_work/note_sorted.txt
2026-12-23 00:26:03 - внимание: каталог /home/pavel/lab4_1_work уже существует и не пуст
2026-12-23 00:26:03 - файл /home/pavel/lab4_1_work/note.txt уже существует, перезапись пропущена
2026-12-23 00:26:03 - обновлена сортировка в /home/pavel/lab4_1_work/note_sorted.txt
```