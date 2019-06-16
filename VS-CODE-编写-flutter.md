VSCode安装Flutter插件
打开VSCode的Flutter插件界面，然后用在搜索框中输入Flutter,第一个就是Flutter插件了。点击install就可以进行安装了

安装完Flutter插件后，Dart也安装好了。

这时候已经可以编写Flutter程序了，但是还没有预览的地方，也就是虚拟机没有开启。

# 一条命令快速开启虚拟机

开启虚拟机需要两个步骤：

打开emulator.exe这个程序，你可以巧妙利用windows的查找工具进行查找。
打开你设置的虚拟机，批处理时需要填写你设置的虚拟机名称。
具体步骤如下：

新建一个xxx.bat文件到桌面
查找emulator.exe文件的路径，把查找到的路径放到bat文件中（如图）。 alt 你一般会查找到两个emulator.exe文件，一个是在tools目录下，一个是在emulator目录下，我们选择emulator目录下的这个,复制它的路径。
```json
C:\Users\Administrator\AppData\Local\Android\Sdk\emulator\emulator.exe
```


打开Android Studio，并查看你的AVD虚拟机名称，复制这个名称

然后根据你复制的名称，把bat文件输入成如下形式。
```json
C:\Users\Administrator\AppData\Local\Android\Sdk\emulator\emulator.exe -netdelay none -netspeed full -avd Nexus_5X_API_28
```
进行保存后(看情况使用管理员身份运行)双击bat文件，就可以迅速打开虚拟机了。

参数解释：

-netdelay none :设置模拟器的网络延迟时间，默认为none，就是没有延迟。
-netspeed full: 设置网络加速值，full代表全速。
# flutter run 开启预览
在VSCode中直接打开终端，快捷键是ctrl+~，然后在终端中输入`flutter run`命令。

# vs code 热加载

* r 键：点击后热加载，也就算是重新加载吧。
* p 键：显示网格，这个可以很好的掌握布局情况，工作中很有用。
* o 键：切换android和ios的预览模式。
* q 键：退出调试预览模式。


