### файловые системы

#### 1. какие файловые системы существуют
ext4, ext3, xfs, btrfs, vfat, ntfs, procfs, sysfs, tmpfs, devtmpfs, cifs, nfs

#### 2. классификация файловых систем и основные отличия
* дисковые — хранят данные на физических носителях и сохраняют их после перезагрузки (ext4, xfs, btrfs, vfat, ntfs)
* виртуальные — создаются ядром в оперативной памяти на лету и не занимают место на диске (procfs, sysfs, devtmpfs)
* временные — работают в оперативной памяти (и частично в swap), после перезагрузки данные пропадают (tmpfs)
* сетевые — позволяют монтировать каталоги с удаленных серверов по сети (cifs, nfs)

#### 3. какие файловые системы обычно используются в linux
в основном используют ext4 (чаще всего по умолчанию), xfs, btrfs, а для системного раздела efi — vfat

#### 4. как создать файловую систему на блочном устройстве
через утилиты семейства `mkfs`, например `sudo mkfs.ext4 /dev/sdb1` или `sudo mkfs.xfs /dev/sdb1`

#### 5. что такое монтирование и как подключить файловую систему
монтирование — это подключение файловой системы к определенному каталогу (точке монтирования) в общем дереве каталогов linux, выполняется командой `sudo mount /dev/sdb1 /mnt/data` (а для автоматического подключения при загрузке прописывается в `/etc/fstab`)

#### 6. особенности procfs, sysfs, tmpfs и cifs, их точки монтирования
* `procfs` — виртуальная фс с информацией о запущенных процессах и состоянии ядра, смонтирована в `/proc`
* `sysfs` — виртуальная фс с данными об устройствах, драйверах и подсистемах ядра, смонтирована в `/sys`
* `tmpfs` — временная фс в оперативной памяти, смонтирована в `/dev/shm`, `/run`, `/run/lock`, `/run/user/1000`
* `cifs` — сетевая фс для подключения общих папок windows / samba, в текущей системе не используется

```bash
findmnt -t proc,sysfs,tmpfs,cifs || true
```

```text
TARGET           SOURCE FSTYPE OPTIONS
/sys             sysfs  sysfs  rw,nosuid,nodev,noexec,relatime
/proc            proc   proc   rw,nosuid,nodev,noexec,relatime
/dev/shm         tmpfs  tmpfs  rw,nosuid,nodev,inode64
/run             tmpfs  tmpfs  rw,nosuid,nodev,noexec,relatime,size=401056k,mode=755,inode64
├─/run/lock      tmpfs  tmpfs  rw,nosuid,nodev,noexec,relatime,size=5120k,inode64
└─/run/user/1000 tmpfs  tmpfs  rw,nosuid,nodev,relatime,size=401052k,nr_inodes=100263,mode=700,uid=1000,gid=1000,inode64
```

#### 7. информация о системе через виртуальные файловые системы
##### 7.1 процессор через `/proc/cpuinfo`
```bash
grep -m 1 -E 'model name|cpu MHz|cpu cores|siblings' /proc/cpuinfo; head -n 15 /proc/cpuinfo
```

```text
model name      : AMD Ryzen 5 5600 6-Core Processor
processor       : 0
vendor_id       : AuthenticAMD
cpu family      : 25
model           : 33
model name      : AMD Ryzen 5 5600 6-Core Processor
stepping        : 2
microcode       : 0xa20120a
cpu MHz         : 3500.004
cache size      : 512 KB
physical id     : 0
siblings        : 2
core id         : 0
cpu cores       : 2
apicid          : 0
initial apicid  : 0
```

##### 7.2 память через `/proc/meminfo`
```bash
head -n 10 /proc/meminfo
```

```text
MemTotal:        4010532 kB
MemFree:         2024684 kB
MemAvailable:    2901224 kB
Buffers:           58824 kB
Cached:          1017176 kB
SwapCached:            0 kB
Active:          1051636 kB
Inactive:         631460 kB
Active(anon):     631460 kB
Inactive(anon):        0 kB
```

#### 8. вывод всех текущих точек монтирования двумя способами
##### способ 1 — `findmnt`
```bash
findmnt -l | head -n 25
```

