Welcome to the rzg2_flash_writer for gnk board wiki!

Align Renesas RZG2L RZV2L SDK 3.0.2

[clone source]
> 1. git clone https://github.com/xlloss/rzg2_flash_writer.git -b rz_g2l_v2l_gnk

[Toolchain]
> 1. cd ~/; mkdir gnk_board/; cd gnk_board/
> 2. wget https://releases.linaro.org/components/toolchain/binaries/7.3-2018.05/aarch64-elf/gcc-linaro-7.3.1-2018.05-x86_64_aarch64-elf.tar.xz
> 3. export PATH=$PATH:~/gnk_board/gcc-linaro-7.3.1-2018.05-x86_64_aarch64-elf/bin/
> 4. export CROSS_COMPILE=aarch64-elf-

[Build-GNK-G2L]
> make -f makefile.linaro BOARD=GNK_RZV2L OUTPUT_DIR=GNK_RZG2L_OUT clean
> make -f makefile.linaro BOARD=GNK_RZV2L OUTPUT_DIR=GNK_RZG2L_OUT
> ls GNK_RZG2L_OUT/

[Build-GNK-V2L]
> make -f makefile.linaro BOARD=GNK_RZV2L OUTPUT_DIR=GNK_RZV2L_OUT clean
> make -f makefile.linaro BOARD=GNK_RZV2L OUTPUT_DIR=GNK_RZV2L_OUT
> ls GNK_RZV2L_OUT/