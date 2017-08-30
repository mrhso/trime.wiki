# 简易索引  
- 下载及安装
  - 稳定版：[酷安][0.02]，[Google Play][0.00]，[Releases][0.01]  
  - 测试版：目前主要发布在[Rime同文堂][0.03]（480159874）  
- 添加输入方案
  - [简易图解][0]（待更新）  
  - [常用输入方案][0.2]（或至Rime同文堂下载“Brise懒人包”）  
  - [更多开源输入方案][0.3]  
- 学习如何DIY
  - 配置输入法（键盘及各种界面功能），可参考[`trime.yaml`详解][14]。  
  - 配置输入方案，请参阅[Rime说明书][1]。

`附表1: （同文）Rime文件分布、作用及相关教程`  

|文件&文件夹|作用及相关教程|
|------|------|
|:file_folder:`<词典名>.userdb`|<u>用户词典</u>：存储用户输入习惯。|
|:file_folder:`fonts`|<u>自定义字体(可选)</u>：用于改变界面字体。将个性化的字体存放于此文件夹中，再在`trime.yaml`中调用，示例：[更改界面字体][2]|
|:file_folder:`opencc`|<u>简繁转换组件(可选)</u>：简繁转换。用法参考[这里][3]|
|:file_folder:`sync`|<u>同步文件夹</u>：备份方案&词库及相关配置文件，导出的用户词典也存放在此处。详见[同步用户资料][4]。|
|:page_facing_up:`custom_phrase.txt`|<u>自定义短语(可选)</u>：存储少量的固定短语等数据。配置步骤：①[新建短语翻译器][5.1] ②[配置翻译器][5] ③往custom_phrase.txt添加自定义短语 （[样例文件][5.2]）|
|:page_facing_up:`default.yaml`<br>:page_facing_up:`default.custom.yaml`|<u>全局设定及其补丁文件</u>：Rime各个平台通用的**全局参数** (功能键定义、按键捆绑、方案列表、候选条数……)。请参考[定制指南][6]|
|:page_facing_up:`essay.txt`|<u>八股文(可选)</u>：一份词汇表和简陋的语言模型。[这里][7]是八股文的详细说明|
|:page_facing_up:`installation.yaml`|<u>安装信息</u>：保存安装ID用以区分不同来源的备份数据，也可以在此处设定同步位置。详见[同步用户资料][8]|
|:page_facing_up:`<方案标识>.schema.yaml`<br>:page_facing_up:`<方案标识>.custom.yaml `|<u>输入方案定义及其补丁文件</u>：输入方案的**设定**。可参考[详解输入方案][9] 以及 [`schema.yaml`详解][10]|
|:page_facing_up:`<词典名>.dict.yaml`<br>:page_facing_up:`<词典名>.<分词库名>.dict.yaml`|<u>输入方案词典及其分词库</u>：输入方案所使用的**词典**(包含词条、编码、构词码、权重等信息)。详见[码表与词典][11] 以及 [`dict.yaml`详解][12]|
|:page_facing_up:`<方案标识>.prism.bin`<br>:page_facing_up:`<词典名>.table.bin`<br>:page_facing_up:`<词典名>.reverse.bin`|分别为<u>Rime棱镜</u>、<u>Rime固态词典</u>和<u>Rime反查词典</u>。是编译输入方案所生成的二进制文件。⚠️注意：不要把电脑上的`bin`文件拷贝到手机上用，不能兼容！请让手机自己部署生成`bin`文件。|
|:page_facing_up:`symbols.yaml`|<u>扩充的特殊符号</u>：提供了比`default.yaml`更为丰富的特殊符号，[用法说明][13]。|
|:page_facing_up:`trime.yaml`<br>:page_facing_up:`trime.custom.yaml`|<u>同文平台设定及其补丁文件</u>：定义键盘**配色、布局、样式等**。可参考[`trime.yaml`详解][14]|
|:page_facing_up:`user.yaml`|<u>用户状态信息</u>：用来保存当前所使用的方案ID，以及各种开关的状态。|
|　　　　　　　　　　　　　　　　　|  |

[0.00]:https://play.google.com/store/apps/details?id=com.osfans.trime
[0.01]:https://github.com/osfans/trime/releases  
[0.02]:https://www.coolapk.com/apk/com.osfans.trime
[0.03]:http://shang.qq.com/wpa/qunwpa?idkey=e31ecec8f92699597d9154f890841b3e477f5185902f10400e7c9e670a11202f
[0]:http://imgsrc.baidu.com/forum/pic/item/e66c81ec08fa513d9ea5850b3b6d55fbb3fbd938.jpg
[0.1]:https://github.com/rime/brise
[0.2]:https://github.com/rime/brise/blob/master/README.md#phonetic-based-input-methods
[0.3]:https://github.com/osfans/rime-tool
[1]:https://github.com/rime/home/wiki/UserGuide
[2]:https://github.com/osfans/trime/wiki/trime.yaml詳解#示例更改界面字體
[3]:https://github.com/rime/home/wiki/CustomizationGuide/0dd06383528e7794013815c1b12c32ec8647ef56#%E4%B8%80%E4%BE%8B%E5%AE%9A%E8%A3%BD%E7%B0%A1%E5%8C%96%E5%AD%97%E8%BC%B8%E5%87%BA
[4]:https://github.com/rime/home/wiki/UserGuide#同步用戶資料
[5]:https://github.com/rime/rime-luna-pinyin/blob/master/luna_pinyin.schema.yaml#L81-L87
[5.1]:https://github.com/rime/rime-luna-pinyin/blob/master/luna_pinyin.schema.yaml#L49
[5.2]:https://gist.github.com/lotem/5440677
[6]:https://github.com/rime/home/wiki/CustomizationGuide#定製指南
[7]:https://github.com/rime/home/wiki/RimeWithSchemata#八股文
[8]:https://github.com/rime/home/wiki/UserGuide#同步用戶資料
[9]:https://github.com/rime/home/wiki/RimeWithSchemata#詳解輸入方案
[10]:https://github.com/LEOYoon-Tsaw/Rime_collections/blob/master/Rime_description.md#schemayaml-詳解
[11]:https://github.com/rime/home/wiki/RimeWithSchemata#碼表與詞典
[12]:https://github.com/LEOYoon-Tsaw/Rime_collections/blob/master/Rime_description.md#dictyaml-詳解
[13]:https://github.com/rime/rime-prelude/blob/master/symbols.yaml#L4-L7
[14]:https://github.com/osfans/trime/wiki/trime.yaml詳解