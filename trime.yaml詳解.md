#trime.yaml詳解（草稿）  
  
##必知必會  
您可以通過[定製指南][0.0]瞭解：  
- 打補丁的好處  
- 補丁（patch）的格式  
  
另外，在修改完yaml配置文件後，需要重新**部署**才能生效。  
  
  
##一、`style`  
配置界面樣式及特色功能  
###1. 字體  
![字體位置分佈圖][1]  
  - `candidate_font`: 候選字體  
  - `comment_font`: 編碼提示字體  
  - `hanb_font`: 擴充字體。用於補充候選字體（`candidate_font`）。  
    *由於單個字體文件最多只能容納65536個字符，而實際的字符數不止這6萬多個，要想顯示所有字符，通常都需要設定fallback字體來做補充。對於安卓5.0及以上的系統，可以直接在系統中設定fallback字體（需要root）。但如果您對root有顧忌，或者您使用的是安卓5.0以下的系統，那就只能通過設定`hanb_font`來對候選字體做一定的補充，但這只會影響同文輸入法的字符顯示，並不會對其它應用產生作用。  
  - `key_font`: 鍵盤字體  
  - `latin_font`: 西文字體。（？）  
  - `symbol_font`: 符號字體  
  - `text_font`: 編碼字體  
  - `preview_font`: 按鍵提示字體  
  

  
###2. 尺寸  
  - `candidate_text_size`: 候選字大小  
  - `comment_text_size`: 編碼提示大小  
  - `candidate_view_height`: 候選區高度  
  - `comment_height`: 編碼提示區高度  
  - `key_text_size`: 按鍵文字大小  
  - `key_height`: 鍵高  
  - `key_width`: 鍵寬，佔螢幕寬的百分比  
    *如果沒有在`preset_keyboards`的按鍵佈局中設定`height`與`width`值，此處設定的`key_height`與`key_width`值纔會生效。  
  - `label_text_size`: 長標籤大小  
  - `preview_height`: 按鍵提示高度  
  - `preview_offset`: 按鍵提示縱向偏移。（默認值`-12`，向下偏移爲正，向上偏移爲負）  
  - `preview_text_size`: 按鍵提示大小  
  - `symbol_text_size`: 符號大小  
  - `text_height`: 編碼區高度  
  - `text_size`: 編碼區大小  
  - `horizontal_gap`: 鍵水平間距  
  - `vertical_gap`: 鍵盤行距  
    *`horizontal_gap`與`vertical_gap`不宜太大  
  - `round_corner`: 按鍵圓角半徑。（同時也會使候選欄的首選高亮邊框產生圓角）  
  - `vertical_correction`: 觸摸位置校正（豎直方向）。
    *爲了提升打字手感，可將按鍵的實際觸摸位置與其顯示位置上下偏移一點點（默認值`-10`，上偏爲正，下偏爲負，爲`0`則不偏移）。  
  
####綜合示例：更改界面字體  
  a. 將字體文件複製到手機存儲卡的`rime/fonts`文件夾  
      本例用到了兩個字體文件：  
    :page_facing_up: gunplay.ttf  
    :page_facing_up: 方正行楷简体.ttf  

  *若找不到rime文件夾，請確認是否啓用並激活了同文輸入法。（必須使用系統自動生成的rime文件夾，以確保位置正確）  
  *在首次添加字體文件時，需要自己新建一個fonts文件夾  
  
  b. 將字體的配置信息寫入trime.custom.yaml文件的patch中  
