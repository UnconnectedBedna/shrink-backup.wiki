There are multiple ways to acquire the script.<br>
**The recommended method is using git.**

<hr>

## git
**To download/clone the script/repo:**
```
git clone https://github.com/UnconnectedBedna/shrink-backup
```
A directory called shrink-backup will be created containing required files.

### Update
While in the directory where the script is located, type:<br>
```
git pull
```

### Switch branch
**To switch between the main and testing branches:**
```
# directory where the script is located
cd /path/to/shrink-backup

# switch to testing
git checkout testing

# switch back to main
git checkout main
```

<hr>

## release file
Check the [release page](https://github.com/UnconnectedBedna/shrink-backup/releases) and download the tar.gz file from desired release.<br>
Extract the files in desired location and run script.

<hr>

## wget
```
wget https://raw.githubusercontent.com/UnconnectedBedna/shrink-backup/main/shrink-backup -O shrink-backup
```
Be aware that only the script file will be downloaded. It will work just fine, but if not using default exclude directories (using option `-t`), the config file (exclude.txt) will have to be created manually. Please see: [`-t` (exclude.txt)](https://github.com/UnconnectedBedna/shrink-backup?tab=readme-ov-file#-t-excludetxt)

**To make the script executable:**
```
chmod +x shrink-backup
```

**To update, re-run the `wget` line to overwrite the old version of shrink-backup.**

<hr>

## curl - shrink-backup install script
Special thanks to [framps](https://github.com/framps)

By using this installer, files for the application will be installed at appropriate locations on your system, make the script executable and available within `$PATH`.

As always, when running scripts directly from the internet, make sure you know the [code](https://github.com/UnconnectedBedna/shrink-backup/blob/install/installer.sh) is safe, ESPECIALLY when used in combination with sudo.  
The install script is located in its [own branch](https://github.com/UnconnectedBedna/shrink-backup/tree/install) of this repo.

**Install with:**
```
curl https://raw.githubusercontent.com/UnconnectedBedna/shrink-backup/install/installer.sh | sudo bash
```

**To update, rerun the install script with above line.**

Note that `exclude.txt` is renamed to `shrink-backup.conf` and placed in `/usr/local/etc`.
```
Script location:       /usr/local/sbin/shrink-backup
Exclude file location: /usr/local/etc/shrink-backup.conf
README location:       /usr/share/doc/shrink-backup/README.md
LICENSE location:      /usr/share/doc/shrink-backup/LICENSE
Log location:          /var/log/shrink-backup.log
```