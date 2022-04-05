# 修改etc目录大小
```
sed -i '/size_etc/s/6M/20M/g' $root_path/padavan-4.4/trunk/user/scripts/dev_init.sh
```

# 修改内存
```
sed -i '/CONFIG_BOARD_RAM_SIZE=128/s/128/512/g'  $root_path/padavan-4.4/trunk/configs/boards/RM2100/board.mk
```