```yaml  
#trime.custom.yaml  
patch:  
  "style/candidate_font": 方正行楷简体.ttf #候選字體  
  "style/key_font": 方正行楷简体.ttf  #按鍵字體  
  "style/text_font": gunplay.ttf  #編碼字體  
  "style/comment_font": gunplay.ttf #編碼提示字體  
  "style/symbol_font": gunplay.ttf #上檔符號字體  
  "style/candidate_text_size": 28  #候選字體大小  
  "style/candidate_view_height": 32 #候選區高度  
  "style/comment_height": 16 #編碼提示區高度  
  "style/comment_text_size": 13 #編碼提示字體大小  
  "style/key_text_size": 24 #按鍵字體大小  
  "style/round_corner": 0.0 #按鍵圓角大小  
  "style/symbol_text_size": 9 #上檔符號字體大小  
  "style/text_height": 24 #編碼區高度  
  "style/text_size": 18 #編碼字體大小  
```  
效果圖：  
![效果圖][2]  
  
  
###3. 功能  
  
  - `color_scheme`: 配色方案 （可直接從配色菜單中選取，一般不需要手工修改）  
  - `comment_on_top`: 編碼提示在上方或右側 （`true`:在上方；`false`:在右側）  
  - `destroy_on_quit`: 離開時清理記憶體 （`true`:切換到其它輸入法時，退出緩存；`false`:不退出緩存，可以加快下次打開的速度）  
  - `display_tray_icon`: 狀態列圖示（`true`:在手機頂部的狀態欄中顯示同文輸入法圖標；`false`:不顯示）  
  - `inline_code`: 嵌入編碼（`true`:將編碼嵌入到文本框中；`false`: 不嵌入）  
  - `inline_preedit`: 嵌入偏好（`true`:將首位候選嵌入到文本框中；`false`:不嵌入）  
    `inline_code`與`inline_preedit`不能並存，如果二者同時打開，則只有`inline_code`會生效。  
  - `key_sound`: 按鍵聲音 （`true`: 打開；`false`: 關閉）  
  - `key_sound_volume`: 按鍵音量（？？）  
  - `key_vibrate`: 按鍵震動（`true`: 打開；`false`: 關閉）  
  - `key_vibrate_duration`: 按鍵震動時長（=強度），單位：毫秒（`key_vibrate`打開時生效）  
  - `longpress_timeout`: 長按速度（默認值: `800`，按住按鍵超過800毫秒即觸發`long_click`功能）  
  - `multitap_interval`: 雙擊速度（默認值: `800`，在800毫秒內快速按兩次鍵則觸發`double_click`功能，雙擊功能目前還沒實現）  
  - `repeat_interval`: 按鍵重複速度（空白鍵、刪除鍵等自動重複間隔：50毫秒即1秒20次）  
  - `repeat_start_delay`: 按鍵重複延遲（默認值`400`，按鍵超過400毫秒後開始重複）  
  - `keyboards`: 鍵盤配置（指定默認鍵盤佈局和其它被引用的附屬鍵盤）  
  - `latin_locale`: 西文語言（？）  
  - `locale`: 預設語言 zh_TW,zh_CN,zh_HK,""  
  - `show_candidate`: 顯示候選區（`true`: 顯示；`false`: 不顯示）  
  - `show_comment`: 顯示提示區（`true`: 顯示；`false`: 不顯示）  
  - `show_preview`: 按鍵提示（`true`: 顯示；`false`: 不顯示）  
  - `show_text`: 顯示編碼區（`true`: 顯示；`false`: 不顯示）  
  - `soft_cursor`: 編碼區軟游標（`true`: 顯示；`false`: 不顯示）  
  - `soft_cursor_text`: 編碼區軟光標字元，librime預設爲"‸"  
  - `speak_commit`: 朗讀上屏文字（`true`: 朗讀上屏的文字；`false`: 不朗讀）  
  - `speak_key`: 朗讀按鍵（`true`: 朗讀按下的按鍵名；`false`: 不朗讀）  
  - `speech_opencc_config`: 語音輸入簡繁轉換（`s2t.json`: 將語音識別的結果轉換成繁體再上屏）  
    需要配合OpenCC組件來使用。可以設置的選項有：  
    - `s2t.json`: 簡體→繁體  
    - `t2s.json`: 繁體→簡體  
    - `s2hk.json`: 簡體→香港繁體  
    - `hk2s.json`: 香港繁體→簡體  
    - `s2tw.json`: 簡體→臺灣繁體  
    - `s2twp.json`: 簡體→臺灣繁體，並轉換常用詞彙（网络→網路）  
    - `tw2s.json`: 臺灣繁體→簡體  
    - `tw2sp.json`: 臺灣繁體→簡體，並轉換常用詞彙（網路→网络）  
    - `t2hk.json`: OpenCC標準繁體→香港繁體  
    - `t2tw.json`: OpenCC標準繁體→臺灣繁體  
  
