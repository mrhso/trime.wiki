# `trime.yaml`详解  
（基于同文V3.01 20170830版修订，初稿更新至fallback_colors，欢迎纠错）  
## 必知必会  
请先阅读[定制指南][0.0]和[trimer小知识][0.1]并理解：  
- 为什么要打补丁？  
- 补丁（patch）的格式？  
  
另外，在修改完yaml配置文档后，需要重新**部署**才能生效。  
  
[0.0]:https://github.com/rime/home/wiki/CustomizationGuide#定製指南
[0.1]:https://github.com/osfans/trime/wiki/trimer小知识(2)---配置文件中的一些yaml语法  
  
## 一、`style`  
配置界面样式及特色功能  
⚠️标记为★的可在图形界面更改（待定）  
### 1. 功能  
  - `auto_caps`: 自动句首大写（`true`:打开;`false`:关闭;`ascii`:仅英文模式句首大写）  
  - `candidate_use_cursor`: 候选焦点高亮（`true`:打开;`false`:关闭）  
  - ★`color_scheme`: 当前配色方案的ID  
  - `comment_on_top`: 编码提示在上方或右侧 （`true`:在上方；`false`:在右侧）  
  - ★`destroy_on_quit`: 离开时清理缓存 （`true`:切换到其它输入法时，退出缓存；`false`:不退出缓存，可以加快下次打开的速度）  
  - ★`display_tray_icon`: 状态栏图标（`true`:在手机顶部的状态栏中显示同文输入法图标；`false`:不显示）  
  - `horizontal`： 水平模式（`true`：上下左右方向键适配横排候选；`false`：方向键适配竖排候选）  
  - ★`inline_preedit`: 嵌入模式（`preview`:将首位候选嵌入文本框；`composition`:将编码区嵌入到文本框；`input`:将输入码嵌入文本框；`none`:不嵌入）  
  - ★`key_sound`: 按键声音 （`true`: 打开；`false`: 关闭）  
  - ★`key_sound_volume`: 按键音量
  - ★`key_vibrate`: 按键震动 （`true`: 打开；`false`: 关闭）  
  - ★`key_vibrate_duration`: 按键震动时长（=强度），单位：毫秒（>0时震动，否则关闭）  
  - ★`longpress_timeout`: （默认值: `400`，按住按键超过400毫秒即触发`long_click`功能）  
  - `keyboards`: 键盘配置（指定默认键盘布局和其它被引用的副键盘）  
  - `proximity_correction`: 将按键之间的空白区域分配给相邻的按键，避免空按（`true`:打开；`false`:关闭）  
  - ★`repeat_interval`: 按键重复速度（空格键、退格键等自动重复间隔：50毫秒即1秒20次）  
  - `reset_ascii_mode`: 不同进程中显示键盘时重置为中文状态（`true`:重置为中文；`false`:记忆中英状态）  
  - ★`show_preview`: 按键气泡（`true`: 显示；`false`: 不显示）  
  - ★`show_window`: 显示悬浮窗口（`true`: 显示；`false`: 不显示）  
  - ★`soft_cursor`: 编码区软光标（`true`: 显示；`false`: 不显示）  
  - ★`speak_commit`: 朗读上屏文本（`true`: 朗读上屏的文本；`false`: 不朗读）  
  - ★`speak_key`: 朗读按键（`true`: 朗读按下的按键名；`false`: 不朗读）  
  - `latin_locale`: 在英文状态（ascii_mode）下，朗读按键时所用的语言。  
  - `locale`: 在中文状态下，朗读上屏文本和按键时所用的语言。  
    ⚠️朗读功能需要手机的TTS引擎支持。`latin_local`和`local`可以设置的语言也取决于TTS引擎（可以使用系统默认的引擎，也可以安装讯飞语记等第三方引擎。常见的语言有这些：`zh_TW`, `zh_CN`, `zh_HK`, `en_US`, `ja_JP`, `ko_KR`,……）  
  - `speech_opencc_config`: 语音输入简繁转换（`s2t.json`: 将语音识别的结果转换成繁体再上屏）  
    需要配合OpenCC组件来使用。转换的选项有：  
    - `s2t.json`    #简体→繁体  
    - `t2s.json`    #繁体→简体  
    - `s2hk.json`    #简体→香港繁体  
    - `hk2s.json`    #香港繁体→简体  
    - `s2tw.json`    #简体→台湾繁体  
    - `s2twp.json`    #简体→台湾繁体，并转换常用词汇（网络→網路）  
    - `tw2s.json`    #台湾繁体→简体  
    - `tw2sp.json`    #台湾繁体→简体，并转换常用词汇（作業系統→操作系统）  
    - `t2hk.json`    #OpenCC标准繁体→香港繁体  
    - `t2tw.json`    #OpenCC标准繁体→台湾繁体  
    - 如果不需要转换，想让语音引擎按原样输出，那就随便设一个无关的字符串，比如`none`  
  
   ⚠️同文输入法的语音输入依赖的是手机的「语音识别服务」，而且必须安装「讯飞语记」或者「讯飞语音+」才能使用。  

#### 示例：开启英文模式句首自动大写  
```yaml  
# trime.custom.yaml  
patch:  
  "style/auto_caps": ascii  
```  
  
