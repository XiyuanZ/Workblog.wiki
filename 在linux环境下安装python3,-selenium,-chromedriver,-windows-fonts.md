***

# python3

> Docker Hub上提供Python官方镜像, 但Selenium不支持PPC64LE架构

`docker pull python`

> 在ubuntu 18.04环境下安装python3

`~: uname -a`

`Linux fw_build 4.15.0-55-generic #60-Ubuntu SMP Tue Jul 2 18:22:20 UTC 2019 x86_64 x86_64 x86_64 GNU/Linux`

> prerequisite

`~: sudo apt-get install build-essential checkinstall`

`~: sudo apt-get install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev`

> 不需要删除python2

`~: python --version (or python -V)`

`Python 2.7.17`

`~: python3 --version (or python3 -V)`

`Python 3.6.9`

# selenium

> install pip3

`~: sudo apt-get update && apt-get upgrade`

`~: sudo apt-get install python3-pip`

`~: pip3 --version`

`pip 9.0.1 from /usr/lib/python3/dist-packages (python 3.6)`

> install selenium

`~: pip3 install selenium`

# chromedriver

# windows fonts

> 浏览器中中文显示方框，需要在系统上安装中文字体

`cd /usr/share/fonts/truetype/`

`sudo mkdir windows-fonts`

> 从windows`C:\Windows\Fonts`拷贝字体文件到linux`/usr/share/fonts/truetype/windows-fonts`

> 建立字体缓存

`sudo apt-get install ttf-mscorefonts-installer`

`sudo apt-get install fontconfig`

`sudo mkfontscale`

`sudo mkfontdir`

`sudo fc-cache -fv`
