# AzurLaneAutoScript 手动安装教程

由于国内访问 Github，Pypi 不稳定，国产模拟器带有私改 ADB 导致无法连接，傻瓜式安装包不再维护等原因，国内用户使用傻瓜式安装包安装会有诸多问题。下面介绍如何手动安装 Alas。

注1：傻瓜式安装包在非国内环境和非国产模拟器上仍能使用。

注2：国产模拟器有夜神模拟器（NoxPlayer），MuMu模拟器（MumuPlayer），雷电模拟器（LDPlayer），逍遥模拟器（MemuPlayer）等，非国产模拟器有蓝叠模拟器（BlueStacks）等。



## 前言

具有一定知识，会使用搜索引擎解决遇到的问题，被视为是 Alas 的使用门槛。如果你在寻找一个简单的脚本，或者是一个能在手机上运行的脚本，Alas 可能不是你想要的。



## 获取 Alas

1. 请使用 Git，不要直接下载源码的 zip 压缩包。

   假设你希望安装在 `D:/AzurLaneAutoScript`，那么就在 `D:/` 执行：
   
   （下面的内容统一以安装在 `D:/AzurLaneAutoScript` 为例）

```
git clone https://github.com/LmeSzinc/AzurLaneAutoScript
```

​	这将下载超过 100MB 的内容，如果你访问 Github 确有困难，可以使用 [码云镜像](https://gitee.com/lmeszinc/AzurLaneAutoScript)：

```
git clone https://gitee.com/lmeszinc/AzurLaneAutoScript
```

> 如果你遇到了网络连接问题，重试即可

2. 进入目录

```
cd AzurLaneAutoScript
```

3. 由于 Gitee 的同步不是实时的，无论你使用的是 Github 还是 Gitee，这里都建议你把另一个仓库加上，以备不时之需。

```
git add remote github https://github.com/LmeSzinc/AzurLaneAutoScript
```

​	或者

```
git add remote gitee https://gitee.com/lmeszinc/AzurLaneAutoScript
```



## 准备运行环境

由于 Alas 使用 python 版本和依赖都比较旧，这里建议创建一个新的 python 虚拟环境，而不是使用你本机安装的 python。下面以 Anaconda 为例创建虚拟环境，当然，你也可以使用 venv 等。

1. 创建名为 alas 的虚拟环境，你也可以将它命名为任意名字。python 版本指定为 3.7.6。（3.7.8 也可以，但是不要使用 3.8 或更高版本，以免带来麻烦）

```
conda create -n alas python==3.7.6 -y
```

2. 激活刚才创建的虚拟环境：

```
conda activate alas
```

3. 安装依赖（这里使用了豆瓣源）：

```
pip install -r D:\AzurLaneAutoScript\requirements.txt -i https://pypi.douban.com/simple/
```

>如果你遇到了网络连接问题，重试即可

> 如果你遇到了 pip 需要更新的问题
>
> ```
> WARNING: You are using pip version 21.0.1; however, version 21.1.3 is available.
> ```
>
> 可以执行以下命令解决，也可以无视
>
> ```
> python -m pip install --upgrade pip
> ```

> 如果你在安装 Python-Levenshtein 的时候遇到 Microsoft Visual C++ 14.0 is required，可以在 [这里](https://www.lfd.uci.edu/~gohlke/pythonlibs/) 下载它的 wheel 文件，然后用 pip 安装
>
> ```
> pip install python_Levenshtein-0.12.0-cp37-cp37m-win_amd64.whl
> ```



## 准备模拟器

1. 选择一款模拟器，并在上面安装碧蓝航线，模拟器分辨率设置为 `1280x720` 。

   不要使用 Mumu 手游助手（俗称黄 Mumu），因为它没有 ADB。

   经测试，主流模拟器在高配电脑上无显著性能差异，如果你已经在使用一款模拟器了，也不需要更换。

   > 如果你使用的是雷电模拟器（LDPlayer）或者蓝叠模拟器（BlueStacks）等，需要在模拟器的设置中启用 ADB。

2. 配置 ADB。

   在 [这里](https://developer.android.com/studio/releases/platform-tools) 获取最新的 ADB，并把它配置于环境变量中。

3. 替换模拟器的 ADB。

   由于国产模拟器都带有私改的 ADB，而不同版本的 ADB 会互相结束对方。为了避免这个问题，需要统一使用最新的 ADB。前往你的模拟器的安装根目录，寻找 `adb.exe`，用刚才配置于环境变量中的 ADB 替换它。如果你装有多款模拟器，建议全部都替换掉，以防止你在打开其他模拟器的时候 ADB 的连接被断开。

   以夜神模拟器为例，夜神模拟器安装目录下有两个 ADB，`adb.exe` 和 `nox_adb.exe` ，备份它们并删除。复制两份 `adb.exe` 到夜神模拟器安装目录，重命名为 `adb.exe` 和 `nox_adb.exe`。

   替换完成后，关闭你所有的模拟器，再重新打开，执行

```
adb devices
```

​	如果你看到像下面的内容，说明替换成功：

```
List of devices attached
127.0.0.1:59865 device
```

​	如果你看到像这样的内容，说明替换失败，可能是有文件未替换：

```
adb server version (36) doesn't match this client (41); killing...
```

4. 安装 [uiautomator2](https://github.com/openatx/uiautomator2)，这是一个自动化测试的库。在安装前，需要先打开你要使用的模拟器。

```
python -m uiautomator2 init
```

​	安装完成后，你会在模拟器中看到一个小黄车图标的应用，名为 `ATX`。



## 运行 Alas

1. 测试 Alas 是否能打开。在激活虚拟环境后，执行：

```
python alas_cn.pyw
```

​	如果 Alas 的图形界面出现，说明一切正常。

2. 新建快捷方式。

   找到 `D:\AzurLaneAutoScript\alas_cn.pyw`，右键，创建快捷方式。

   找到刚创建的快捷方式，右键，属性，找到 `快捷方式` 选项卡，将目标修改为：（注意这里使用的是 `pythonw.exe`，而不是 `python.exe`，使用带 `w` 的运行 GUI 程序，不会有 cmd 窗口）

```
"D:\Anaconda3\envs\alas\pythonw.exe" "D:\AzurLaneAutoScript\alas_cn.pyw"
```

​	`D:\Anaconda3\envs\alas\pythonw.exe` 需要替换为你虚拟环境的 `pythonw.exe` 的路径。

​	`D:\AzurLaneAutoScript` 需要替换为你的 Alas 安装目录。

> 如果你玩的不是国服，需要将 `alas_cn.pyw` 更改为对应文件。
>
> 如果你玩的不是国服，但希望使用中文界面，参考 [#87](https://github.com/LmeSzinc/AzurLaneAutoScript/issues/87) 。

​	双击快捷方式，如果 Alas 的图形界面出现，说明一切正常。

​	现在可以将快捷方式放到任何你喜欢的地方，比如桌面。



## 更改 Alas 设置

1. 进入`设备设置`，`模拟器`，将 `设备` 修改为你的模拟器的 `SERIAL`。

   以下是主流模拟器的默认 serial，如果你使用了模拟器多开，那么它的 serial 将不是默认的。

   | 模拟器   | Emulator | serial          |
   | ---------- | ---------- | --------------- |
   | 蓝叠模拟器 | BlueStacks  | 127.0.0.1:5555 |
   | 夜神模拟器 | NoxPlayer  | 127.0.0.1:62001 |
   | MuMu模拟器 | MuMuPlayer | 127.0.0.1:7555  |
   | 逍遥模拟器 | MemuPlayer | 127.0.0.1:21503 |
   | 雷电模拟器 | LDPlayer   | emulator-5554 或 127.0.0.1:5555 |
   
   注：对于雷电模拟器，可以两个都试试。
   
   如果你确实不清楚，可以执行 `adb devices` 查看，前提是你已经替换过 ADB 了。
   
2. 修改 `包名`，`com.bilibili.azurlane` 是 B 服的包名，如果你玩的是 B 服，不需要修改。如果不是，需要自己寻找并修改。

3. 在 `ADB设置` 选项卡中修改 `设备截图方案` 和 `设备控制方案`。推荐设置为 `ADB` 和 `minitouch`，也可参考以下性能测试。

> 2020.04，对常见模拟器上的不同截图和控制方式进行性能测试。测试平台 Windows 10，I7-8700k，1080ti，nvme SSD，模拟器分辨率1280x720，碧蓝航线 60 帧开启，进入地图 7-2，执行100次取平均。
> 
> | 设备       | Device     | 模拟器版本 | 安卓版本 | adb截图 | u2截图 | adb点击 | u2点击 |
> | ---------- | ---------- | ---------- | -------- | ------- | ------ | ------- | ------ |
> | 逍遥模拟器 | MemuPlayer | 7.1.3      | 5.1.1    | 0.308   | 0.275  | 0.294   | 0.146  |
> | 雷电模拟器 | LDPlayer   | 3.83       | 5.1.1    | 0.329   | 0.313  | 0.291   | 0.146  |
> | 夜神模拟器 | NoxPlayer  | 6.6.0.0    | 5.1.1    | 0.339   | 0.313  | 0.505   | 0.141  |
> | MuMu模拟器 | MuMuPlayer | 2.3.1.0    | 6.0.1    | 0.368   | 0.701  | 0.358   | 0.148  |
> | 一加5      | Oneplus5   |            | 7.1.1    | 1.211   | 0.285  | 0.447   | 0.160  |

> 2020.06，添加了 [aScreenCap](https://github.com/ClnViewer/Android-fast-screen-capture) 截图，并对其和蓝叠模拟器 (BlueStacks) 追加测试。
>
> 注意： aScreenCap 在部分模拟器上无法运行，且本身不再维护。
>
> | 设备             | Device          | 模拟器版本   | 安卓版本 | aScreenCap截图 | adb截图 | u2截图 | adb点击 | u2点击 |
> | ---------------- | --------------- | ------------ | -------- | -------------- | ------- | ------ | ------- | ------ |
> | 夜神模拟器       | NoxPlayer       | 6.6.0.0      | 5.1.1    | 0.242          | 0.408   | 0.368  | 0.532   | 0.142  |
> | 蓝叠模拟器(台湾) | BlueStacks (TW) | 4.205.0.1006 | 5.1.1    | 0.129          | 0.280   | 0.458  | 0.234   | 0.151  |

> 2020.08，添加了 [minitouch](https://github.com/openstf/minitouch) 控制，minitouch 在所有模拟器上的点击耗时均为 0ms。为防止点击过快，添加延时 50ms。

4. 点击 `运行` 来保存，点击 `编辑` 返回。可以开始使用了。



## 更新 Alas

执行这个命令，然后重新打开 Alas ，即可更新：

```
git pull
```

Alas 仍在积极开发中，每天都可能会有 commit，请保持更新。



## 最后

如果你在安装过程中有疑问，可以加入 Alas 的 Discord 或 QQ 群询问，链接在 README.md 中。

注意（加群潜规则，雾）：

- Discord server 可随意加入，但需要确认 Rules 频道中的规则才能解锁所有频道，且需要成为成员至少 5 分钟才能发言（为了防止 bot spam）。
- 加入 QQ 群需要提供你的 Github 用户名，且该帐号不能是一周内注册的（为了防止奇怪的人加群，以及防止群太水）。如果你确实没有 Github 帐号，或者不希望 Github 帐号与 QQ 号有所关联，在加群问题中填入任意有意义的内容即可，~~总之别填无~~。


