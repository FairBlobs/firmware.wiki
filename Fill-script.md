I used the following script (written for the fish shell):
```
mkdir tmp/
mkdir firmware/
git -C firmware/ init

# versions 1.1.7 1.2.8 1.3.6 excluded because they don't have firmware included
set versions 1.4.2 1.5.1 1.6.2 1.7.0 1.7.1 1.8.1 1.9.3 1.10.1 1.11.1 1.13.0 17.04.8 17.05.2 17.06.4 17.07.6 17.08.1 17.09.3 17.10.1 17.11.2

for ver in $versions
    echo "Doing version $ver"
    sudo mount -o ro *$ver*/NON-HLOS.bin tmp/
    rm -v firmware/*
    cp -v tmp/image/* firmware/
    sudo umount tmp/
    git -C firmware/ add .
    git -C firmware/ commit -m "Modem $ver"
    git -C firmware/ tag -s $ver -m "$ver"
end
```
Before that, I downloaded all FP OS -manual zips from https://support.fairphone.com/hc/en-us/articles/213290023-Fairphone-OS-downloads-for-Fairphone-2 and extracted all `NON-HLOS.bin` files from the different subdirectories into their folders containing the version number.