### 2. 字体  
<img src="http://imgsrc.baidu.com/forum/pic/item/8a198e51f3deb48f5b268967f71f3a292cf5781b.jpg" alt="字体分布图" width="600" height="626">  
  
  - `candidate_font`: 候选字体  
  - `comment_font`: 候选注释字体  
  - `hanb_font`: 后备字体。用于补充候选字体（`candidate_font`）。  
    ⚠️Unicode Ext-B~Ext-F的字符通常都会显示成方框或空白，要想正常显示这些字符，可以设置`hanb_font`（推荐[花园明朝](https://zh.osdn.net/projects/hanazono-font/releases/)B：HanaMinB.ttf）。或者直接在系统中设置fallback字体（需要root）。  
  - `key_font`: 按键字体（click）  
  - `label_font`: 悬浮窗候选项序号字体  
  - `latin_font`: 候选及候选注释拉丁字体（暂时对悬浮窗候选无效）  
    ⚠️当`latin_font`生效时，非中文字符就不再由`comment_font`和`candidate_font`控制  
  - `preview_font`: 按键气泡字体  
  - `symbol_font`: 符号字体（long_click和hint）    
  - `text_font`: 编码字体  

### 3. 尺寸  
  - `candidate_padding`: 候选项内边距（影响候选项的间距）  
  - `candidate_spacing`: 候选分割线宽度  
  - `candidate_text_size`: 候选字大小  
  - `candidate_view_height`: 候选区高度  
  - `comment_height`: 候选注释区高度  
  - `comment_text_size`: 候选注释大小  
  - `key_text_size`: 按键文本大小（click）  
  - `key_long_text_size`: 按键长文本大小（字数≧2）  
  - `label_text_size`: 悬浮窗候选项序号大小  
  - `key_height`: 键高*  
  - `key_width`: 键宽*，占屏幕宽的百分比  
    ⚠️如果没有在`preset_keyboards`的按键布局中设置`height`与`width`，此处设置的`key_height`与`key_width`才会生效。  
  - `preview_height`: 按键气泡高度  
  - `preview_offset`: 按键气泡纵向偏移（默认值`-12`，向下偏移为正，向上偏移为负）  
  - `preview_text_size`: 按键气泡字体大小  
  - `round_corner`: 按键圆角半径（同时也会使候选栏的高亮候选边框产生圆角）  
  - `shadow_radius`: 键盘字体阴影大小（数值不宜过大，可能会造成卡顿）  
  - `symbol_text_size`: 符号大小（long_click和hint）  
  - `text_size`: 编码大小  
  - `horizontal_gap`: 键水平间距  
  - `vertical_gap`: 键盘行距  
    ⚠️若关闭了`proximity_correction`，过大的`horizontal_gap`与`vertical_gap`会引起空按漏按  
  - `vertical_correction`: 触摸位置校正（竖直方向）。  
    ⚠️为了提升打字手感，可将按键的实际触摸位置相对其显示位置上下偏移一点点（默认值`-10`，上偏为正，下偏为负，为`0`则不偏移）。  
  
#### 示例：更改界面字体  
  ①在rime文件夹内新建fonts文件夹  
    ⚠️fonts文件夹建在共享文件夹与用户文件夹皆可（若共享文件夹存在fonts，则字体放在用户文件夹内无效）  
  ②将字体文件复制到fonts文件夹  
    　本例用到了两个字体文件：  
      　　:page_facing_up: gunplay.ttf  
      　　:page_facing_up: 方正行楷简体.ttf  
  ③配置字体参数:  
  
```yaml  
# trime.custom.yaml  
patch:  
  "style/candidate_font": 方正行楷简体.ttf #候选字体  
  "style/key_font": 方正行楷简体.ttf  #按键字体  
  "style/text_font": gunplay.ttf  #编码字体  
  "style/comment_font": gunplay.ttf #编码提示字体  
  "style/symbol_font": gunplay.ttf #上档符号字体  
  "style/candidate_text_size": 28  #候选字体大小  
  "style/candidate_view_height": 32 #候选区高度  
  "style/comment_height": 16 #候选注释区高度  
  "style/comment_text_size": 13 #候选注释字体大小  
  "style/key_text_size": 24 #按键字体大小  
  "style/round_corner": 0.0 #按键圆角大小  
  "style/symbol_text_size": 9 #上档符号字体大小  
#  "style/text_height": 24 #编码区高度（新版已经取消此参数）  
  "style/text_size": 18 #编码字体大小  
```  
效果图：  
  <img src="http://imgsrc.baidu.com/forum/pic/item/db4c0fdda3cc7cd933b21c603e01213fba0e91cb.jpg" alt="更换字体效果图" width="600" height="572">  
  
### 4.悬浮窗口  
  - `layout`: 悬浮窗口设置  
    - `position`: 悬浮窗位置：left|right|left_up|right_up|fixed|bottom_left|bottom_right|top_left|top_right（left、right需要>=Android5.0）  
    - `min_length`: 悬浮窗最小词长（候选词长大于等于`min_length`才会进入悬浮窗）  
    - `max_length`: 连续排列的多个候选项总字数（包括候选项注释）超过`max_length`时，把超出的候选项移到下一行显示（单个候选项若超长 或者`max_length`数值过大，则由`max_width`决定是否换行）    
    - `sticky_lines`: 固顶行数（不与其它候选同排，单独一行显示的候选项个数）  
    - `max_entries`: 最大词条数（允许进入悬浮窗的最大词条数） 
    - `all_phrases`: 所有满足`min_length`的词条都显示在悬浮窗（对于table translator，有可能会打乱候选项的显示顺序）  
    - `border`: 边框宽度（增大边框则向内加粗）  
    - `max_width`: 窗口最大宽度（候选超长则自动换行）  
    - `min_width`: 最小宽度（悬浮窗的初始宽度）  
    - `margin_x`: 水平边距（左右留白大小）  
    - `margin_y`: 竖直边距（上下留白大小）   
    - `line_spacing`: 候选词的行间距（px）  
    - `line_spacing_multiplier`: 候选词的行间距倍数  
    - `spacing`: 悬浮窗与预编辑或键盘边缘的距离（上移为正，下移为负）  
    - `round_corner`: 窗口圆角  
    - `alpha`: 悬浮窗透明度*（0x00~0xff。0x00为全透明）  
    - `background`:  悬浮窗背景*（颜色或图片二选一。比如颜色：0xFFD3FF83；图片：xxx.jpg。⚠️图片格式jpg与png皆可，相应的图片需放置在用户文件夹的backgrounds目录下，放在共享文件夹无效）  
      ⚠️ 当`background`设为颜色值时，`alpha`与`background`的透明度是叠加的
    - `elevation`: 悬浮窗阴影（>=Android5.0）  
    - `movable`: 是否可移动窗口，或仅移动一次 true|false|once  
  - `window`: #悬浮窗口组件  
    - `- {start: "", move: 'ㄓ ', end: ""}`: 窗口移动图标。当`movable`设为可移动时，拖动这个图标即可调整悬浮窗的位置。`move`可改为任意符号，`start` `end`为左右修饰符号，若不需要修饰可简化为`{move: 'ㄓ '}`。  
    - `- {start: "", composition: "%s", end: "", letter_spacing: 0}`: 这个组件用来显示输入的编码。`composition`若去掉则不显示编码区。`letter_spacing`为字符间距，需要>=Android5.0。
    - `- {start: "\n", label: "%s.", candidate: "%s", comment: " %s", end: "", sep: " "}`: 这个组件用来显示候选项。`start: "\n"`表示这个组件另起一行，`label`候选项序号，`candidate`候选项，`comment`候选项注释，`sep`候选项分隔符。（除`candidate`外，其它都是可选的。比如删掉`label`则不显示候选项序号）  
  ⚠另外还可以在悬浮窗内放置普通按键，比如地球拼音的声调键：  
    - `- {start: "\n", click: ";", label: " ˉ ", align: center, end: "   "}`: 阴平 #`click: ";"` `label: " ˉ "`作用与键盘按键相同。`align`对齐方式，left左对齐|right右对齐|center居中，默认为左对齐可省略不写（align每行组件只需写一个，也可用于上面的编码与候选）  
    - `- {click: "/", label: " ˊ ", end: "   "}`: 阳平 #`end: "   "`的作用是在按键间形成间隙  
    - `- {click: ",", label: " ˇ ", end: " "}`:上声  
    - `- {click: "\\", label: " ˋ "}`: 去声  
    
### 5. 其它  
备用参数，暂无功能  
  - `background_dim_amount`  
  - `max_height`  
  - `min_height`  
  
## 二、`preset_color_schemes`  
预置的配色方案  

### 颜色值：  
同文支持以下几种写法：  

  - 0xaarrggbb
  - "#aarrggbb"  （引号不能省略，否则会与注释冲突）  
  - 0xrrggbb  （省略了aa，表示完全不透明）
  - "#rrggbb"  （同上）
  - 0xaa  
  - red、green、blue……
  
  其中aa透明度，rr红，gg绿， bb蓝，都是十六进制数值，取值范围00~ff  
  
### 配色方案  

  - `default`: 配色方案ID，不可重复（不支持中文ID，请使用英文字母和下划线）
    - `name`: 配色方案名称  
    - `author`: 作者信息  

      \#悬浮窗口  
    - `border_color`: 悬浮窗边框  
    - `label_color`: 悬浮窗候选项序号  
      ⚠ 悬浮窗高亮候选项序号与`hilited_candidate_text_color`相同  
      
    - `hilited_text_color`: 高亮编码（一般是位于光标插入点左边的编码）  
    - `text_color`: 编码（位于光标插入点右边的编码，或者是拼音类方案中无法正常解析的空码,比如全拼时输入hau，u就属于这种）  
    
    - `hilited_back_color`: 高亮编码背景  
      ⚠ 非高亮的编码背景与`back_color`相同  
      
    - `text_back_color`: 编码区背景*（编码四周的空白区域，也是悬浮窗的主背景）  
      ⚠ 仅当`style/layout/background`设置失效时才会起作用（当`background`生效时，`text_back_color`就会失效）这两个参数似乎可以合并？？  
      
      \#候选项  
    - `back_color`: 候选区背景*  
    - `hilited_candidate_back_color`: 高亮候选背景（候选项被选中时） 
     
    - `candidate_separator_color`: 候选分割线  
    
    - `candidate_text_color`: 候选文本（包括悬浮窗候选，下同）  
    - `hilited_candidate_text_color`: 高亮候选文本  
    - `comment_text_color`: 候选项注释  
    - `hilited_comment_text_color`: 高亮候选项注释  

      \#键盘  
    - ☺`key_back_color`: 按键背景  
    - ☺`hilited_key_back_color`: 高亮按键背景（按下按键时）  
    - `key_text_color`: 按键文本（click）  
    - `hilited_key_text_color`: 高亮按键文本  
    - `key_symbol_color`: 按键符号（long_click和hint）  
    - `hilited_key_symbol_color`: 高亮按键符号  
    - `preview_back_color`: 按键气泡背景  
    - `preview_text_color`: 按键气泡文本  
    - ☺`keyboard_back_color`: 键盘背景  
    - `key_border_color`: 按键边框*(暂无)  

      \#功能键  
    - ☺`off_key_back_color`: 功能键（functional: true）背景  
    - `off_key_text_color`: 功能键文本  
    - ☺`hilited_off_key_back_color`: 功能键高亮背景（按下时）  
    - `hilited_off_key_text_color`: 功能键高亮文本  
    ⚠ 在没有特别指定的时候，功能键的long_click和hint颜色与普通按键一样  
      
    - `on_key_back_color`: shift键锁定时背景  
    - `on_key_text_color`: shift键锁定时文本  
    - `hilited_on_key_back_color`: shift键锁定时的高亮背景（按下时）  
    - `hilited_on_key_text_color`: shift键锁定时的高亮文本  
      ⚠ shift键锁定时的这四种颜色不会因为`functional: false`而失效  
      
    - `shadow_color`: 阴影*(暂无?)  

    ⚠ 以上标记为☺的都可以使用图片作背景。直接将颜色值改成图片名，再把相应的图片放在用户文件夹的backgrounds目录下即可（与悬浮窗背景图做法相同）。  
      还有更复杂的，可以在键盘布局中为某个按键设置单独的背景图。  

    关于配色，还有许多个性化的用法，可以参考网友制作的主题……  
    
## 三、`fallback_colors`  
  后备颜色：当预置的配色方案没有定义足够多的颜色时，从这里推导出其它颜色。  
  有了`fallback_colors`，一个配色方案最少只需要`back_color`和`text_color`就可以了。这使得配色方案的制作变得非常简单。  
  
#### 示例：快速做出一个配色方案  

```yaml  
# trime.custom.yaml  
patch:  
  "preset_color_schemes/xxx":  #配色方案ID
    name: xxx极简          #配色名称
    back_color: 0xeef1e7  #背景
    text_color: 0x000000  #文字
```  
这就是一个完整可用的配色方案。  
效果是这样：  
  <img src="http://imgsrc.baidu.com/forum/pic/item/da8dfcc451da81cb2778ab745566d0160b2431cb.jpg" alt="极简配色" width="600" height="572">  

这样看上去还太简陋了，我们可以稍加修饰：  
```yaml  
# trime.custom.yaml  
patch:  
  "preset_color_schemes/xxx":  #配色方案ID
    name: xxx极简          #配色名称
    back_color: 0xeef1e7  #背景
    text_color: 0x000000  #文字
    key_back_color: 0xdeedb1   #按键背景
    hilited_candidate_back_color: 0xd4ed89  #候选高亮背景
```  
改进效果图：  
  <img src="http://imgsrc.baidu.com/forum/pic/item/a3dca694a4c27d1ec5b8137d1cd5ad6edfc438cb.jpg" alt="改进效果" width="600" height="572">  

还可以继续改进，根据需要逐渐增加颜色细节，就不至于被过多的参数弄得眼花缭乱。  

##### 常见的问题：  
  - 为什么按上面这样打完补丁，颜色没变化？  
    - 请从配色菜单中选取刚才添加的配色方案「xxx极简」。 
    - 如果`patch`的格式错误，有可能会使补丁失效。（特别要注意patch中的空格）  
  - 为什么选择了自己做的配色方案后，同文输入法就崩溃了？    
    - 配色方案不能没有`back_color`和`name`。  


----------2017年9月3日 更新到这里 ---------------------

## 四、`android_keys`   
这一部分列出了所有已知的按键以及各种可用的条件、功能。目前的主要作用是供我们查阅，在后面定义`preset_keys`和`preset_keyboards`时会用到这些。**不需要对此做修改。**  
### 参数含义：  
`name`: 罗列了已知按键的名称，每个名称都代表一种按键功能。  
  
`when`: 按键功能的各种触发条件  
  - `ascii`: 西文标签（处于英文状态时）  
  - `paging`: 翻页标签（翻页时）  
  - `has_menu`: 菜单标签（出现候选项时——非空码时）  
  - `composing`: 输入状态标签（处于输入过程中）  
  - #`always`: 始终  
  - #`hover`: 滑过  
  - `click`: 单按  
  - `long_click`: 长按  
  - #`double_click`: 双按  
  - `swipe_left`: 左滑  
  - `swipe_right`: 右滑  
  - `swipe_up`: 上滑  
  - `swipe_down`: 下滑  
  ⚠️标注#的暂未实现

`property`: 各种属性  
  - `width`: 宽度  
  - `height`: 高度  
  - `gap`: 间隔  
  - `preview`: 按键提示  
  - `hint`: 提示  
  - `label`: 按键标签  
  - `text`: 文本 （输出文本）
  - `states`: 状态标签  
  - `repeatable`: 连续按键 （长按重复）
  - `functional`: 功能键
  
`action`: 执行的动作  
  - `command`: 执行命令（输出时间等）  
  - `option`: 命令参数  
  - `select`: 选择（键盘布局）  
  - `toggle`: 切换状态  
  - `send`: 发送按键  
  
⚠️示例在后面两节  

## 五、`preset_keys`  
按键预定义。  
  - 主要是对`android_keys/name`里面的按键做细节设置。  
  - 也可以在这里定义全新的按键。  

⚠️默认`trime.yaml`的`preset_keys`里面预置了很多有用的按键（比如语音输入`VOICE_ASSIST`），在定制键盘布局时需要到这里查阅。这些功能一目了然，此处不再赘述。（有少数功能还在完善中，暂时不能使用）

#### 示例：更改按键标签  
以回车键为例。在trime.yaml中，回车键默认是这样定义的：  
```yaml
  Return: {label: Enter, send: Return}  
```
根据yaml格式的规则，也可以这么写：  
```yaml
  Return: 
    label: Enter
    send: Return
```
（这两种写法是等效的。在回厂时，`trime.yaml`会还原成第一种写法，而在部署后，会自动变为第二种写法。）  

由`label: Enter`可知：回车键默认显示的标签是`Enter`。
如果要把回车键显示成`回车`，打个补丁：  
```yaml
# trime.custom.yaml
patch:
  "preset_keys/Return":
    label: "回车"
    send: Return
```
这样就行了。  

#### 示例：更改空格键的按键提示  
如果输入方案的名字很长，空格键的按键提示也会非常长。可以通过定义空格键的属性来解决这个问题。  
`preview`属性就是用来单独设置按键提示的。  

对于一般的按键：  
  - 如果没有设置`preview`，那么trime会以按键的标签`label`来做按键提示。  
  - 如果也没有设置`label`，那么会以按键所执行的命令及其相关的状态来做按键提示。（对于空格键来说，会使用输入方案的名字）。  

默认的空格键是这样：  
```yaml
  space: {repeatable: true, functional: false, send: space}
```
等效的写法：  
```yaml
  space:
    repeatable: true
    functional: false
    send: space
```
可以看到，没有`preview`，也没有`label`，我们只需要给它添加`preview`属性就可以了。  
打补丁：  
```yaml
# trime.custom.yaml
patch:
  "preset_keys/space":
    repeatable: true
    functional: false
    preview: " "  #把空格键的按键提示设为空格
    send: space
```

#### 示例：一键输出「日期+时间」  
  
在`preset_keys`中已经预定义了两个按键，`Data`用来输出日期，`Time`用来输出时间，这是两个分开的功能，默认是这样写：  
```yaml
  Date: {label`: 日期, send`: function, command`: date, option`: "yyyy-MM-dd"}  
  Time: {label`: 时间, send`: function, command`: date, option`: "HH:mm:ss"}  
```
同样，可以等效地写成这样：  
```yaml
  Date:
    command: date
    label: "日期"
    option: "yyyy-MM-dd"
    send: function
  Time: 
    command: date
    label: "时间"
    option: "HH:mm:ss"
    send: function
```
两个按键怎么能一键输出呢？  
我们新建一个这样的按键：  
```yaml
  date_time:
    command: date
    label: time
    option: "yyyy-MM-dd  HH:mm:ss"
    send: function
```
这个按键的名称是`date_time`，在键盘上显示的标签是`time`，它执行的是`command: date`命令，命令的参数是`option: "yyyy-MM-dd  HH:mm:ss"`。（我们通过`option`参数一次性输出日期和时间）  

我们把新建的按键放到键盘中试试行不行。    
以标准的朙月拼音为例，完整的补丁内容：  
```yaml
# trime.custom.yaml
patch:
# 新增`date_time`键
  "preset_keys/date_time":
    command: date
    label: time
    option: "yyyy-MM-dd  HH:mm:ss"
    send: function
# 把`data_time`键放到预置26键键盘中（朙月拼音默认使用该键盘）
  "preset_keyboards/qwerty":
    ascii_mode: 0
    author: "osfans <waxaca@163.com>"
    height: 55
    keys: [{click: q, long_click: "!", swipe_up: 1}, {click: w, long_click: "@", swipe_up: 2}, {click: e, long_click: "#", swipe_up: 3}, {click: r, long_click: "$", swipe_up: 4}, {click: t, long_click: "%", swipe_up: 5}, {click: y, long_click: "^", swipe_up: 6}, {click: u, long_click: "&", swipe_up: 7}, {click: i, long_click: "*", swipe_up: 8}, {click: o, long_click: "(", swipe_up: 9}, {click: p, long_click: ")", swipe_up: 0}, {width: 5}, {click: a, long_click: select_all, swipe_down: Down, swipe_left: Left, swipe_right: Right, swipe_up: Up}, {click: s, long_click: "~", swipe_down: Page_Down, swipe_left: Home, swipe_right: End, swipe_up: Page_Up}, {click: d, long_click: "-", swipe_down: _}, {click: f, long_click: "+", swipe_down: "="}, {click: g, long_click: "\\", swipe_down: "|"}, {click: h, long_click: "[]", swipe_left: "[", swipe_right: "]"}, {click: j, long_click: "{}", swipe_left: "{", swipe_right: "}"}, {click: k, long_click: ":"}, {click: l, long_click: ";"}, {width: 5}, {click: Shift_L, composing: "'", send_bindings: true, width: 15}, {click: z, long_click: "`"}, {click: x, long_click: cut}, {click: c, long_click: copy}, {click: v, long_click: paste}, {click: b, long_click: date_time, swipe_up: Date}, {click: n, long_click: "\""}, {click: m, long_click: "'"}, {click: BackSpace, width: 15}, {click: Mode_switch, long_click: Menu, width: 15}, {click: Keyboard_symbols, long_click: Keyboard_number}, {click: ",", long_click: "<", paging: Page_Up}, {click: space, width: 30}, {click: ., has_menu: Page_Down, long_click: ">"}, {click: "/", long_click: "?"}, {click: Return, long_click: CommitComment, width: 15}]
    name: "缺省26键"
    width: 10
