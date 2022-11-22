# 转自：https://www.bilibili.com/read/cv16805740
一、在控制面板点击找到程序和功能，找到要卸载的数据库右击“卸载” 
二、删除mysql文件夹，例如：C:\Program Files\下面的MySQL文件夹删除。如果C:\Program Files (x86)\下也有MySQL文件，那么也要删除。
三、windows+R输入“regedit”，打开注册表。 
四、在注册表中找到HKEY_LOCAL_MACHINE\SYSTEM\ControlSet001\Services\eventlog\Application\MySQL，右击删除。
五、删除C:\ProgramData下关于MySQL的文件夹，注意ProgramData文件夹默认是隐藏的，如果找不到可以就执行第6条，如果可以找到可以忽略第6条。 
六、点击工具——>文件夹选项——>查看——>显示隐藏文件夹——>确定 
七、非常重要！！！找到C:\Users\电脑\名称AppData\Roaming\文件夹下的MySQL文件夹，注意该文件夹默认是隐藏的，如果没有找到请参考第六步，如果确实不存在该文件夹则可以不管。 ]