```text
TARGET                   SOURCE      FSTYPE          OPTIONS
/sys                     sysfs       sysfs           rw,nosuid,nodev,noexec,relatime
/proc                    proc        proc            rw,nosuid,nodev,noexec,relatime
/dev                     udev        devtmpfs        rw,nosuid,relatime,size=1960100k,nr_inodes=490025,mode=755,inode64
/dev/pts                 devpts      devpts          rw,nosuid,noexec,relatime,gid=5,mode=620,ptmxmode=000
/run                     tmpfs       tmpfs           rw,nosuid,nodev,noexec,relatime,size=401056k,mode=755,inode64
/                        /dev/sda3   ext4            rw,relatime,errors=remount-ro
/sys/kernel/security     securityfs  securityfs      rw,nosuid,nodev,noexec,relatime
/dev/shm                 tmpfs       tmpfs           rw,nosuid,nodev,inode64
/run/lock                tmpfs       tmpfs           rw,nosuid,nodev,noexec,relatime,size=5120k,inode64
/sys/fs/cgroup           cgroup2     cgroup2         rw,nosuid,nodev,noexec,relatime,nsdelegate,memory_recursiveprot
/sys/fs/pstore           pstore      pstore          rw,nosuid,nodev,noexec,relatime
/sys/fs/bpf              bpf         bpf             rw,nosuid,nodev,noexec,relatime,mode=700
/proc/sys/fs/binfmt_misc systemd-1   autofs          rw,relatime,fd=32,pgrp=1,timeout=0,minproto=5,maxproto=5,direct,pipe_ino=4194
/dev/hugepages           hugetlbfs   hugetlbfs       rw,nosuid,nodev,relatime,pagesize=2M
/dev/mqueue              mqueue      mqueue          rw,nosuid,nodev,noexec,relatime
/sys/kernel/debug        debugfs     debugfs         rw,nosuid,nodev,noexec,relatime
/sys/kernel/tracing      tracefs     tracefs         rw,nosuid,nodev,noexec,relatime
/sys/fs/fuse/connections fusectl     fusectl         rw,nosuid,nodev,noexec,relatime
/sys/kernel/config       configfs    configfs        rw,nosuid,nodev,noexec,relatime
/boot/efi                /dev/sda2   vfat            rw,relatime,fmask=0077,dmask=0077,codepage=437,iocharset=iso8859-1,shortname=mixed,errors=remount-ro
/proc/sys/fs/binfmt_misc binfmt_misc binfmt_misc     rw,nosuid,nodev,noexec,relatime
/run/user/1000           tmpfs       tmpfs           rw,nosuid,nodev,relatime,size=401052k,nr_inodes=100263,mode=700,uid=1000,gid=1000,inode64
/run/user/1000/gvfs      gvfsd-fuse  fuse.gvfsd-fuse rw,nosuid,nodev,relatime,user_id=1000,group_id=1000
/run/user/1000/doc       portal      fuse.portal     rw,nosuid,nodev,relatime,user_id=1000,group_id=1000
```

##### способ 2 — `/proc/mounts`
```bash
head -n 25 /proc/mounts
```

```text
sysfs /sys sysfs rw,nosuid,nodev,noexec,relatime 0 0
proc /proc proc rw,nosuid,nodev,noexec,relatime 0 0
udev /dev devtmpfs rw,nosuid,relatime,size=1960100k,nr_inodes=490025,mode=755,inode64 0 0
devpts /dev/pts devpts rw,nosuid,noexec,relatime,gid=5,mode=620,ptmxmode=000 0 0
tmpfs /run tmpfs rw,nosuid,nodev,noexec,relatime,size=401056k,mode=755,inode64 0 0
/dev/sda3 / ext4 rw,relatime,errors=remount-ro 0 0
securityfs /sys/kernel/security securityfs rw,nosuid,nodev,noexec,relatime 0 0
tmpfs /dev/shm tmpfs rw,nosuid,nodev,inode64 0 0
tmpfs /run/lock tmpfs rw,nosuid,nodev,noexec,relatime,size=5120k,inode64 0 0
cgroup2 /sys/fs/cgroup cgroup2 rw,nosuid,nodev,noexec,relatime,nsdelegate,memory_recursiveprot 0 0
pstore /sys/fs/pstore pstore rw,nosuid,nodev,noexec,relatime 0 0
bpf /sys/fs/bpf bpf rw,nosuid,nodev,noexec,relatime,mode=700 0 0
systemd-1 /proc/sys/fs/binfmt_misc autofs rw,relatime,fd=32,pgrp=1,timeout=0,minproto=5,maxproto=5,direct,pipe_ino=4194 0 0
hugetlbfs /dev/hugepages hugetlbfs rw,nosuid,nodev,relatime,pagesize=2M 0 0
mqueue /dev/mqueue mqueue rw,nosuid,nodev,noexec,relatime 0 0
debugfs /sys/kernel/debug debugfs rw,nosuid,nodev,noexec,relatime 0 0
tracefs /sys/kernel/tracing tracefs rw,nosuid,nodev,noexec,relatime 0 0
fusectl /sys/fs/fuse/connections fusectl rw,nosuid,nodev,noexec,relatime 0 0
configfs /sys/kernel/config configfs rw,nosuid,nodev,noexec,relatime 0 0
/dev/sda2 /boot/efi vfat rw,relatime,fmask=0077,dmask=0077,codepage=437,iocharset=iso8859-1,shortname=mixed,errors=remount-ro 0 0
binfmt_misc /proc/sys/fs/binfmt_misc binfmt_misc rw,nosuid,nodev,noexec,relatime 0 0
tmpfs /run/user/1000 tmpfs rw,nosuid,nodev,relatime,size=401052k,nr_inodes=100263,mode=700,uid=1000,gid=1000,inode64 0 0
gvfsd-fuse /run/user/1000/gvfs fuse.gvfsd-fuse rw,nosuid,nodev,relatime,user_id=1000,group_id=1000 0 0
portal /run/user/1000/doc fuse.portal rw,nosuid,nodev,relatime,user_id=1000,group_id=1000 0 0
```

#### определение типа фс для выбранной точки монтирования
```bash
df -T / /tmp /dev/shm 2>/dev/null || df -T /
```

```text
Файл.система   Тип   1K-блоков Использовано Доступно Использовано% Cмонтировано в
/dev/sda3      ext4   21151568     10205584  9846208           51% /
/dev/sda3      ext4   21151568     10205584  9846208           51% /
tmpfs          tmpfs   2005264            0  2005264            0% /dev/shm
```

#### отличие обычной дисковой фс от виртуальных `/proc` и `/sys`
обычная дисковая фс (например `ext4` на `/dev/sda3`) хранит реальные файлы и каталоги на диске, которые сохраняются после перезагрузки, а виртуальные `/proc` и `/sys` не занимают места на диске — их содержимое динамически формируется ядром в памяти для отображения процессов, настроек и оборудования