```
在补丁中，我们添加了`data_time`功能键，又让`b`键`{click: b, long_click: date_time, swipe_up: Date}`在长按时调用我们新建的功能键。  
重新部署后，`b`键的长按标签由原来的`时间`变成了`time`，说明改动已经生效。这时长按`b`键，就可以一键输出`日期+时间`了，大功告成。    

⚠️还有更简单的做法是直接把`Time`的`option:`改为`"yyyy-MM-dd  HH:mm:ss"`。上面的做法虽然慢了点，但可以从中了解按键功能的新建与调用全过程。掌握这个方法，在后面切换新建附属键盘的时候还会用到。  


#### 示例：让按键带上功能键底色    
当按键的`functional`属性为`true`时，就会显示出功能键特有的底色（比如回车键和退格键）。  
假设要让空格键也变为功能键的底色，这样就可以：  
```yaml
# trime.custom.yaml
patch:
  "preset_keys/space":
    repeatable: true  #长按重复
    functional: true  #使用功能键底色
    send: space
```

如果要让整排数字键都变为功能键的底色呢？可以这样：  
```yaml
# trime.custom.yaml
patch:
  "preset_keys/1":
    fuctional: true
    send: 1
  "preset_keys/2":
    fuctional: true
    send: 2
    #依此类推……，把34567890也这么定义
    
