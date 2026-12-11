# Linux Basics: Operations Notes

Notes from my own hands-on practice.

## Files and directories

```bash
pwd                 # where am I
ls -la              # list all, long format
cd /var/log         # change directory
mkdir -p a/b/c      # create nested directories
cp -r src dst       # copy recursively
mv old new          # move / rename
rm -rf dir          # remove recursively (careful: no undo)
cat file            # print file
less file           # page through file
tail -f file        # follow a growing log
grep -i error file  # search, case-insensitive
find / -name "*.log" 2>/dev/null
```

## Users and groups

```bash
whoami
id username
useradd -m username
passwd username
usermod -aG group username   # add user to a group, keep existing groups
groupadd groupname
cat /etc/passwd
cat /etc/group
```

## Permissions

Numeric modes: read = 4, write = 2, execute = 1, summed per class
(owner / group / others).

```bash
chmod 755 script.sh   # rwxr-xr-x
chmod 644 file.txt    # rw-r--r--
chmod 600 key.pem     # rw-------  (private keys)
chmod +x script.sh    # add execute
chown user:group file
ls -l                 # check before and after
```

## Packages (RHEL family)

```bash
yum update
yum install package
yum remove package
yum list installed
rpm -qa | grep package
```

## Services and processes

```bash
systemctl status service
systemctl start|stop|restart service
systemctl enable service      # start on boot
journalctl -u service -n 50   # last 50 log lines for a service
ps -ef | grep process
kill PID                      # polite stop
kill -9 PID                   # force, last resort
```

## Disk and memory

```bash
df -h
du -sh /var/log
free -m
top
```