###其它  
備用參數，暫無功能  
  - `background_dim_amount`  
  - `border_width`  
  - `candidate_spacing`  
  - `hilite_padding`  
  - `hilite_spacing`  
  - `margin_x`  
  - `margin_y`  
  - `min_height`  
  - `min_width`  
  - `shadow_radius`  
  - `spacing`  
  
####示例：更改按鍵靈敏度  
  
```yaml  
#trime.custom.yaml  
patch:  
  "style/longpress_timeout": 300 #長按速度 800→300  
  "style/repeat_interval": 40 #按鍵重複速度 50→40  
  "style/repeat_start_delay": 300 #按鍵重複延遲 400→300  
```  
  
##二、`preset_color_schemes`  
預置的配色方案  
###顏色含義：  
  `0xffaabbcc`：  
    `0x`：表示是16進制  
    `ff`：透明度（取值範圍: `00~ff`。`00`: 全透明；`ff`: 不透明）  
    `aa`：R值（取值範圍: `00~ff`）  
    `bb`：G值（取值範圍: `00~ff`）  
    `cc`：B值（取值範圍: `00~ff`）  
  
###參數含義  
  `default` （標明配色方案身份的唯一ID，不可重複）  
  - `name`: 預設／default #方案名稱  
  - `author`: osfans #作者資訊  
  - `back_color`: 0xffe4e7e9 #候選區背景  
  - `border_color`: 0xffc1c7ca #邊框  
  - `candidate_back_color`: 0xffe4e7e9 #候選背景  
  - `candidate_separator_color`: 0xffc1c7ca #候選分割背景  
  - `candidate_text_color`: 0xff5a676e #候選文字  
  - `comment_text_color`: 0xff7b868c #提示  
  - `hilited_back_color`: 0xccd3d7da #標明編碼背景  
  - `hilited_candidate_back_color`: 0xffd3d7da #標明候選背景  
  - `hilited_candidate_text_color`: 0xff000000 #標明候選文字  
  - `hilited_comment_text_color`: 0xff000000 #標明提示  
  - `hilited_key_back_color`: 0xffd3d7da #標明按鍵背景  
  - `hilited_key_symbol_color`: 0xff000000 #標明按鍵符號  
  - `hilited_key_text_color`: 0xff000000 #標明按鍵文字  
  - `hilited_off_key_back_color`: 0xffd3d7da #標明按鍵關閉狀態背景  
  - `hilited_off_key_text_color`: 0xff000000 #標明按鍵關閉狀態文字  
  - `hilited_on_key_back_color`: 0xffd3d7da #標明按鍵打開狀態背景  
  - `hilited_on_key_text_color`: 0xff000000 #標明按鍵打開狀態文字  
  - `hilited_text_color`: 0xff23948e #標明編碼  
  - `key_back_color`: 0xffeceff1 #按鍵背景  
  - `key_border_color`: 0xffeceff1 #按鍵邊框  
  - `key_symbol_color`: 0xff5f6b73 #按鍵符號  
  - `key_text_color`: 0xff37474f #按鍵文字  
  - `keyboard_back_color`: 0xffffffff #鍵盤背景  
  - `label_color`: 0xff000000 #標籤  
  - `off_key_back_color`: 0xffd3d7da #按鍵關閉狀態背景（功能鍵的背景顏色）  
  - `off_key_text_color`: 0xff000000 #按鍵關閉狀態文字（功能鍵的文字顏色）  
  - `on_key_back_color`: 0xff23948e #按鍵打開狀態背景  
  - `on_key_text_color`: 0xff37474f #按鍵打開狀態文字  
  - `preview_back_color`: 0x55bfbfbf #按鍵提示背景  
  - `preview_text_color`: 0xff23948e #按鍵提示文字  
  - `shadow_color`: 0xff000000 #陰影  
  - `text_color`: 0xff5a676e #編碼  
  - `text_back_color`: 0xcce4e7e9 #編碼區背景  
  
  
  
