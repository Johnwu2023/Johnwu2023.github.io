# 提升实战兼容性的 3 个关键习惯
## 1. 镜像与路径纯英文无空格：
> [!TIP]
>  拷入 Ventoy 分区的 ISO/WIM/IMG 文件名及所在文件夹路径，不要包含中文、空格或特殊符号（例如改为 Win11_24H2.iso、WePE_64.iso）。很多老主板或 Linux 镜像引导失败都是因为路径字符解析异常。 
## 2. 首次在开启 Secure Boot 的电脑启动时导入密钥： 
> [!TIP]
> 第一次在开启安全启动的新电脑上引导时，如果弹出蓝底白字的 MOK Management 界面，属于正常现象。按顺序选择 Enroll key from disk -> VTOYEFI -> ENROLL_THIS_KEY_IN_MOKMANAGER.cer -> Continue -> Yes -> Reboot 即可，同一台机器只需操作一次。 
## 3. 遇到个别镜像卡死时切换启动模式： 
> [!TIP]
> 选中镜像按回车前，可以先按以下快捷键切换底层引导方式：
• Windows / PE 镜像进不去或蓝屏： 按 Ctrl + w 切换为 Wimboot 模式。
• Linux 发行版卡在找不到介质： 按 Ctrl + r 切换为 Grub2 模式。
• 极少数精简工具盘无法引导： 按 Ctrl + d 切换为 Memdisk 模式（将整个镜像加载到内存运行）