```  
有一种情况要特别注意，在定义标点符号键时，`send`最好使用标点对应的英文名字（若直接使用标点符号可能会出错）。  
比如逗号和句号可以这样改：  
```yaml
# trime.custom.yaml
patch:
  "preset_keys/,":
    functional: true
    label: ","
    send: comma  #逗号
  "preset_keys/.":
    functional: true
    label: "."
    send: period  #句号
```
⚠️各种符号的英文名字，可以在[`schema.yaml`详解](https://github.com/LEOYoon-Tsaw/Rime_collections/blob/master/Rime_description.md#七其它)的细项配置第七节中查到。  

## 六、`preset_keyboards`  
预置的键盘布局。
### 参数含义：  
`default`   （标明按键布局身份的唯一ID，不可重复）  
  - `name`:   #布局名称  
  - `author`:    #作者  
  - `ascii_mode`:   #键盘的默认状态（`0`：中文；`1`英文）  
  - `width`:   #按键默认宽度（这里指的是本布局的默认宽度，可以在按键里面单独定义某个按键的宽度）  
  - `height`:   #每行的高度  
  - `keys`:   #按键排列顺序  
    ***每对{}括号代表一个按键，按从左到右、从上到下的顺序排列。每行的宽度排满`100`或虽然不足`100`但无法再容纳一个按键时，转到下一行继续排列。**  

### 布局调用：  
`trime.yaml`已经内置了很多种键盘布局，一般常用的输入方案都可以自动匹配到合适的预置键盘。  
⚠️`"style/keyboards"`中默认设置了`.default`，就是用来自动匹配键盘布局的。  

自动匹配的过程是这样的：  
  - 如果输入方案的`schema_id`可以找到对应的布局`ID`，则直接使用这个布局  
    比如仓颉五代的`schema_id`是`cangjie5`，在`trime.yaml`中刚好有`ID`为`cangjie5`的键盘布局，那就直接使用它。  
  - 如果匹配不了`ID`，那根据输入方案的`speller/alphabet`所用的字符，匹配最合适的布局方案  
    比如朙月拼音的`speller/alphabet`是`zyxwvutsrqponmlkjihgfedcba`，恰好使用了26个英文本母。那就自动套用`缺省26键`键盘。  
  - 如果`ID`和`speller/alphabet`都匹配不到，就用默认的`缺省26键`键盘。  

如果自动匹配的布局不理想，还可以手动设置。如下面的示例。
#### 示例：指定朙月拼音使用36键键盘布局  
36键键盘比26键的多了一排数字键，可以快捷输入数字。  
上补丁：  
```yaml
# trime.custom.yaml
patch:
  "preset_keyboards/luna_pinyin/import_preset": qwerty0   #`缺省36键`布局的`ID`是`qwerty0`