##三、`fallback_colors`  
備用顏色：當預置的配色方案沒有定義足夠多的顏色時，從這裏推導出其它顏色。**這裏一般不需要修改。**  
  `candidate_text_color`: `text_color`  
  `border_color`: `back_color`  
  `hilited_text_color`: `text_color`  
  `hilited_back_color`: `back_color`  
  `hilited_candidate_text_color`: `hilited_text_color`  
  `hilited_candidate_back_color`: `hilited_back_color`  
  `hilited_comment_text_color`: `comment_text_color`  
  `text_back_color`: `back_color`  
  `hilited_key_back_color`: `hilited_candidate_back_color`  
  `hilited_key_text_color`: `hilited_candidate_text_color`  
  `hilited_key_symbol_color`: `hilited_key_text_color`  
  `hilited_off_key_back_color`: `hilited_key_back_color`  
  `hilited_on_key_back_color`: `hilited_key_back_color`  
  `hilited_off_key_text_color`: `hilited_key_text_color`  
  `hilited_on_key_text_color`: `hilited_key_text_color`  
  `key_back_color`: `back_color`  
  `key_border_color`: `border_color`  
  `key_text_color`: `text_color`  
  `key_symbol_color`: `key_text_color`  
  `keyboard_back_color`: `border_color`  
  `label_color`: `candidate_text_color`  
  `off_key_back_color`: `key_back_color`  
  `off_key_text_color`: `key_text_color`  
  `on_key_back_color`: `hilited_key_back_color`  
  `on_key_text_color`: `hilited_key_text_color`  
  `preview_back_color`: `key_text_color`  
  `preview_text_color`: `key_back_color`  
  `shadow_color`: `border_color`  
  
  
####示例：快速做出一個配色方案  
`fallback_colors`使得配色方案的製作變得非常簡單。我們實際上只需要指定一個顏色就可以，其它顏色由trime自己去推導。  
```yaml  
#trime.custom.yaml  
patch:  
  "preset_color_schemes/xxx":  
    back_color: 0xffeef1e7  
    name: xxx極簡  
```  
這就是一個完整可用的配色方案。  
效果是這樣：  
![極簡配色][3]  
  
這樣看上去還太簡陋了，我們可以稍加修飾：  
```yaml  
#trime.custom.yaml  
patch:  
  "preset_color_schemes/xxx":  
    back_color: 0xffeef1e7  
    name: xxx極簡  
    key_back_color: 0xffdeedb1  
    hilited_candidate_back_color: 0xffd4ed89  
```  
效果圖：  
![改進效果][4]  
  
還可以繼續改進，逐漸增加顏色細節。這樣逐步添加，就不會被過多的參數弄得眼花繚亂了。  
  
##四、`android_keys`   
這一部分列出了所有已知的按鍵以及各種可用的條件、功能。目前的主要作用是供我們查詢使用。**不需要對此做修改。**  
  `name`: 羅列了已知按鍵的名稱  
  
  `when`: 各種按鍵功能的觸發條件  
  - `ascii`: 西文標籤（處於英文狀態時）  
  - `paging`: 翻頁標籤（翻頁時）  
  - `has_menu`: 選單標籤（出現候選項時——非空碼時）  
  - `composing`: 輸入狀態標籤（處於輸入過程中）  
  - `#always`: 始終  
  - `#hover`: 滑過  
  - `click`: 單按  
  - `long_click`: 長按  
  - `#double_click`: 雙按  
  - `swipe_left`: 左滑  
  - `swipe_right`: 右滑  
  - `swipe_up`: 上滑  
  - `swipe_down`: 下滑  

`property`: 各種屬性  
  - `width`: 寬度  
  - `height`: 高度  
  - `gap`: 間隔  
  - `preview`: 預覽  
  - `hint`: 提示  
  - `label`: 標籤  
  - `text`: 文字  
  - `states`: 狀態標籤  
  - `repeatable`: 連續按鍵  
  - `functional`: 功能鍵  
  
