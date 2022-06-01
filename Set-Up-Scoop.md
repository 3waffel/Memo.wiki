Scoop 是一个方便好用的 Windows 平台命令行工具，可用于管理各种软件的安装与更新。  
[Scoop on Github](https://github.com/ScoopInstaller/Scoop)  
[Scoop official site](https://scoop.sh)

### 配置
配置环境变量使 Scoop 和安装的软件都在配置的目录下  
`$env:SCOOP='D:\Applications\Scoop'`

### 安装
[Quick Start](https://github.com/ScoopInstaller/Scoop/wiki/Quick-Start)

### 添加软件库
`scoop bucket add <bucketname>`

+ main - Default bucket for the most common (mostly CLI) apps
+ extras - Apps that don't fit the main bucket's criteria
+ games - Open source/freeware games and game-related tools
+ nerd-fonts - Nerd Fonts
+ nirsoft - Almost all of the 250+ apps from Nirsoft
+ java - A collection of Java development kits (JDKs), Java runtime engines (JREs), Java's virtual machine debugging tools and Java based runtime engines.
+ nonportable - Non-portable apps (may require UAC)
+ php - Installers for most versions of PHP
+ versions - Alternative versions of apps found in other buckets

### 常用命令
`scoop help`

### 软件包搜索
[Scoop Directory](https://rasa.github.io/scoop-directory/)
