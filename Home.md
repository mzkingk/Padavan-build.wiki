# 推荐用法
- 安装一个纯净的除了ssh外啥都没有的padavan
- 安装shellclash，用下载的增强版替换掉默认的clash核心
- 配置好clash，启动！

下边出现的TNAME是路由器型号变量

TNAME=RM2100
# 修改storage大小  
0xc00000这是16进制表示的12582912，修改点主要是两个  
- CONFIG_MTD_STORE_PART_SIZ的值(如0x0400000)替换成16进制表示的新大小(0xc00000)  
- size_etc的值(6M)替换成10进制表示的新空间值(12M)，比如6M、8M、12M，合适值就行，之前默认的6M有点太小  
进制转换在线网站https://www.sojson.com/hexconvert/16to10.html  

12M
```
sed -i '/CONFIG_MTD_STORE_PART_SIZ/s/0x0400000/0xc00000/g' /opt/rt-n56u/trunk/configs/boards/$TNAME/kernel-3.4.x-5.0.config
sed -i '/size_etc/s/6M/12M/g' /opt/rt-n56u/trunk/user/scripts/dev_init.sh
```

20M
```
sed -i '/CONFIG_MTD_STORE_PART_SIZ/s/0x0400000/0x1400000/g' /opt/rt-n56u/trunk/configs/boards/$TNAME/kernel-3.4.x-5.0.config
sed -i '/size_etc/s/6M/20M/g' /opt/rt-n56u/trunk/user/scripts/dev_init.sh

```
超频
```
MHZ=1100
clock=`echo "obase=16 ; ibase=10 ; (((($MHZ/20)-1)*16+2))" | bc`
sed -i "554,556s:0xc2:0x$clock:g" /opt/rt-n56u/trunk/linux-3.4.x/arch/mips/rt2880/init.c
sed -i '/CONFIG_FIRMWARE_CPU_900MHZ/d' /opt/rt-n56u/trunk/configs/templates/$TNAME.config           #删除配置项超频900MHz
echo "CONFIG_FIRMWARE_CPU_900MHZ=y" >> /opt/rt-n56u/trunk/configs/templates/$TNAME.config           #开启超频，仅MT7621可用
```
修改内存
```
sed -i '/CONFIG_RT2880_DRAM_128M=y/s/128M/512M/g' /opt/rt-n56u/trunk/configs/boards/$TNAME/kernel-3.4.x-5.0.config
sed -i '/CONFIG_RALINK_RAM_SIZE=128/s/128/512/g'  /opt/rt-n56u/trunk/configs/boards/$TNAME/kernel-3.4.x-5.0.config
```
$TNAME也可以替换成hanwckf Padavan固件中已有的路由器编号  

# 菜单
```
vim /opt/rt-n56u/trunk/user/www/n56u_ribbon_fixed/state.js
```
# 修改路由后台地址管理员密码等
```
/opt/rt-n56u/trunk/user/shared/defaults.h
```

# 相关地址
- 纯净版Padavan https://github.com/mzkingk/Padavan-build/releases/tag/AtuoBuild
- ShellClash https://github.com/juewuy/ShellClash
- 增强版clash https://github.com/mzkingk/clash/releases/tag/AtuoBuild


自动构建  
https://github.com/LetMeDecay/Padavan-build/blob/master/.github/workflows/build-padavan.yml