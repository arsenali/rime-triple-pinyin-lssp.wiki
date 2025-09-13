
# 安装说明

本方案主要用于手机打字，可挂接在安卓系统中文输入法和苹果手机仓输入法，也可挂接在windows系统小狼毫输入法中，安装方法是：

[安卓版和windows版](https://github.com/arsenali/rime-triple-pinyin-lssp/wiki/安卓版和windows版)

[苹果版](https://github.com/arsenali/rime-triple-pinyin-lssp/wiki/苹果版)


# 去重原理

本方案准确且高效的关键在于通过三拼组合消除重复音节，任意三码组合会生成唯一的一个带调拼音音节，比普通的26键方案更准确，去重原理是：

## 声母去重原理

通过前两码声韵组合，在第2码消除第1码的共键声母，规则包括：
1. g/j, k/q, h/x：  
   因为gkh只和1、3类韵母相拼，jqx只和2、4类韵母相拼，所以共键声母被自然区分，  
   例如只有ga而没有ja，所以g/j+a=ga，只有ji而没有gi，所以g/j+i=ji；
2. “零声母/y/w”：  
   因为零声母只和第1类韵母相拼，声母y只和第2、4类韵母相拼，声母w只和第3类韵母相拼，所以三个声母被自然区分，  
   例如“零/y/w”+a=´a, “零/y/w”+ia=ya, “零/y/w”+ua=wa, “零/y/w”+ue=yue。  
   注：声母y、w也是零声母的一种形式，例如ya=´ia, wa=´ua, yue=´ue。
3. zh/z, ch/c, sh/s, r/f：  
   由于这8个声母后面都只跟第1、3类韵母而不跟第2、4类韵母，例如只有zhan、zan而没有zhian、zian，只有zhuan、zuan而没有zhüan、züan，所以把zh,ch,sh,r所跟韵母放在第1、3行，把z,c,s,f所跟韵母放在第2、4行。  
   注：7个整体认读音节“zhi,chi,shi,ri,zi,ci,si”的韵母虽然写作i，但其实和单音节韵母i不同韵，因此归为第1类韵母，安排在第1、2行的第3键上。

通过前两码组合，共键声母全部得以区分。


## 韵母去重原理

通过三拼组合，在第3码消除第2码的共键韵母，其原理是：
以3x5键盘为例，第三码分布规律是：
1. 韵母去重：第二码中的三个共键韵母按照韵尾的不同分布在1-3行上；
2. 声调：用1-5列分别输入1-4声和轻声。

<br>

---
# 五类汉字编码

本方案可一对一转换带调汉语音节，因此可输出五类汉字编码：

 - 原始输入码（即输入的内容）  
![yuanma](https://github.com/user-attachments/assets/5ad5358e-76cd-4a81-a2d6-e330d7b6043b)

 - 全拼（无声调拼音）  
   quan pin(wu sheng diao pin yin)
![quanpin](https://github.com/user-attachments/assets/fc652572-63a4-4ea0-9d47-25808a82fb27)

 - 带调拼音  
   dài diào pīn yīn
![pinyin](https://github.com/user-attachments/assets/4259dda2-5422-44c2-89dd-ae79f0087595)

 - 汉语注音符号  
   ㄏㄢˋ ㄩˇ ㄓㄨˋ ㄧㄣˉ ㄈㄨˊ ㄏㄠˋ
![zhuyin](https://github.com/user-attachments/assets/042446cf-3c04-48c1-b324-8b50a14fe453)

 - 国语罗马字  
   gwo yeu luo maa zyh (Gwoyeu Romatzyh)
![guoluo](https://github.com/user-attachments/assets/866482a8-238b-44d3-8f28-cd77cc53e390)


点击Enter键输入汉字编码，在菜单栏中切换编码形式。

<br>

---
# 主题皮肤

本方案提供了多种形式的主题皮肤，配合以多种配色，以满足个性化使用，详见[主题皮肤](https://github.com/arsenali/rime-triple-pinyin-lssp/wiki/主题皮肤)。

<br>

# 键盘操作

>空格(Space)：候选汉字
><br>
>回车(Enter)：上屏码
><br>
>上滑G键：提示码
><br>
>上滑B键：输入码
><br>
><br>
>上滑空格键：切换中英文
><br>
>上滑退格键：清屏（重输）/收起键盘
><br>
>左滑退格键：删音节
><br>
>下滑退格键：Delete
><br>
><br>
>左滑空格键：撤销
><br>
>右滑空格键：重做
><br>
><br>
>下滑反查键：删词
><br>
>下滑帮助键：双手/单手模式
><br>
>下滑问号键：显示/隐藏助记
><br>
><br>
>上滑E键：移动到文首
><br>
>上滑R键：移动到文尾
><br>
>上滑D键：移动到行首
><br>
>上滑F键：移动到行尾
><br>
>上滑向左键：向左移动音节
><br>
>上滑向右键：向右移动音节
><br>
><br>
>左滑Enter键/右滑中英键：Enter
><br>
>左滑逗号键/右滑符号键：全选
><br>
><br>
>上滑Z键：全选
><br>
>上滑X键：剪切
><br>
>上滑C键：复制
><br>
>上滑V键：粘贴
><br>
><br>
>长按V键：打开功能键，例如剪切板和短语等

