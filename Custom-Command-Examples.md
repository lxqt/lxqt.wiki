A collection of commands and scripts which can be used in the custom command widget of `lxqt-panel`.

### Used partition space in /dev/sda1
```bash
df -h|grep sda1|awk {'print $5'}
```
On left click: "filelight" or similar tools

### Temperature
```bash
acpi -t |awk {'print $4'}|sed 's/.0$//' 
```
```bash
cat /sys/class/thermal/thermal_zone0/temp |cut -c1,2
```
On left click: "Qps"

### Battery percentage:
![schermata-01-13-11-11](https://user-images.githubusercontent.com/10681413/149312160-f3b25901-ed42-4d79-8836-a021e6e48f78.png) 
```bash
upower -i /org/freedesktop/UPower/devices/battery_BAT0|grep percent|awk {'print $2'}
```
### Battery remaining time:
```bash
upower -i /org/freedesktop/UPower/devices/battery_BAT0|grep time|awk {'print $4,$5'}
```
### Free memory percentage:
```bash
free | grep Mem | awk '{print $7/$2 * 100.0}'|cut -d '.' -f 1
```

### Network speed:
![immagine](https://github.com/user-attachments/assets/0c97c1ca-734f-464e-ad37-dd78625dade3)
```bash
ifstat | grep enp2s0f3u2u4 | awk '{print "⬇ "$2" KB/s ⬆ "$3" KB/s"}'
```
(see https://github.com/lxqt/lxqt/discussions/2600)
Bandwidth/month:

![immagine](https://github.com/user-attachments/assets/6f2302da-6a36-4258-85fa-8fede61096b0)
```bash
vnstat -m|grep estim|awk '{print $8 $9}
```

