**There are multiple ways to acquire the script.**<br>
**The recommended method is using git.**

<hr>

## release file
Check the [release page](https://github.com/UnconnectedBedna/shrink-backup/releases) and download the tar.gz file from desired release.<br>
Extract the files in desired location and run script.

<hr>

## git
**To download/clone the script/repo:**
```
git clone https://github.com/UnconnectedBedna/shrink-backup
```
A directory called shrink-backup will be created containing required files.

**To make the script executable:**
```
cd shrink-backup
chmod +x shrink-backup
```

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

## wget
```
wget https://raw.githubusercontent.com/UnconnectedBedna/shrink-backup/main/shrink-backup -O shrink-backup
```
Be aware that only the script file will be downloaded. It will work just fine, but if not using default exclude directories, the config file will have to be created manually. Please see: [`-t` (exclude.txt)](https://github.com/UnconnectedBedna/shrink-backup?tab=readme-ov-file#-t-excludetxt)

**To make the script executable:**
```
chmod +x shrink-backup
```

<hr>

## curl
Instructions coming, solution is not implemented yet.