```
如是即可。  

再看看，重新*部署*后，补丁融入`trime.yaml`之中，就被自动变为这种格式：  
```yaml
  luna_pinyin:
    import_preset: qwerty0
```
可以把这理解成：新建了一个`ID`是`luna_pinyin`的布局，这个布局引用了`qwerty0`的全部设置。  
这两种是等效的写法。  

⚠️如果这里指定的键盘出错了，就会自动调用`default`键盘。  

### 布局调整：  
键盘布局就像积木一样，是由各种功能组合&排列而成。  

先来看看按键是怎么由一个个功能组合而成的：  

|No.|按键|功能|
|:---:|:---:|---|
|1|`{click: g}`|单击时输出`g`，没有其它功能。|
|2|`{width: 5}`|这是一个空白键，占用一定的宽度，没有实际功能，只用于隔开相邻的按键，形成特殊的效果。|
|3|`{click: space, width: 28}`|单击输出空格，按键加宽（到`28`）。|
|4|`{click: h, long_click: "'"}`|单击输出`h`，长按输出`‘`撇号。|
|5|`{click: e, label: '水', long_click: '+'}`|单击输出`e`，在中文状态时按键标签是`水`，英文时标签恢复成`e`，长按输出`+`。用于仓颉键盘|
|6|`{click: v, long_click: ~, swipe_left: Date, swipe_right: Time}`|单击输出`v`，长按输出`~`，左划输出日期，右划输出时间 。|
|7|`{click: Shift_L, composing: "'", send_bindings: true, width: 15}`|平时单击输出左上档键，在打字过程中变为分词符号`’`。按键加宽到`15`|
|8|`{click: '.', long_click: '>', has_menu: Page_Down}`|平时单击输出句点`.`，长按输出`>`，打字出现候选项时，变为`向下翻页键`。|
|9|`{click: ',', long_click: '<', paging: Page_Up}`|平时输出`,`，长按输出`<`，翻页时变为`向上翻页键`。|
|10|`{click: 0, long_click: ")", has_menu: DeleteCandidate, send_bindings: false}`|单击输出`0`，长按输出`)`，打字出现候选时变为`删词键`。⚠️`send_bindings` （`true`：由前端处理按键；`false`：由librime内核处理按键，使key_binder生效。一般不需要这个选项，只在有特殊需求时使用）|
|11|`{click: "ㅎ" , ascii: g}`|单击时输出符号“ㅎ”，在英文状态下输出`g`|
||　　　　　　　　　　　　　　　　　　　　　　||

我们在`android_keys`和`preset_keys`中提及的触发条件和按键，都可以按这种格式{when: name, when: name, when: name, ……}组合起来，还可以加上一部分的`property`（比如`width`和`label`）。基本上就是这样来做组合了。  

⚠️如果指定的`name`在`android_keys`和`preset_keys`中都找不到，那就以文本的形式直接输出（比如`{click: 你好}`，单击该键时，就直接输出「你好」）。在制作特殊符号键盘时，可能需要这种效果。  

按键造好了，再按一定的顺序排列起来就成了布局。  

#### 示例：给键盘添加删词功能  
对于使用`script_translator`的拼音类输入方案，如果在打错词后，马上按退格键删除已经上屏的错词，可以使错词不被记录到用户词典中。但是如果隔的时间太长，或者使用的是`table_translator`形码方案，那就没办法这样删词了。这时候就需要定制键盘来辅助我们进行删词。  

以朙月拼音为例，先看示意图：  
<img src="http://imgsrc.baidu.com/forum/pic/item/24a0daf2b2119313910f6c0d62380cd790238d26.jpg" alt="添加删除功能" width="620" height="585">  

具体做法请看补丁文档。（只要能在补丁中找出图上的代码，基本就能理解了）  
```yaml
# trime.custom.yaml
patch:
# 1、让朙月拼音使用36键键盘布局
  "preset_keyboards/luna_pinyin/import_preset": qwerty0  
