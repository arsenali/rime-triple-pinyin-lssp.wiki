Welcome to the rime-triple-pinyin-lssp wiki!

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
# 主题（皮肤）

## 安卓版：

本方案提供了多种形式的主题（皮肤），配合以多种配色，以满足个性化使用，举例：

<div align="normal">
  <img src="https://github.com/user-attachments/assets/8c7effc2-442e-44ca-a561-55d80e99bc27" 
       alt="4x4键盘布局" 
       width="50%"
       style="border: 1px solid #eee; 
              border-radius: 12px;
              box-shadow: 0 4px 12px rgba(0,0,0,0.15);
              margin: 20px 0;">
 <i> <p style="color: #666; font-style: italic; margin-top: 12px;">
    △主题：金墨年华 配色：小鹤 作者：咖啡
  </p></i>
</div>

<div align="normal">
  <img src="https://github.com/user-attachments/assets/6d34196d-8b5c-4d4a-9864-4dfba98e5024" 
       alt="4x4键盘布局" 
       width="50%"
       style="border: 1px solid #eee; 
              border-radius: 12px;
              box-shadow: 0 4px 12px rgba(0,0,0,0.15);
              margin: 20px 0;">
 <i> <p style="color: #666; font-style: italic; margin-top: 12px;">
    △主题：磐石 配色：IOS 作者：青铜
  </p></i>
</div>

<div align="normal">
  <img src="https://github.com/user-attachments/assets/adc64583-c076-4f6e-8dc6-165d471f24f1" 
       alt="4x4键盘布局" 
       width="50%"
       style="border: 1px solid #eee; 
              border-radius: 12px;
              box-shadow: 0 4px 12px rgba(0,0,0,0.15);
              margin: 20px 0;">
 <i> <p style="color: #666; font-style: italic; margin-top: 12px;">
    △主题：光明·黑暗 配色：明图 作者：小先生
  </p></i>
</div>

<div align="normal">
  <img src="https://github.com/user-attachments/assets/1ae119d3-bd28-445d-a8b0-b3852ae8e374" 
       alt="4x4键盘布局" 
       width="50%"
       style="border: 1px solid #eee; 
              border-radius: 12px;
              box-shadow: 0 4px 12px rgba(0,0,0,0.15);
              margin: 20px 0;">
 <i> <p style="color: #666; font-style: italic; margin-top: 12px;">
    △主题：windows xp-机械风 配色：xp机械风 作者：小先生
  </p></i>
</div>

<div align="normal">
  <img src="https://github.com/user-attachments/assets/d62e9a96-e5a7-4d37-bc2f-c0a69d854e95" 
       alt="4x4键盘布局" 
       width="50%"
       style="border: 1px solid #eee; 
              border-radius: 12px;
              box-shadow: 0 4px 12px rgba(0,0,0,0.15);
              margin: 20px 0;">
 <i> <p style="color: #666; font-style: italic; margin-top: 12px;">
    △主题：𝐒𝐢𝐥𝐯𝐞𝐫 𝐁𝐮𝐥𝐥𝐞𝐭 𝟐𝟎𝟐𝟏 𝐄𝐯𝐨𝐥𝐮𝐭𝐢𝐨𝐧 配色：桃之夭夭 作者：酷安@M_Stone
  </p></i>
</div>

<div align="normal">
  <img src="https://github.com/user-attachments/assets/979aeaf2-0700-42b3-87e3-44dd02dda7db" 
       alt="4x4键盘布局" 
       width="50%"
       style="border: 1px solid #eee; 
              border-radius: 12px;
              box-shadow: 0 4px 12px rgba(0,0,0,0.15);
              margin: 20px 0;">
 <i> <p style="color: #666; font-style: italic; margin-top: 12px;">
    △主题：阿米洛-鸳鸯比翼 配色：猛男色 作者：小先生
  </p></i>
</div>

## 苹果版：

苹果版仓输入法为每种布局暂时只提供了一个专用皮肤：

<div align="normal">
  <img src="https://github.com/user-attachments/assets/3e8fd4c6-07fc-44b1-a852-85bfa35c28be" 
       alt="4x4键盘布局" 
       width="50%"
       style="border: 1px solid #eee; 
              border-radius: 12px;
              box-shadow: 0 4px 12px rgba(0,0,0,0.15);
              margin: 20px 0;">
 <i> <p style="color: #666; font-style: italic; margin-top: 12px;">
    △皮肤：李氏三拼4x4键盘a 浅色
  </p></i>
</div>

<div align="normal">
  <img src="https://github.com/user-attachments/assets/09c30cdc-7f67-41ac-8d58-4b04ae5bf4f8" 
       alt="4x4键盘布局" 
       width="50%"
       style="border: 1px solid #eee; 
              border-radius: 12px;
              box-shadow: 0 4px 12px rgba(0,0,0,0.15);
              margin: 20px 0;">
 <i> <p style="color: #666; font-style: italic; margin-top: 12px;">
    △皮肤：李氏三拼4x4键盘a 深色
  </p></i>
</div>


<br>

---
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

