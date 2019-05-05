Welcome to the svim wiki!
## svim  全域vim/geekey极速键盘

svim让用户在 每一个 编辑器，文本框 中都能使用 **vim** 模式编辑；并提供非常方便的geekey快捷键作为辅助，让日常编辑工作效率更高。

https://ovo.ltd/documents/16/svim_setup.2019.05.05.exe
https://ovo.ltd/documents/17/svim.2019.05.05.zip
https://ovo.ltd/projects/svim/

###svim模式 —— 在每一个编辑器和文本框都能用vim模式编辑

### svim支持大部分vim编辑操作

svim通过检测和管理键盘/鼠标事件，实现了全系统范围的vim行为模拟。
svim实现了大部分vim操作，支持normal/visual/insert三种模式。

#### normal模式
在启动svim模式后，svim所在模式即为normal模式。该模式下我们可以通过由字符或字符组合命令实现光标移动或者编辑操作，或者进入其它模式。

#### insert模式
normal模式下，按下 i/a 键进入插入模式，可以在当前模式插入字符，插入模式下，按esc进入normal模式

#### visual模式
在normal模式下，按 v 即可进入visual模式，然后移动光标选择范围。visual模式下，按 v 或者 esc 退出到 normal 模式。


### svim/vim常用操作，入门介绍

同vi/vim一样，在normal模式下，用户使可用h/j/k/l及以下命令来移动光标位置

&              &k（上）
					 
h（左）&              &l（右）

&              &j（下）

w &    &下移一个单词
b &    &前移一个单词
e &    &移动到单词尾部（大部分环境同w）
0 &    &移动到行首
$ &    &移动到行尾
{ &    & 跳到段首
} &    & 跳到段尾

常用命令
i &    & 当前位置插入
I &    & 在行首插入
a &    & 同 i ，当前位置插入
A &    & 在行末插入
o &    & 往下插入一行
O &    & 往上插入一行

x &    & 删除当前字符
d &    & 删除visual模式中选择的片段
d  w &    & 删除当前单词
d d &    & 删除当前行


s &    & 删除当前字符，并进入insert模式
c &    & 同 s，删除当前字符，并进入insert模式
c w &    & 删除当前档次，并进入insert模式
c  b &    & 删除当当前词头部，并进入insert模式
c c &    & 删除当前行，并进入insert模式

y &    & 拷贝 visual模式下选中部分
y  w &    & 拷贝当前单词
y b  &    & 拷贝前一个单词次
y y &    & 拷贝当前行

p &    & 粘贴剪切板内容（如果剪切内容是整行，则在下一行开始粘贴）
P &    & 粘贴接切板内容（如果剪切内容是整行，则在上一行开始粘贴）
u &    & 撤销上一步操作
U &    & 重做上一步撤销的操作
J &    & 将当前行与下一行合并

g g &    & 跳到当前编辑区最前方
G &    & 跳转（前导数字N，则跳到第N行，否则跳到编辑区末尾）

### svim模式开启/关闭

在svim程序面板上，单击 v 键 可以开启或关闭svim模式。
svim模式也可以通过快捷键快速开启/关闭，快捷热键 CapsLock+v （开启geekey快捷键模式情形下）

### svim的特殊设定

在normal状态下，按下esc键会向系统发送esc，而visual和insert模式下，esc会被拦截，svim状态返回normal状态。
基于windows下普遍的输入特性，append(a) 命令不在表示在当前字符之后插入 而是和 insert(i) 命令一样都是在当前位置插入。
为了大部分输入环境的行为一致，svim不支持r/R操作。

#### 对中文输入的特别支持

相信用过vim来编辑中文的同学都曾遇到痛点：
> 中文输入法状态下，按键会先被输入法捕获，为了输入编辑命令和汉字，不得不频繁切换输入法的中英文状态。
 
svim通过直接处理键盘事件，优先级高于输入法，因此normal模式下，命令直接被svim处理，输入法不需要再反复切换中英文状态。

## GeeKey 极速键盘

GeeKey快捷键系统提供了一套额外的按键映射，在svim模式之框架之外的补充了一套无模式的快捷编辑方案。

GeeKey 方案同样秉承了vim的基本精神：

