## 准备
### 下载或克隆至本地
1. Download ZIP\
您只需要在首页点击`Code`按钮,然后选择`Download ZIP`,等待浏览器下载完成后解压即可\
目前这只适用于PC端,如果您的屏幕过小, 在首页并不会有`Code`按钮为您提供下载, 如果您希望解决该问题,您应该前往浏览器设置并选择`桌面版网站`, 但这并不适用于全部浏览器!
2. Clone\
打开`Git Bash`, 然后执行`clone`命令
```
git clone https://github.com/boringmj/adminservice-collaboration.git
```
### 安装依赖并使用自动加载
1. 下载并安装 [composer](https://www.phpcomposer.com/), 您可以前往[composer 官网](https://www.phpcomposer.com/) 获取帮助
2. 进入到项目根目录下, 这一步可能存在差异, 请根据情况自行修改命令
```
cd adminservice-collaboration
```
3. 使用 `composer` 命令安装依赖, 执行命令前, 您应该确保您已经将 composer 加入到 PATH (Linux 见官网), 请前往官网获取帮助
```
composer install
```
### 开启 WebServer 程序
1. 进入到项目根目录下, 执行 `php` 命令,详情参考[php webserver](https://www.php.net/manual/zh/features.commandline.webserver.php)
```
php -S localhost:8000 -t public/
```
2. 我们提高了一个简易的 webserver 启动脚本,您只需进入项目根目录下执行下面的命令即可开启
```
php start
```
注意: 上面的命令都需要 php 的支持,且需要正确设置 php 的环境变量\
\
\
\
[开始](#)