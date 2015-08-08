Too many open files / Open files limit
===

To check the current kernel setting:
```sh
$ cat /proc/sys/fs/file-max
411663
```

To check the current `sysctl` setting:
```sh
$ sysctl fs.file-max
fs.file-max = 411663
```

To check the soft limit of the current shell session:
```sh
$ ulimit -Sn
1024
$ ulimit -n
1024
```

To check the hard limit of the current shell session:
```sh
$ ulimit -Hn
4096
```

To raise the soft limit of the current shell session:
```sh
$ ulimit -Sn 3072
```
(This can never be higher than the hard limit.)

To lower the hard limit of the current shell session:
```sh
$ ulimit -Hn 3072
```
(This can never be lower than the soft limit. Once set, a non-root user cannot raise it again. Using `sudo` does not help. The only way to get rid of it is terminating the current shell session and start a new one.)

To change the current kernel setting:
```sh
$ echo 654321 | sudo tee /proc/sys/fs/file-max
654321
$ cat /proc/sys/fs/file-max
654321
$ sysctl fs.file-max
fs.file-max = 654321
```
(The highest value that could be set on Ubuntu 14.04 Desktop i386 is `2 ** 32 - 1 = 4294967295`.)

To change the current `sysctl` setting:
```sh
$ sudo sysctl -w fs.file-max=123456
fs.file-max = 123456
$ cat /proc/sys/fs/file-max
123456
$ sysctl fs.file-max
fs.file-max = 123456
```

To change the `sysctl` settings permanently, edit `/etc/sysctl.conf`:

    ...
    fs.file-max = 1000000
    ...

(The will be effective after a reboot, or after `sudo sysctl -p` is executed.)

To change the per user soft / hard limit, edit `/etc/security/limits.conf`:

    ...
    *         soft    nofile    12345
    *         hard    nofile    23456
    root      soft    nofile    123456
    root      hard    nofile    234567
    @users    soft    nofile    10000
    @users    hard    nofile    20000
    ...

To Be Confirmed
---
In some environments (notably the *Red Hat* / *CentOS* family), the following edits may be need to `/etc/pam.d/login` or `/etc/pam.d/common-session`, depending on situation:

    ...
    session required pam_limits.so
    ...

The following edit may also be needed to `/etc/pam.d/system_auth`:

    ...
    session required /lib/security/$ISA/pam_limits.so
    ...