# 2、给36键键盘布局添加删词功能
  "preset_keyboards/qwerty0":
    ascii_mode: 0
    author: "osfans <waxaca@163.com>"
    height: 44
    keys: [{click: 1, long_click: "!"}, {click: 2, long_click: "@"}, {click: 3, long_click: "#"}, {click: 4, long_click: "$"}, {click: 5, long_click: "%"}, {click: 6, long_click: "^"}, {click: 7, long_click: "&"}, {click: 8, long_click: "*", has_menu: Left}, {click: 9, long_click: "(", has_menu: Right}, {click: 0, long_click: ")", has_menu: DeleteCandidate}, {click: q, long_click: _}, {click: w, long_click: "-"}, {click: e, long_click: "+"}, {click: r, long_click: "="}, {click: t, long_click: "|"}, {click: y, long_click: "\\"}, {click: u, long_click: "["}, {click: i, long_click: "]"}, {click: o, long_click: "{"}, {click: p, long_click: "}"}, {width: 5}, {click: a, long_click: select_all}, {click: s, long_click: Home}, {click: d, long_click: End}, {click: f, long_click: Page_Up}, {click: g, long_click: Page_Down}, {click: h, long_click: Left}, {click: j, long_click: Down}, {click: k, long_click: ":"}, {click: l, long_click: ";"}, {width: 5}, {click: Shift_L, composing: "'", send_bindings: true, width: 15}, {click: z, long_click: "`"}, {click: x, long_click: cut}, {click: c, long_click: copy}, {click: v, long_click: paste}, {click: b, long_click: "~"}, {click: n, long_click: "\""}, {click: m, long_click: "'"}, {click: BackSpace, width: 15}, {click: Mode_switch, long_click: Menu, width: 15}, {click: Keyboard_symbols, long_click: Keyboard_number}, {click: ",", long_click: "<", paging: Page_Up}, {click: space, width: 30}, {click: ., has_menu: Page_Down, long_click: ">"}, {click: "/", long_click: "?"}, {click: Return, long_click: CommitComment, width: 15}]
    name: "缺省36键"
    width: 10
