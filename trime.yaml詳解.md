# `trime.yaml`详解  
（基于同文V3.01 20170830版修订，初稿更新至fallback_colors，欢迎纠错）  
## 必知必会  
请先阅读[定制指南][0.0]和[trimer小知识][0.1]并了解：  
- yaml的基本语法  
- 什么时候需要打补丁？  
- 补丁（patch）的格式？  

※同文支持多主题切换，除了默认主题`trime.yaml`，还可以有用户自定义的主题`xxx.trime.yaml`（xxx可以使用中文）。  
  
[0.0]:https://github.com/rime/home/wiki/CustomizationGuide#定製指南  
[0.1]:https://github.com/osfans/trime/wiki/trimer小知识(2)---配置文件中的一些yaml语法  
  
## 一、`style`  
界面样式及特色功能  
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
  - ★`longpress_timeout`: 长按速度（默认值: `400`，按住按键超过400毫秒即触发`long_click`功能）  
  - `keyboards`: 键盘配置（指定默认键盘布局和其它被引用的副键盘）  
  - `proximity_correction`: 将按键之间的空白区域分配给相邻的按键，避免空按（`true`:打开；`false`:关闭）  
  - ★`repeat_interval`: 按键重复速度（空格键、退格键等自动重复间隔：50毫秒即1秒20次）  
  - `reset_ascii_mode`: 不同进程中显示键盘时重置为中文状态（`true`:重置为中文；`false`:记忆中英状态）  
  - ★`show_preview`: 按键气泡（`true`: 显示；`false`: 不显示）  
  - ★`show_window`: 显示悬浮窗口（`true`: 显示；`false`: 不显示）  
  - ★`soft_cursor`: 编码区插入符号「‸」（`true`: 显示；`false`: 不显示）  
  - ★`speak_commit`: 朗读上屏文本（`true`: 朗读上屏的文本；`false`: 不朗读）  
  - ★`speak_key`: 朗读按键（`true`: 朗读按下的按键名；`false`: 不朗读）  
  - `latin_locale`: 在英文状态（ascii_mode）下，朗读按键时所用的语言。  
  - `locale`: 在中文状态下，朗读上屏文本和按键时所用的语言。  
    ※朗读功能需要手机的TTS引擎支持。`latin_local`和`local`可以设置的语言也取决于TTS引擎（可以使用系统默认的引擎，也可以安装讯飞语记等第三方引擎。常见的语言有这些：`zh_TW`, `zh_CN`, `zh_HK`, `en_US`, `ja_JP`, `ko_KR`,……）  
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

#### 示例：在预设26键键盘上添加语音输入键  
```yaml  
# trime.custom.yaml  
patch:
  "preset_keyboards/qwerty/keys/@31/click": VOICE_ASSIST  #将原来的符号键替换为语音键
```
※ 对于默认主题`trime.yaml`，修改的时候需要打补丁。对于自制的主题，一般不需要打补丁。  
  上例若直接修改主题文件，是这样做的：  
  查找按键布局`qwerty`，  
  将按键`{click: Keyboard_symbols, long_click: Keyboard_number}`
  修改成`{click: VOICE_ASSIST, long_click: Keyboard_number}`  
  