`action`: 執行的動作  
  - `command`: 執行命令（輸出時間等）  
  - `option`: 命令參數  
  - `select`: 選擇（鍵盤佈局）  
  - `toggle`: 切換狀態  
  - `send`: 發送按鍵  
  
↑以上粗略完成，缺圖片及鏈接。
↓以下未完成  
##五、`preset_keys`  
定義按鍵功能的細節。  
  
  `BRIGHTNESS_DOWN`: {label`: 亮度-, send`: BRIGHTNESS_DOWN}  
  `Date`: {label`: 日期, send`: function, command`: date, option`: "yyyy-MM-dd"}  
  `Time`: {label`: 時間, send`: function, command`: date, option`: "HH:mm:ss"}  
  `Tieba`: {label`: 貼吧, send`: function, command`: run, option`: "com.baidu.tieba"}  
####示例：功能鍵底色  
####示例：改變時間格式  
####示例：更改按鍵標籤  
  
  
##六、`preset_keyboards`  
預置的鍵盤佈局  
  `default`:  
    `name`: 預設40鍵  
    `author`: "osfans <waxaca@163.com>"  
    `ascii_mode`: 0  
    `width`: 10  
    `height`: 44  
    `keys:  
    `- {click`: '1', long_click`: '!'}  
    `- {click`: '2', long_click`: '@'}  
    `- {click`: '3', long_click`: '#'}  
    `- {click`: '4', long_click`: '$'}  
    `- {click`: '5', long_click`: '%'}  
    `- {click`: '6', long_click`: '^'}  
    `- {click`: '7', long_click`: '&'}  
    `- {click`: '8', long_click`: '*'}  
    `- {click`: '9', long_click`: '('}  
    `- {click`: '0', long_click`: ')'}  
    `- {click`: 'q', long_click`: '_'}  
    `- {click`: 'w', long_click`: '-'}  
    `- {click`: 'e', long_click`: '+'}  
    `- {click`: 'r', long_click`: '='}  
    `- {click`: 't', long_click`: '|'}  
    `- {click`: 'y', long_click`: '\'}  
    `- {click`: 'u', long_click`: '['}  
    `- {click`: 'i', long_click`: ']'}  
    `- {click`: 'o', long_click`: '{'}  
    `- {click`: 'p', long_click`: '}'}  
    `- {click`: 'a', long_click`: select_all }  
    `- {click`: 's', long_click`: Home}  
    `- {click`: 'd', long_click`: End}  
    `- {click`: 'f', long_click`: Page_Up}  
    `- {click`: 'g', long_click`: Page_Down}  
    `- {click`: 'h', long_click`: Left}  
    `- {click`: 'j', long_click`: Down}  
    `- {click`: 'k', long_click`: Up}  
    `- {click`: 'l', long_click`: Right}  
    `- {click`: ';', long_click`: ':'}  
    `- {click`: 'z', long_click`: '`'}  
    `- {click`: 'x', long_click`: cut}  
    `- {click`: 'c', long_click`: copy}  
    `- {click`: 'v', long_click`: paste}  
    `- {click`: 'b', long_click`: '~'}  
    `- {click`: 'n', long_click`: Insert}  
    `- {click`: 'm', long_click`: Delete}  
    `- {click`: ',', long_click`: '<', paging`: Page_Up}  
    `- {click`: '.', long_click`: '>', has_menu`: Page_Down}  
    `- {click`: '/', long_click`: '?'}  
    `- {click`: Shift_L}  
    `- {click`: Keyboard_symbols, long_click`: Keyboard_number}  
    `- {click`: Mode_switch, long_click`: Menu}  
    `- {click`: space, width`: 30}  
    `- {click`: "'", long_click`: '"'}  
    `- {click`: BackSpace, width`: 15}  
    `- {click`: Return, long_click`: CommitComment, width`: 15}  

####示例：新增鍵盤佈局  
  
##版本號  
config_version`: 版本號。  
