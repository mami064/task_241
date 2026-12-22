### файловые системы: работа с дисками (3_3)

#### 1. содержимое `/etc/fstab` до изменений
в `/etc/fstab` хранится таблица статических файловых систем - там прописаны устройства, точки монтирования, типы фс, опции и порядок проверки при загрузке

```text
# /etc/fstab: static file system information.
#
# Use 'blkid' to print the universally unique identifier for a
# device; this may be used with UUID= as a more robust way to name devices
# that works even if disks are added and removed. See fstab(5).
#
# <file system> <mount point>   <type>  <options>       <dump>  <pass>
# / was on /dev/sda3 during installation
UUID=e8705cb1-5198-4157-95f1-c330cdd51b13 /               ext4    errors=remount-ro 0       1
# /boot/efi was on /dev/sda2 during installation
UUID=B048-BE0C  /boot/efi       vfat    umask=0077      0       1
/swapfile                                 none            swap    sw              0       0
```

#### 2. добавление виртуального диска в virtualbox
в настройках вм в разделе «носители» - контроллер sata добавлен новый диск `linuxxxx_1.vdi` на `5,51 гб`

#### 3 определение нового диска и блочные устройства
```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,UUID
```

```text
NAME    SIZE TYPE FSTYPE MOUNTPOINT UUID
sda    21,2G disk
├─sda1    1M part
├─sda2  513M part vfat   /boot/efi  B048-BE0C
└─sda3 20,7G part ext4   /          e8705cb1-5198-4157-95f1-c330cdd51b13
sdb     5,5G disk
sr0    1024M rom
```

#### 4. таблица разделов gpt и раздел `/dev/sdb1`
```bash
sudo parted -s /dev/sdb mklabel gpt mkpart primary ext4 0% 100% && sudo udevadm settle && lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,UUID /dev/sdb
```

```text
NAME    SIZE TYPE FSTYPE MOUNTPOINT UUID
sdb     5,5G disk
└─sdb1  5,5G part
```

#### 5 создание файловой системы ext4
```bash
sudo mkfs.ext4 -F /dev/sdb1
```

```text
mke2fs 1.47.0 (5-Feb-2023)
Creating filesystem with 1442816 4k blocks and 360720 inodes
UUID файловой системы: b2a8d9ac-22a8-4bde-9082-9c3a89df9c2c
Superblock backups stored on blocks:
        32768, 98304, 163840, 229376, 294912, 819200, 884736

Распределение групповых таблиц: готово
Сохранение таблицы inod'ов: готово
Создание журнала (16384 блоков): готово
Writing superblocks and filesystem accounting information: готово
```

#### 6. каталог `/mnt/labdisk` и ручное монтирование
```bash
sudo mkdir -p /mnt/labdisk && sudo mount /dev/sdb1 /mnt/labdisk && findmnt /mnt/labdisk
```

```text
TARGET       SOURCE    FSTYPE OPTIONS
/mnt/labdisk /dev/sdb1 ext4   rw,relatime
```

#### 7. тестовые файлы на диске
```bash
echo 'test1' | sudo tee /mnt/labdisk/file1.txt >/dev/null && echo 'test2' | sudo tee /mnt/labdisk/file2.txt >/dev/null && ls -la /mnt/labdisk
```

```text
итого 32
drwxr-xr-x 3 root root  4096 дек 22 22:44 .
drwxr-xr-x 3 root root  4096 дек 22 22:44 ..
-rw-r--r-- 1 root root     6 дек 22 22:44 file1.txt
-rw-r--r-- 1 root root     6 дек 22 22:44 file2.txt
drwx------ 2 root root 16384 дек 22 22:44 lost+found
```

#### 8. размонтирование и проверка каталога
```bash
sudo umount /mnt/labdisk && ls -la /mnt/labdisk
```

```text
итого 8
drwxr-xr-x 2 root root 4096 дек 22 22:44 .
drwxr-xr-x 3 root root 4096 дек 22 22:44 ..
```

после размонтирования файлы `file1.txt` и `file2.txt` не видны в `/mnt/labdisk`, потому что каталог снова показывает содержимое корневой фс (`/dev/sda3`), а сами файлы остались внутри ext4 на `/dev/sdb1` и вернутся после монтирования

#### 9-10 автосмонтирование по uuid в /etc/fstab
uuid файловой системы: `b2a8d9ac-22a8-4bde-9082-9c3a89df9c2c`

```text
UUID=b2a8d9ac-22a8-4bde-9082-9c3a89df9c2c /mnt/labdisk ext4 defaults 0 2
```

#### 11 проверка /etc/fstab до перезагрузки
```bash
sudo mount -a && findmnt /mnt/labdisk
```

```text
TARGET       SOURCE    FSTYPE OPTIONS
/mnt/labdisk /dev/sdb1 ext4   rw,relatime
```

#### 12 после перезагрузки
```bash
findmnt /mnt/labdisk && lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,UUID /dev/sdb && ls -la /mnt/labdisk
```

```text
TARGET       SOURCE    FSTYPE OPTIONS
/mnt/labdisk /dev/sdb1 ext4   rw,relatime
NAME    SIZE TYPE FSTYPE MOU UUID
sdb     5,5G disk
└─sdb1  5,5G part ext4   /mn b2a8d9ac-22a8-4bde-9082-9c3a89df9c2c
итого 32
drwxr-xr-x 3 root root  4096 дек 22 22:44 .
drwxr-xr-x 3 root root  4096 дек 22 22:44 ..
-rw-r--r-- 1 root root     6 дек 22 22:44 file1.txt
-rw-r--r-- 1 root root     6 дек 22 22:44 file2.txt
drwx------ 2 root root 16384 дек 22 22:44 lost+found
```