### 2. 字体  
<img src="http://imgsrc.baidu.com/forum/pic/item/8a198e51f3deb48f5b268967f71f3a292cf5781b.jpg" alt="字体分布图" width="512" height="534">  
  
  - `text_font`: 编码字体  
  - `label_font`: 悬浮窗候选项序号字体  
  - `candidate_font`: 候选字体  
  - `comment_font`: 候选注释字体  
  - `hanb_font`: 后备字体。用于补充候选字体（`candidate_font`）。  
    ※ 某些特殊符号，或者很多生僻字（比如Unicode Ext-B~Ext-F的字符）在大多数手机上通常都会显示成方框或空白。`hanb_font`可以使这些字符在同文输入法里正常显示（推荐使用[花园明朝](https://zh.osdn.net/projects/hanazono-font/releases/)B字体：HanaMinB.ttf）。您也可以直接在系统中设置fallback字体（全局生效，但需要root）。  
  - `latin_font`: 候选及候选注释拉丁字体（暂时对悬浮窗候选无效）  
    ※ 当`latin_font`生效时，拉丁字符（< 0x2e80）就不再由`comment_font`和`candidate_font`控制  
  - `key_font`: 按键字体（click）  
  - `symbol_font`: 符号字体（long_click和hint）  
  - `preview_font`: 按键气泡字体  
  
### 3. 尺寸  
  - `text_size`: 编码大小  
  - `label_text_size`: 悬浮窗候选项序号大小  
  - `candidate_padding`: 候选项内边距（影响候选项的间距）  
  - `candidate_spacing`: 候选分割线宽度  
  - `candidate_text_size`: 候选字大小  
  - `candidate_view_height`: 候选区高度  
  - `comment_text_size`: 候选注释大小  
  - `comment_height`: 候选注释区高度  
  - `key_height`: 键高*  
  - `key_width`: 键宽*，占屏幕宽的百分比  
    ⚠️当按键布局中的`height`与`width`省略不写时，此处设置的`key_height`与`key_width`才会生效。  
  - `key_text_size`: 按键文本大小（click）  
  - `key_long_text_size`: 按键长文本大小（字数≥2）  
  - `symbol_text_size`: 符号大小（long_click和hint）  
  - `round_corner`: 按键圆角半径（同时也会使候选栏的高亮候选边框产生圆角）  
  - `preview_height`: 按键气泡高度  
  - `preview_offset`: 按键气泡纵向偏移（默认值`-12`，向下偏移为正，向上偏移为负）  
  - `preview_text_size`: 按键气泡字体大小  
  - `shadow_radius`: 键盘字体阴影大小（数值不宜过大，可能会造成卡顿）  
  - `horizontal_gap`: 键水平间距  
  - `vertical_gap`: 键盘行距  
    ⚠️若关闭了`proximity_correction`，过大的`horizontal_gap`与`vertical_gap`会引起空按漏按  
  - `vertical_correction`: 触摸位置校正（竖直方向）。  
    ※ 为了提升打字手感，可将按键的实际触摸位置相对其显示位置上下偏移一点点（默认值`-10`，上偏为正，下偏为负，为`0`则不偏移）。  
  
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
  "style/comment_font": gunplay.ttf #候选注释字体  
  "style/symbol_font": gunplay.ttf #符号字体  
  "style/candidate_text_size": 28  #候选字体大小  
  "style/candidate_view_height": 32 #候选区高度  
  "style/comment_height": 16 #候选注释区高度  
  "style/comment_text_size": 13 #候选注释字体大小  
  "style/key_text_size": 24 #按键字体大小  
  "style/round_corner": 0.0 #按键圆角大小  
  "style/symbol_text_size": 9 #符号字体大小  
#  "style/text_height": 24 #编码区高度（新版已经取消此参数）  
  "style/text_size": 18 #编码字体大小  
```  
效果图：  
  <img src="http://imgsrc.baidu.com/forum/pic/item/db4c0fdda3cc7cd933b21c603e01213fba0e91cb.jpg" alt="更换字体效果图" width="512" height="488">  

#### 示例：局部尺寸微调  
  `style`里的尺寸是全局生效的。实际上我们也可以对某些局部的尺寸做微调。  
  可以在键盘布局里微调的尺寸：  
  • `horizontal_gap`: 键水平间距  
  • `vertical_gap`: 键盘行距  
  • `round_corner`: 按键圆角（对整个键盘生效）  
  
  可以在按键里微调的尺寸：  
  • `key_text_size`: 按键文本（对长标签也生效，不区分按键文本的长短）  
  • `symbol_text_size`: 符号（long_click和hint）  
  • `round_corner`: 按键圆角（对单个按键生效）  

  例1：调整预设26键键盘布局的水平间距和圆角  
```yaml  
# trime.custom.yaml  
patch:
  "preset_keyboards/qwerty/horizontal_gap": 0  #水平间距改为0
  "preset_keyboards/qwerty/round_corner": 0    #按键圆角改为0
  #以上更改仅对布局ID为qwerty的26键键盘生效
```

  例2：单独修改预设26键键盘布局中的空格键  
```yaml
# trime.custom.yaml  
patch:
  "preset_keyboards/qwerty/keys/@33/key_text_size": 12  #空格键字体改小
  "preset_keyboards/qwerty/keys/@33/round_corner": 32  #圆角增大
```
  ※上例若直接修改主题文件，是这样写的：  
  `{click: space, key_text_size: 12, round_corner: 32, width: 30}`  

### 4.悬浮窗口  
  - `layout`: 悬浮窗口设置  
    - `position`: 悬浮窗位置
      - `left`|`right`|`left_up`|`right_up` 这几种都可以让悬浮窗口动态跟随光标（需要≥Android5.0）  
      - `fixed`|`bottom_left`|`bottom_right`|`top_left`|`top_right` 这几种是固定在屏幕的边角上  
    - `min_length`: 悬浮窗最小词长（候选词长大于等于`min_length`才会进入悬浮窗）  
    - `max_length`: 连续排列的多个候选项总字数（包括候选项注释）超过`max_length`时，把超出的候选项移到下一行显示（单个候选项若超长，或者`max_length`数值过大，则由`max_width`决定是否换行）  
    - `sticky_lines`: 固顶行数（不与其它候选同排，单独一行显示的候选项个数）  
    - `max_entries`: 最大词条数（允许进入悬浮窗的最大词条数）  
    - `all_phrases`: 显示所有长词。所有满足`min_length`的词条都显示在悬浮窗（一般只用于table translator，有可能会改变候选项的显示顺序）  
    - `border`: 边框宽度（增大边框则向内加粗）  
    - `max_width`: 窗口最大宽度（候选超长则自动换行）  
    - `min_width`: 最小宽度（悬浮窗的初始宽度）  
    - `margin_x`: 水平边距（左右留白大小）  
    - `margin_y`: 竖直边距（上下留白大小）  
    - `line_spacing`: 候选词的行间距（px）  
    - `line_spacing_multiplier`: 候选词的行间距倍数  
    - `spacing`: 悬浮窗位置上下偏移量（一般上移为正，下移为负，但当`position`设为top_xxx时，方向是相反的）  
    - `round_corner`: 窗口圆角  
    - `alpha`: 悬浮窗透明度*（0x00~0xff。0x00为全透明）  
    - `background`:  悬浮窗背景*（颜色或图片二选一。比如颜色：0xFFD3FF83；图片：xxx.jpg。图片格式jpg与png皆可，相应的图片需放置在用户文件夹的backgrounds目录下，放在共享文件夹无效）  
      ※ 当`background`设为颜色值时，`alpha`与`background`的透明度是叠加的  
    - `elevation`: 悬浮窗阴影（≥Android5.0）  
    - `movable`: 是否可移动窗口，或仅移动一次 true|false|once  
  - `window`: #悬浮窗口组件  
    - `- {start: "", move: 'ㄓ ', end: ""}`  
      #窗口移动图标。当`movable`设为可移动时，拖动这个图标即可调整悬浮窗的位置。`move`可改为任意符号，`start` `end`为左右修饰符号，若不需要修饰可简化为`{move: 'ㄓ '}`。  
    - `- {start: "", composition: "%s", end: "", letter_spacing: 0}`  
      #这个组件用来显示输入的编码。`composition`若去掉则不显示编码区。`letter_spacing`为字符间距，需要≥Android5.0。  
    - `- {start: "\n", label: "%s.", candidate: "%s", comment: " %s", end: "", sep: " "}`  
      #这个组件用来显示候选项。`start: "\n"`表示这个组件另起一行，`label`候选项序号，`candidate`候选项，`comment`候选项注释，`sep`候选项分隔符。（除`candidate`外，其它都是可选的。比如删掉`label`则不显示候选项序号）  
    - #~~~~~~~~  
  ※ 另外还可以在悬浮窗内放置普通按键，比如地球拼音的声调键：  
    - `- {start: "\n", click: ";", label: " ˉ ", align: center, end: "   "}`  
        #`click: ";"` `label: " ˉ "`作用与键盘按键相同。`align`对齐方式，left左对齐|right右对齐|center居中，默认为左对齐可省略不写（align每行组件只需写一个，也可用于上面的编码与候选）  
    - `- {click: "/", label: " ˊ ", end: "   "}`  
        #`end: "   "`的作用是在按键间形成间隙  
    - `- {click: ",", label: " ˇ ", end: " "}`  
    - `- {click: "\\", label: " ˋ "}`  
  
### 5. 其它  
备用参数，暂无功能  
  - `background_dim_amount`  
  - `max_height`  
  - `min_height`  

## 二、`fallback_colors`  
  后备颜色：配色方案中未定义的颜色，自动从这里推导。  
  
  `candidate_text_color`: `text_color`  
  `comment_text_color`: `candidate_text_color`  
  `border_color`: `back_color`  
  `candidate_separator_color`: `border_color`  
  `hilited_text_color`: `text_color`  
  `hilited_back_color`: `back_color`  
  `hilited_candidate_text_color`: `hilited_text_color`  
  `hilited_candidate_back_color`: `hilited_back_color`  
  `hilited_comment_text_color`: `comment_text_color`  
  `text_back_color`: `back_color`  
  `hilited_key_back_color`: `hilited_candidate_back_color`  
  `hilited_key_text_color`: `hilited_candidate_text_color`  
  `hilited_key_symbol_color`: `hilited_comment_text_color`  
  `hilited_off_key_back_color`: `hilited_key_back_color`  
  `hilited_on_key_back_color`: `hilited_key_back_color`  
  `hilited_off_key_text_color`: `hilited_key_text_color`  
  `hilited_on_key_text_color`: `hilited_key_text_color`  
  `key_back_color`: `back_color`  
  `key_border_color`: `border_color`  
  `key_text_color`: `candidate_text_color`  
  `key_symbol_color`: `comment_text_color`  
  `keyboard_back_color`: `border_color`  
  `label_color`: `candidate_text_color`  
  `off_key_back_color`: `key_back_color`  
  `off_key_text_color`: `key_text_color`  
  `on_key_back_color`: `hilited_key_back_color`  
  `on_key_text_color`: `hilited_key_text_color`  
  `preview_back_color`: `key_back_color`  
  `preview_text_color`: `key_text_color`  
  `shadow_color`: `border_color`  
  
## 三、`preset_color_schemes`  
预置的配色方案  
### 颜色值  
同文支持以下几种写法：  
  
  - `0xaarrggbb`  
  - `"#aarrggbb"`  （引号不能省略，否则会与注释冲突）  
  - `0xrrggbb`  （省略了aa，表示完全不透明）  
  - `"#rrggbb"`  （同上）  
  - `0xaa`  
  - `red`、`green`、`blue`……  
  
  其中aa透明度，rr红，gg绿， bb蓝，都是十六进制数值，取值范围00~ff。  
  
### 配色方案  
  - `default`: 配色方案ID，不可重复（不支持中文ID，请使用英文字母和下划线）  
    - `name`: 配色方案名称  
    - `author`: 作者信息  
      ▼悬浮窗口  
    - `border_color`: 悬浮窗边框  
    - `label_color`: 悬浮窗候选项序号  
      ※ 悬浮窗高亮候选项序号与`hilited_candidate_text_color`相同  
    - `hilited_text_color`: 高亮编码（一般是位于光标插入点左边的编码）  
    - `text_color`: 编码（位于光标插入点右边的编码，或者是拼音类方案中无法正常解析的空码，比如全拼时输入hau，u就属于这种）  
    - `hilited_back_color`: 高亮编码背景  
      ※ 非高亮的编码背景与`back_color`相同  
    - `text_back_color`: 编码区背景*（编码四周的空白区域，也是悬浮窗的主背景）  
      ※ 仅当`style/layout/background`设置失效时才会起作用（当`background`生效时，`text_back_color`就会失效）  
      ▼候选项  
    - `back_color`: 候选区背景*  
    - `hilited_candidate_back_color`: 高亮候选背景（候选项被选中时）  
    - `candidate_separator_color`: 候选分割线  
    - `candidate_text_color`: 候选文本（包括悬浮窗候选，下同）  
    - `hilited_candidate_text_color`: 高亮候选文本  
    - `comment_text_color`: 候选项注释  
    - `hilited_comment_text_color`: 高亮候选项注释  
      ▼键盘  
    - ☆`key_back_color`: 按键背景  
    - ☆`hilited_key_back_color`: 高亮按键背景（按下按键时）  
    - `key_text_color`: 按键文本（click）  
    - `hilited_key_text_color`: 高亮按键文本  
    - `key_symbol_color`: 按键符号（long_click和hint）  
    - `hilited_key_symbol_color`: 高亮按键符号  
    - `preview_back_color`: 按键气泡背景  
    - `preview_text_color`: 按键气泡文本  
    - ☆`keyboard_back_color`: 键盘背景  
    - `key_border_color`: 按键边框*(暂无)  
      ▼功能键（functional: true）  
    - ☆`off_key_back_color`: 功能键背景  
    - ☆`hilited_off_key_back_color`: 功能键高亮背景（按下时）  
    - `off_key_text_color`: 功能键文本  
    - `hilited_off_key_text_color`: 功能键高亮文本  
      ※ 在没有特别指定的时候，功能键的long_click和hint颜色与普通按键一样  
    - ☆`on_key_back_color`: shift键锁定时背景  
    - ☆`hilited_on_key_back_color`: shift键锁定时的高亮背景（按下时）  
    - `on_key_text_color`: shift键锁定时文本  
    - `hilited_on_key_text_color`: shift键锁定时的高亮文本  
      ※ shift键锁定时的这四种颜色不会因为`functional: false`而失效  
    - `shadow_color`: 阴影*(暂无?)  
  
    ※ 以上标记为☆的都可以使用图片作背景（与悬浮窗背景图做法相同）。  

  
#### 示例：制作一个配色方案  
  有了`fallback_colors`，最少只需要`back_color`和`text_color`就可以做出一个配色方案。  
  
```yaml  
# trime.custom.yaml  
patch:  
  "preset_color_schemes/xxx":  #配色方案ID  
    name: xxx极简          #配色名称  
    back_color: 0xEEF1E7  #背景  
    text_color: 0x000000  #文字  
```  
这是一个用色最少的配色方案。效果是这样：  
  <img src="https://user-images.githubusercontent.com/16501929/30100484-a77d63fc-92ae-11e7-87b9-42f546ba7f19.png" alt="简单配色" width="512" height="438">  
  
试试再加两个颜色：  
  
```yaml  
# trime.custom.yaml  
patch:  
  "preset_color_schemes/xxx":  #配色方案ID  
    name: xxx极简          #配色名称  
    back_color: 0xEEF1E7  #背景  
    text_color: 0x000000  #文字  
    key_back_color: 0xDEEDB1   #按键背景  
    hilited_candidate_back_color: 0xD4ED89  #候选高亮背景  
```  
好像变得更难看了😜：  
  <img src="https://user-images.githubusercontent.com/16501929/30100628-17401176-92af-11e7-8a9b-1634647cd38f.png" alt="改进效果" width="512" height="436">  
  
再加个背景图看看：  
  
```yaml  
# trime.custom.yaml  
patch:  
  "preset_color_schemes/xxx":  #配色方案ID  
    name: xxx极简          #配色名称  
    back_color: 0xEEF1E7  #背景  
    text_color: 0x000000  #文字  
    key_back_color: 0x60DEEDB1   #按键背景加了透明度，不然会挡住图片  
    hilited_candidate_back_color: 0x80D4ED89  #候选高亮背景，这个也加了透明度，使颜色减淡一些  
    keyboard_back_color: xxx.jpg  #图片需放在rime/backgrounds文件夹内  
```  
最后变成这样：  
  <img src="https://user-images.githubusercontent.com/16501929/30100688-39976756-92af-11e7-946d-f7e041137a87.png" alt="改进效果" width="512" height="439">  
  
……  
在每个按键上加图片背景会怎样？您若感兴趣可以试试。  

⚠  图片不需要太大，上例用到的背景图只有32KB。  

##### 常见的问题：  
  - 为什么按上面这样打完补丁，颜色没变化？  
    - 请从配色菜单中选取刚才添加的配色方案「xxx极简」。  
    - 如果`patch`的格式错误，有可能会使补丁失效。（特别要注意patch中的空格）  
  - 为什么选择了自己做的配色方案后，同文输入法就崩溃了？  
    - 请检查`back_color`、`text_color`和`name`。  
  
#### 示例：局部颜色微调  
  `preset_color_schemes`里的颜色是全局生效的。同文也提供了一些方法可以对某些局部的颜色做微调。  
  
  可以在键盘布局里微调的颜色：  
  • ☆`keyboard_back_color`: 键盘背景  

  可以在按键里微调的颜色：  
  • ☆`key_back_color`: 按键背景（对功能键也生效，下同）  
  • ☆`hilited_key_back_color`: 高亮按键背景（按下按键时）  
  • `key_text_color`: 按键文本（click）  
  • `hilited_key_text_color`: 高亮按键文本  
  • `key_symbol_color`: 按键符号（long_click和hint）  
  • `hilited_key_symbol_color`: 高亮按键符号  
  ※ 除了颜色值和图片，在按键里还可以使用分组颜色标签，详见下面例2、例3。  
  ※ 若在键盘里调整功能键颜色，则不区分是否锁定。  
  
  例1：修改预设26键键盘回车键的颜色  
  
```yaml
# trime.custom.yaml  
patch:  
  "preset_keyboards/qwerty/keys/@36/key_back_color": 0xFFAE00 
```
※ 上例中，我们把回车键的颜色值写死了，虽然颜色变得与众不同了，但是在切换到其它配色方案时，这个颜色也不会跟随方案改变，难免会显得有些不协调。 这时候就需要用到分组颜色标签了。  

  例2：使用分组标签定义按键颜色  
先来看一个简单的例子：
```yaml
# trime.custom.yaml  
patch:  
  "preset_keyboards/qwerty/keys/@15/key_back_color": off_key_back_color
  "preset_keyboards/qwerty/keys/@15/hilited_key_back_color": hilited_off_key_back_color
```
`off_key_back_color`和`hilited_off_key_back_color`是同文默认的功能键颜色标签。在这个补丁中，我们把`qwerty`键盘的`g`键设为了功能键的颜色。这样不管切到什么配色方案，`g`键的颜色总会跟功能键保持一致。  
实际上我们还可以定义自己的颜色标签。  
  例3： 自定义分组标签  
现在我们要改变数字键盘的数字键颜色，以便快速地与普通按键作区分。  
```yaml
# trime.custom.yaml  
patch:  
  #步骤一，在数字键盘的数字键中添加分组颜色标签
  "preset_keyboards/number":
    name: 預設數字
    author: "osfans <waxaca@163.com>"
    width: 20
    height: 44
    keys:
    - {click: '+'}
    - {click: '1', key_back_color: k_n_b, hilited_key_back_color: h_k_n_b} 
    #k_n_b是自定义的标签名，你可以理解成是key_num_back_color的缩写...
    - {click: '2', key_back_color: k_n_b, hilited_key_back_color: h_k_n_b}
    - {click: '3', key_back_color: k_n_b, hilited_key_back_color: h_k_n_b}
    - {click: '#'}
    - {click: '-'}
    - {click: '4', key_back_color: k_n_b, hilited_key_back_color: h_k_n_b}
    - {click: '5', key_back_color: k_n_b, hilited_key_back_color: h_k_n_b}
    - {click: '6', key_back_color: k_n_b, hilited_key_back_color: h_k_n_b}
    - {click: '%'}
    - {click: '*'}
    - {click: '7', key_back_color: k_n_b, hilited_key_back_color: h_k_n_b}
    - {click: '8', key_back_color: k_n_b, hilited_key_back_color: h_k_n_b}
    - {click: '9', key_back_color: k_n_b, hilited_key_back_color: h_k_n_b}
    - {click: ':'}
    - {click: '/'}
    - {click: '±'}
    - {click: '0', key_back_color: k_n_b, hilited_key_back_color: h_k_n_b}
    - {click: '.'}
    - {click: ','}
    - {click: '='}
    - {click: Keyboard_default, long_click: Keyboard_symbols}
    - {click: space}
    - {click: BackSpace}
    - {click: Return}
  #步骤二，在配色方案中定义k_n_b和h_k_n_b的颜色  
  "preset_color_schemes/xxx": #配色方案，直接利用了上一节示例做的配色
    name: xxx极简 
    back_color: 0xEEF1E7
    text_color: 0x000000 
    key_back_color: 0x60DEEDB1 
    hilited_candidate_back_color: 0x80D4ED89 
    keyboard_back_color: xxx.jpg  
    k_n_b: 0x80D4ED89  #数字键背景色
    h_k_n_b: 0x60DEEDB1 #高亮数字键背景色

```
好了，看看效果：  
  <img src="https://user-images.githubusercontent.com/16501929/30117873-266633a0-92e7-11e7-9f3a-4de6d0e8bd8f.png" alt="数字键颜色分组" width="360" height="226">  

  ※若配色方案中的`k_n_b`缺失，则数字键的背景色仍然沿用普通按键背景色。  
  
  例4： 分组标签与`fallback_colors`配合  
  细心的你可能会发现，例3中的数字键颜色，只是把普通按键的背景与高亮背景反过来而已。这时候如果用`fallback_colors`来定义，会更简单，而且可以在同一主题的其它配色中生效。  

 #将这两句添加到例3的补丁中  
```yaml
  "fallback_colors/k_n_b": hilited_key_back_color #使数字键的背景色=普通按键的高亮色
  "fallback_colors/h_k_n_b": key_back_color       #使数字键的高亮色=普通按键的背景色
```
 #再删掉配色方案中的这两句：
```yaml
    k_n_b: 0x80D4ED89  #数字键背景色
    h_k_n_b: 0x60DEEDB1 #高亮数字键背景色
```
这样就可以了。

  
## 四、`android_keys`  
这一部分列出了所有已知的按键以及各种可用的条件、功能。目前的主要作用是供我们查阅，在后面定义`preset_keys`和`preset_keyboards`时会用到这些。**一般情况下不需要更改这里**  
### 参数含义：  
`name`: 罗列了已知按键的名称，每个名称都代表一种按键功能。  
  
`when`: 按键功能的各种触发条件  
  - `ascii`: 西文标签（处于英文状态时）  
  - `paging`: 翻页标签（翻页时）  
  - `has_menu`: 菜单标签（出现候选项时——非空码时）  
  - `composing`: 输入状态标签（处于输入过程中）  
  - #`always`: 始终  
  - #`hover`: 滑过  
  - `click`: 单击  
  - `long_click`: 长按  
  - `combo`: 并击  
  - #`double_click`: 双击  
  - `swipe_left`: 左滑  
  - `swipe_right`: 右滑  
  - `swipe_up`: 上滑  
  - `swipe_down`: 下滑  
  ※️标注#的暂未实现  
  
`property`: 各种属性  
  - `width`: 宽度  
  - `height`: 高度  
  - #`gap`: 间隔  
  - `preview`: 按键提示  
  - `hint`: 按键助记（用于显示双拼的韵母等）  
  - `label`: 按键标签  
  - `text`: 组合键 （用于输出各种组合键）是否要移到下面action里面？？  
  - `states`: 状态标签  
  - `repeatable`: 长按重复  
  - `functional`: 功能键  
  - `shift_lock`: Shift锁定（click：单击锁定；long：长按锁定；ascii_long：仅英文状态长按锁定）  
  
`action`: 执行的动作  
  - `command`: 执行命令（输出时间等）  
  - `option`: 命令参数  
  - `select`: 选择（键盘布局）  
  - `toggle`: 切换状态  
  - `send`: 发送按键  
  
※️示例在后面两节  
  
## 五、`preset_keys`  
按键预定义。  
  - 主要是对`android_keys/name`里面的按键做细节设置。  
  - 也可以在这里定义全新的按键。  
  
※️默认`trime.yaml`的`preset_keys`里面预置了很多有用的按键（比如语音输入`VOICE_ASSIST`），在定制键盘布局时需要到这里查阅。这些功能一目了然，此处不再赘述。（有少数功能还在完善中，暂时不能使用）  
  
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
（这两种写法是等效的。在回厂时，`trime.yaml`会还原成第一种写法，而在打过补丁后，会自动变为第二种写法。）  
  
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
我们只需要给它添加`preview`属性就可以了。  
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
  
※️还有更简单的做法是直接把`Time`的`option:`改为`"yyyy-MM-dd  HH:mm:ss"`。上面的做法虽然慢了点，但可以从中了解按键功能的新建与调用全过程。掌握这个方法，在后面切换新建副键盘的时候还会用到。  
  
  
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

※️各种符号的英文名字，可以在[`schema.yaml`详解](https://github.com/LEOYoon-Tsaw/Rime_collections/blob/master/Rime_description.md#七其它)的细项配置第七节中查到。  
  
## 六、`preset_keyboards`  
预置的键盘布局。  
### 参数含义：  
`default`   键盘布局ID，不可重复  
  - `name`:   布局名称  
  - `author`:   作者信息  
  - `ascii_mode`:   键盘的默认状态（`0`：中文；`1`英文）  
  - `width`:   按键默认宽度（这里指的是本布局的默认宽度，可以在按键里面单独定义某个按键的宽度）  
  - `height`:   每行的高度（要想改变单独一行的高度，可以直接在那一行行首的按键里设`height`）  
  - `key_hint_offset_x`: 助记符号x方向偏移量（也可以针对某个按键作偏移，下同）  
  - `key_hint_offset_y`: 助记符号y方向偏移量  
  - `key_symbol_offset_x`: 长按符号x方向偏移量  
  - `key_symbol_offset_y`: 长按符号y方向偏移量  
  - `key_text_offset_x`: 按键文本x方向偏移量  
  - `key_text_offset_y`: 按键文本y方向偏移量  
  - `keys`:   按键排列顺序  
    **每对{}括号代表一个按键，按从左到右、从上到下的顺序排列。每行的宽度排满`100`或虽然不足`100`但无法再容纳一个按键时，转到下一行继续排列。**  
  
### 布局调用：  
`trime.yaml`已经内置了很多种键盘布局，一般常用的输入方案都可以自动匹配到合适的预置键盘。  
※️`"style/keyboards"`中的`.default`，就是用来自动匹配键盘布局的。  
  
自动匹配的过程是这样的：  
  - 如果输入方案的`schema_id`可以找到对应的键盘布局`ID`，则直接使用这个布局  
    比如仓颉五代的`schema_id`是`cangjie5`，在`trime.yaml`中刚好有`ID`为`cangjie5`的键盘布局，那就直接使用它。  
  - 如果匹配不了`ID`，那根据输入方案的`speller/alphabet`所用的字符，匹配最合适的布局方案  
    比如朙月拼音的`speller/alphabet`是`zyxwvutsrqponmlkjihgfedcba`，恰好使用了26个英文字母。那就自动套用`预设26键`键盘。  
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
可以把这理解成：新建了一个`ID`是`luna_pinyin`的布局，这个布局导入了`qwerty0`的全部设置。  
这两种是等效的写法。  
  
⚠️如果这里指定的键盘出错了，就会自动调用`default`键盘。  
  
### 布局调整：  
键盘布局就像积木一样，是由各种功能组合&排列而成。  
  
先来看看按键是怎么由一个个功能组合而成的：  
  
|No.|按键|功能|  
|:---:|:---:|---|  
|1|`{click: g}`|单击时输出`g`，没有其它功能。|  
|2|`{width: 5}`|这是一个宽度为5的空白间隙。|  
|3|`{click: space, width: 28}`|单击输出空格，按键加宽（到`28`）。|  
|4|`{click: h, long_click: "'"}`|单击输出`h`，长按输出`‘`撇号。|  
|5|`{click: e, label: '水', long_click: '+'}`|单击输出`e`，在中文状态时按键标签是`水`，英文时标签恢复成`e`，长按输出`+`。用于仓颉键盘。|  
|6|`{click: v, long_click: ~, swipe_left: Date, swipe_right: Time}`|单击输出`v`，长按输出`~`，左滑输出日期，右滑输出时间 。|  
|7|`{click: Shift_L, composing: "'", width: 15}`|平时单击切换大小写，在打字过程中变为分词键`'`。按键加宽到`15`。|  
|8|`{click: '.', long_click: '>', has_menu: '次选', send_bindings: false}`|单击输出`.`，长按输出`>`，打字出现候选时按键标签变为「次选」。⚠️`send_bindings`用来控制`composing`、`has_menu`、`paging`时是否发送按键给后台（`true`：发送；`false`：不发送，仅改变按键标签，按键的实际功能仍是`click`）。`send_bindings`默认为`true`，可以省略不写。|  
|9|`{click: '.', long_click: '>', has_menu: Page_Down}`|平时单击输出句点`.`，长按输出`>`，打字出现候选项时，变为`向下翻页键`。|  
|10|`{click: ',', long_click: '<', paging: Page_Up}`|平时输出`,`，长按输出`<`，翻页时变为`向上翻页键`。|  
|11|`{click: "ㅎ" , ascii: g}`|单击时输出符号“ㅎ”，在英文状态下输出`g`|  
|12|`{click: "h" , hint: "ang"}`|单击输出`h`，在按键下方显示韵母`ang`，用于双拼等助记键盘|  
|13|`{click: "(){Left}"}`|单击时输出一对括号`（）`，且光标自动移到括号中间。※与`preset_keys`里面的`text: "(){Left}"`等效，但`text`不能直接用在键盘布局中，要改成`click`、`long_click`等|  
|14|`{click: "q" , height: 60}`|单击时输出`q`，当该键位于行首时，整排按键加高到60|  
|15|`{click: "{VoidSymbol}"}`|这是一个空按键，按下去不会触发任何动作|  
|16|`{click: Return, combo: g}`|单击时是回车键，与其它按键并击时输出`g`，通常用于并击方案，可以复用一些功能键（比如`space`、`Keyboard_number`），节约空间。⚠ 因`combo`与`repeatable`属性有冲突，所以类似退格键这样的按键必须关掉`repeatable`才能使用`combo`|  
||　　　　　　　　　　　　　　　　　　　　　　||  

我们在`android_keys`和`preset_keys`中提及的触发条件和按键，都可以按这种格式{when: name, when: name, when: name, ……}组合起来，还可以加上一部分的`property`（比如`width`和`label`）。基本上就是这样来做组合了。  
  
※️如果指定的`name`在`android_keys`和`preset_keys`中都找不到，那就以文本形式直接输出（比如`{click: 你好}`，单击该键时，就直接输出「你好」）。在制作特殊符号键盘时，可能需要这种效果。  
  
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
※️虽然部署后yaml文档会刷新格式，但我们在编写补丁时可以按自己更容易理解的格式来写。  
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