导航至以下路径：
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters
查看右侧是否有 AllowInsecureGuestAuth：
如果有：双击它，将数值数据改为 1。
如果没有：在空白处右键选择 新建 -> DWORD (32位)值，命名为 AllowInsecureGuestAuth，并将数值修改为 1。
重启