```
⚠️与PC版的Rime一样，只能从用户词典中删除词组，若要删除固态词典中的词组，请直接修改``dict.yaml``文档。  

#### 示例：新建一个副键盘  
步骤说明都写在补丁里面了。  
⚠️虽然部署后yaml文档会刷新格式，但我们在编写补丁时可以按自己更容易理解的格式来写。
```yaml  
# trime.custom.yaml
patch:
# 1、新建一个按键布局xkey
  "preset_keyboards/xkey":  #布局ID
    author: "xq"   #作者
    name: "数字+操作键"  #方便自己辨识的名字
    ascii_mode: 1 #默认进入英文状态
    height: 44   #每行高度
    width: 11   #按键默认宽度（取所有按键中用得较多的宽度值，接下来就可以少写一些width了）  
    keys:   #按键排列
      # 第一行
      - {click: "#", long_click: cut}
      - {click: "%", long_click: copy}
      - {click: "@", long_click: paste}
      - {click: "+", width: 13}
      - {click: 7, width: 18}
      - {click: 8, width: 18}
      - {click: 9, width: 18}
      # 第二行
      - {click: Page_Up}
      - {click: Up}
      - {click: Page_Down}
      - {click: "-", width: 13}
      - {click: 4, width: 18}
      - {click: 5, width: 18}
      - {click: 6, width: 18}
      # 第三行
      - {click: Left}
      - {click: Tab}
      - {click: Right}
      - {click: "×", width: 13} 
      - {click: 1, width: 18}
      - {click: 2, width: 18}
      - {click: 3, width: 18}
      # 第四行
      - {click: Home}
      - {click: Down}
      - {click: End}
      - {click: "÷", width: 13} 
      - {click: ",", width: 18}
      - {click: 0, width: 18}
      - {click: BackSpace, width: 18}
      # 第五行
      - {click: Keyboard_default, long_click: Menu, width: 18}
      - {click: "±", width: 14.9} #如果上下的按键没有严格对齐，可以微调宽度
      - {click: "=", width: 13}
      - {click: space, width: 18}
      - {click: ., width: 18}
      - {click: Return, width: 18}

