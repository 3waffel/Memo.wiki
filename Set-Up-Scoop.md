# Set Up Scoop on Windows

Scoop 是一个相当便捷的 Windows 平台命令行工具，用于管理各种软件的安装与更新等等。  
[Scoop on Github](https://github.com/ScoopInstaller/Scoop)

# 配置 Scoop 安装目录环境变量

`$env:SCOOP='D:\Applications\Scoop'`

# 安装与配置

## 

## 添加软件库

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

