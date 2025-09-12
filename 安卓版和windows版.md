首先安装中文输入法（可在本方案QQ群150478288或中文输入法QQ群938020953下载），然后下载“李氏三拼”补丁包，下载后选择用“中文输入法”打开，点击导入，部署，选择三拼方案和三拼专用主题，即可使用。

为避免文件冲突，补丁包不包括以下文件夹及文件：
opencc
default.yaml
essay.txt
symbols.yaml
以上文件夹及文件已在中文输入法和小狼毫中内置，如果缺失请自行导入。

本方案所依赖的terra_pinyin、luna_pinyin、stroke等方案文件和词库在windows平台小狼毫输入法中均已内置，无需再复制到小狼毫用户文件夹中。

中文输入法默认可记住上屏码形式，无需另外设置，小狼毫中若要记住上屏码形式需要进行以下操作：

在Rime用户文件夹下的default.custom.yaml文件的patch段下面添加以下内容：
```shell
  switcher/save_options/+:
    - lssp_quanpin
    - lssp_ddpy
    - lssp_zhuyin
    - lssp_guoluo
    - lssp_translator
    - lsspaeo_quanpin
    - lsspaeo_ddpy
    - lsspaeo_zhuyin
    - lsspaeo_guoluo
    - lsspaeo_translator
    - bopomofo_quanpin
    - bopomofo_ddpy
    - bopomofo_zhuyin
    - bopomofo_guoluo
    - bopomofo_translator
    - lishi26_quanpin
    - lishi26_ddpy
    - lishi26_zhuyin
    - lishi26_guoluo
    - lishi26_translator
```
