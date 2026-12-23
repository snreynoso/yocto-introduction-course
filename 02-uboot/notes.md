## Task 1.1
git clone --depth=1 --branch v2024.10 https://source.denx.de/u-boot/u-boot.git

## Task 1.2
Building U-Boot
---------------
Set the CROSS_COMPILE environment variable as usual, and run:

- For AArch64::

    make qemu_arm64_defconfig
    make

## Task 1.3
sudo apt install build-essential bison flex bc libssl-dev libgnutls28-dev uuid-dev python3-dev python3-setuptools swig device-tree-compiler qemu-system-arm

qemu-system-aarch64 --version

## Task 1.4
make O=build qemu_arm64_defconfig

## Task 1.5
export CROSS_COMPILE=aarch64-linux-gnu-
export ARCH=arm64

make O=build -j$(nproc) 

## Task 1.6
# Copy the binary
mkdir -p ../output
cp build/u-boot.bin ../output/

# Generate QEMU .dtb
cd ../output
qemu-system-aarch64 -machine virt,dumpdtb=qemu-virt.dtb -cpu cortex-a57 -nographic

## Task 2 
qemu-system-aarch64 -machine virt -cpu cortex-a57 -nographic -bios u-boot.bin