# 2、要在主键盘中调用它，就得新建一个功能键，来开启这个ID为xkey的键盘
  "preset_keys/Keyboard_xkey":   #按键ID
    label: 123    #按键标签
    send: Eisu_toggle  #执行切换键盘命令
    select: xkey   #选择xkey键盘
    
# 3、把这个切换键盘的功能键放到主键盘中（以朙月拼音所用的缺省26键键盘为例）
  "preset_keyboards/qwerty":
    name: "缺省26键"
    ascii_mode: 0
    author: "osfans <waxaca@163.com>"
    height: 55
    width: 10
    keys: [{click: q, long_click: "!", swipe_up: 1}, {click: w, long_click: "@", swipe_up: 2}, {click: e, long_click: "#", swipe_up: 3}, {click: r, long_click: "$", swipe_up: 4}, {click: t, long_click: "%", swipe_up: 5}, {click: y, long_click: "^", swipe_up: 6}, {click: u, long_click: "&", swipe_up: 7}, {click: i, long_click: "*", swipe_up: 8}, {click: o, long_click: "(", swipe_up: 9}, {click: p, long_click: ")", swipe_up: 0}, {width: 5}, {click: a, long_click: select_all, swipe_down: Down, swipe_left: Left, swipe_right: Right, swipe_up: Up}, {click: s, long_click: "~", swipe_down: Page_Down, swipe_left: Home, swipe_right: End, swipe_up: Page_Up}, {click: d, long_click: "-", swipe_down: _}, {click: f, long_click: "+", swipe_down: "="}, {click: g, long_click: "\\", swipe_down: "|"}, {click: h, long_click: "[]", swipe_left: "[", swipe_right: "]"}, {click: j, long_click: "{}", swipe_left: "{", swipe_right: "}"}, {click: k, long_click: ":"}, {click: l, long_click: ";"}, {width: 5}, {click: Shift_L, composing: "'", send_bindings: true, width: 15}, {click: z, long_click: "`"}, {click: x, long_click: cut}, {click: c, long_click: copy}, {click: v, long_click: paste}, {click: b, long_click: Time, swipe_up: Date}, {click: n, long_click: "\""}, {click: m, long_click: "'"}, {click: BackSpace, width: 15}, {click: Mode_switch, long_click: Menu, width: 15}, {click: Keyboard_symbols, long_click: Keyboard_xkey}, {click: ",", long_click: "<", paging: Page_Up}, {click: space, width: 30}, {click: ., has_menu: Page_Down, long_click: ">"}, {click: "/", long_click: "?"}, {click: Return, long_click: CommitComment, width: 15}]
    
# 我们通过长按符号键来开启这个键盘。{click: Keyboard_symbols, long_click: Keyboard_xkey} 

# 4、最后在style/keyboards中声明一下我们要用到xkey这个键盘
  "style/keyboards":
    - .default
    - default
    - number
    - symbols
    - xkey  #style/keyboards不能只写xkey一个，其它用到的键盘要照原样抄过来，不然会出错
```

副键盘就这样做出来了。效果图：  
<img src="http://imgsrc.baidu.com/forum/pic/item/eb61f058ccbf6c8156cb2f46bb3eb13531fa4087.jpg" alt="添加附属键盘" width="620" height="387">    
⚠️如果是新建主键盘，则可以省略步骤2、3、4，因为trime可以根据键盘ID自动调用键盘。

## 常见问题：补丁不生效？  
有几种可能，请逐项排查：  
  - 没有重新**部署**。  
  - 在`trime.custom.yaml`文档中写了多个`patch:`。请删除多余的`patch:`，不管打了多少个补丁，只需要在文档开头写一个`patch:`。
  - 补丁格式错误，使修改无效。请检查补丁文档中空格是否正确，是否误用了\<tab>制表符，括号或引号是否配对，参数名称的大小写是否错误……。请务必理解必知必会中所说的内容。  
  - 没有打补丁，而是直接在`trime.yaml`中做更改。部署时，`trime.custom.yaml`会覆盖`trime.yaml`中的相关内容。如果`trime.custom.yaml`中已经定义了某项参数，再在`trime.yaml`中更改这个参数是无效的。  
  - 误点了「回厂」菜单，使配置文档初始化了。⚠️回厂时请慎重操作，如果误把自己修改过的配置文档初始化了，必须从头开始配置。因此也建议平时定期备份配置文档。  
  - 由于存在多个配色及布局方案，请确认所修改的方案**ID**，不要改到其它方案去了。   

再强调一下，哪怕是一个空格出错了，也有可能会使一大片的补丁失效。对于初学者来说，修改补丁文档时要格外小心。  
如果实在找不出问题所在，也可以复制这里的示例补丁（这里的补丁都已经验证过了），先了解补丁是如何生效的，再回头对比一下自己的补丁错在哪里了。  

最后，因为部署时会把`trime.custom.yaml`的内容合并到`trime.yaml`中，所以如果在调试的过程中删除了`trime.custom.yaml`中的某项设置，为了确保`trime.yaml`中不会残留错误信息，最好将`trime.yaml`回厂。  另外如果安装了新版本的同文输入法，也可以将`trime.yaml`回厂一次，这样就不会错过新功能了（如果您从头到尾都是在`trime.yaml`中做修改，则无法享受到这种便利）。  


仅供参考，欢迎指正。  