> 让手指尽量不离开主键盘区域

为达到这个目的，在不影响按键原有功能和布局的原则下，GeeKey方案以使用频率相对低的CapsLock作为基础热键。

![截图](https://ovo.ltd/media/images/geekeyFang_An_.width-800.png)

如图所示，通过热键，最常用编辑操作（上下左右，Home/End，PageUp/PageDown）都不用移动手掌，只需要CapsLock+相应按键即可完成。（为行文指称方便，下文统一称映射后的CapsLock为GeeKey）
GeeKey 与 Esc, ~ , Tab, Shift, Ctrl, Win Alt 的按键位置可以通过svim面板进行交换（但需要以管理员模式运行程序才能操作，重启生效）。其余与GeeKey连用的映射则可以随时通过相应方式方便地进行修改。

### GeeKey方案快捷键组合的四种类型

I. 快捷编辑键
&    &点击相应按键定义区,然后选择热键功能, 即可完成定义. 
&    &触发编辑键 X：GeeKey+X

II. 输入快捷文本
&    & 点击相应按键定义区, 在弹出的文本框中输入文字, 然后点击确定即可定义文本按键内容
&    & 触发文本键 X：GeeKey+X（或GeeKey+Space X 触发 X 的 空格绑定）
				
III. 操作录制
&    & 录制操作序列到按键X： Ctrl+GeeKey+X （或者Ctrl+GeeKey+Space+X）开始录制;   Ctrl+GeeKey 结束录制;
&    & 在弹出对话框中, 可以修改操作序列和重放速率（当重放速率为0时, 表示无间隔重放操作序列）。修改完成后, 点击确定保存录制.
&    & 触发操作键 X：GeeKey+X（或者GeeKey+Space X 触发空格绑定）

IV. 快速启动程序
&    & 操作和快捷文本类似，点击相应按键的定义区(如图中F2键)，然后选择或输入程序路径，最后点击确认。
&    & 触发程序键 X：GeeKey+X（或 GeeKey+Space X 触发空格绑定）

### 批量操作/自动补全

GeeKey系统提供了类似vim的前导数字批量操作功能：

GeeKey+~   【非零数N】  【操作】 &            & 【操作】会被执行N次

例：GeeKey+~  99  【下移光标】   会执行向下移动99行的操作

GeeKey+Tab&    &按键 开启/关闭 自动补全功能。

GeeKey会根据输入历史记录自动提供候选项。当出现候选项菜单时，可以忽略选项继续输入，也可以用上下光标移动或者Tab选择候选项，最后使用Return/Tab之一来将候选项补齐到输入区，Esc可以取消此次补全。

## svim命令定制

svim定制自由度很大。软件启动的所有配置信息都在文件 %安装文件夹%/config/svim.ini 中。

当配置出现错误，软件不能启动时，用户需要删除svim.ini，并重启svim。

所有的配置项，都形式`项目名字::值||`出现，
```
doubleclickfix::True||
macro_map_y::copy:0:right ctrl,d, :c,d, :c,u, :right ctrl,u, ||
svim_map_v::visual mode||
color_map_space::#cfefa1||
```
用户可根据自己的需要和喜好，配置此文件内容。

例：配置svim normal 模式中 q q 命令 （在normal模式下，按下两个q，svim指示器会提示：未知命令q__q）
	1. Ctrl+GeeKey+T 录制操作到T（Ctrl+GeeKey结束录制），
	2. 复制 日志窗口中的 录制的结果XXX 
	3. 打开配置文件svim.ini， 添加如下新行, 最后保存文件
	    ```
			svim_map_q__q::XXX||
			```
	4. 最后使用菜单栏，布局>从文件导入， 重新载入svim.ini （如果不重新载入，svim会自动覆盖掉修改后的svim.ini）


### 修复鼠标硬件错误导致的错误双击
svim窗口 选项>配置 中可以设置 修复 鼠标双击硬件错误（因为作者鼠标恰好坏了）
当勾选此项时，鼠标左键抬起操作引发的额外左键按下抬起操作会被忽略。

### 取色器
按住GeeKey，然后鼠标点击屏幕任意一点位置，鼠标单击事件会被忽略，但是该像素点的颜色信息会打印到日志窗口中。