#`trime.yaml`詳解  

##目錄
  - 必知必會  
  - 一、`style`  
    - 1. 字體  
    - 2. 尺寸  
      - 示例：更改界面字體  
    - 3. 功能    
    - 4. 其它
      - 示例：更改按鍵靈敏度  
  - 二、`preset_color_schemes`  
    - 顏色含義：  
    - 參數含義  
  - 三、`fallback_colors`  
      - 示例：快速做出一個配色方案  
        - 常見的問題：  
  - 四、`android_keys`   
    - 參數含義：  
  - 五、`preset_keys`  
      - 示例：更改按鍵標籤  
      - 示例：更改空格鍵的按鍵提示  
      - 示例：一鍵輸出「日期+時間」  
      - 示例：讓按鍵帶上功能鍵底色    
  - 六、`preset_keyboards`  
    - 參數含義：  
    - 佈局调用：  
      - 示例：指定朙月拼音使用36鍵鍵盤佈局  
    - 佈局调整：  
      - 示例：給鍵盤添加刪詞功能  
      - 示例：新建一個副鍵盤  
  - 常見問題：補丁不生效？  

##必知必會  
請先閱讀[定製指南][0.0]，並理解：  
- 為什麼要打補丁？  
- 補丁（patch）的格式？  
  
另外，在修改完yaml配置文件後，需要重新**部署**才能生效。  
  
[0.0]:https://github.com/rime/home/wiki/CustomizationGuide#定製指南
  
##一、`style`  
配置界面樣式及特色功能  
###1. 字體  
<img src="http://imgsrc.baidu.com/forum/pic/item/8a198e51f3deb48f5b268967f71f3a292cf5781b.jpg" alt="字體分佈圖" width="600" height="626">  
  - `candidate_font`: 候選字體  
  - `comment_font`: 編碼提示字體  
  - `hanb_font`: 擴充字體。用於補充候選字體（`candidate_font`）。一般用不到這個功能。  
    ⚠️由於單個字體文件最多只能容納65536個字符，而實際的字符數不止這6萬多個，要想顯示所有字符，通常都需要設定fallback字體來做補充。對於安卓5.0及以上的系統，可以直接在系統中設定fallback字體（需要root）。但如果您對root有顧忌，或者您使用的是安卓5.0以下的系統，那就只能通過設定`hanb_font`來對候選字體做一定的補充，但這只會影響同文輸入法的字符顯示，並不會對其它應用產生作用。  
  - `key_font`: 鍵盤字體  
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
    ⚠️如果沒有在`preset_keyboards`的按鍵佈局中設定`height`與`width`值，此處設定的`key_height`與`key_width`值纔會生效。  
  - `label_text_size`: 長標籤大小  
  - `preview_height`: 按鍵提示高度  
  - `preview_offset`: 按鍵提示縱向偏移。（默認值`-12`，向下偏移爲正，向上偏移爲負）  
  - `preview_text_size`: 按鍵提示大小  
  - `symbol_text_size`: 符號大小  
  - `text_height`: 編碼區高度  
  - `text_size`: 編碼區大小  
  - `horizontal_gap`: 鍵水平間距  
  - `vertical_gap`: 鍵盤行距  
    ⚠️`horizontal_gap`與`vertical_gap`不宜太大  
  - `round_corner`: 按鍵圓角半徑。（同時也會使候選欄的首選高亮邊框產生圓角）  
  - `vertical_correction`: 觸摸位置校正（豎直方向）。  
    ⚠️爲了提升打字手感，可將按鍵的實際觸摸位置相對其顯示位置上下偏移一點點（默認值`-10`，上偏爲正，下偏爲負，爲`0`則不偏移）。  
  
####示例：更改界面字體  
  - 將字體文件複製到手機主存儲卡的`rime/fonts`文件夾。  
    本例用到了兩個字體文件：  
    :page_facing_up: gunplay.ttf  
    :page_facing_up: 方正行楷简体.ttf  

  ⚠️若找不到rime文件夾，請確認是否啓用並激活了同文輸入法。（必須使用系統自動生成的rime文件夾，以確保位置正確）  
  ⚠️在首次添加字體文件時，需要自己新建一個fonts文件夾  
  
- 將字體的配置信息寫入`trime.custom.yaml`文件的`patch`中:    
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
  <img src="http://imgsrc.baidu.com/forum/pic/item/db4c0fdda3cc7cd933b21c603e01213fba0e91cb.jpg" alt="更換字體效果圖" width="600" height="572">
  
###3. 功能  
  
  - `color_scheme`: 配色方案 （可直接從配色菜單中選取，一般不需要手工修改）  
  - `comment_on_top`: 編碼提示在上方或右側 （`true`:在上方；`false`:在右側）  
  - `destroy_on_quit`: 離開時清理記憶體 （`true`:切換到其它輸入法時，退出緩存；`false`:不退出緩存，可以加快下次打開的速度）  
  - `display_tray_icon`: 狀態列圖示（`true`:在手機頂部的狀態欄中顯示同文輸入法圖標；`false`:不顯示）  
  - `horizontal`： 水平模式（默認`true`：←→鍵兼有兩種功能①定位光標插入點「‸」，②定位候選項。↑↓鍵用於翻頁。`false`：←→鍵僅用於定位光標插入點「‸」，↑↓鍵用於定位候選）
  - `inline_code`: 嵌入編碼（`true`:將編碼嵌入到文本框中；`false`: 不嵌入）  
  - `inline_preedit`: 嵌入偏好（`true`:將首位候選嵌入到文本框中；`false`:不嵌入）  
    ⚠️`inline_code`與`inline_preedit`不能並存，如果二者同時打開，則只有`inline_code`會生效。  
  - `key_sound`: 按鍵聲音 （`true`: 打開；`false`: 關閉）  
  - `key_sound_volume`: 按鍵音量（請直接通過系統音量來控制，一般不需要修改此處）  
  - `key_vibrate`: 按鍵震動（`true`: 打開；`false`: 關閉）  
  - `key_vibrate_duration`: 按鍵震動時長（=強度），單位：毫秒（`key_vibrate`打開時生效）  
  - `longpress_timeout`: 長按速度（默認值: `800`，按住按鍵超過800毫秒即觸發`long_click`功能）  
  - `multitap_interval`: 雙擊速度（默認值: `800`，在800毫秒內快速按兩次鍵則觸發`double_click`功能，雙擊功能目前還沒實現）  
  - `repeat_interval`: 按鍵重複速度（空白鍵、刪除鍵等自動重複間隔：50毫秒即1秒20次）  
  - `repeat_start_delay`: 按鍵重複延遲（默認值`400`，按鍵超過400毫秒後開始重複）  
  - `reset_ascii_mode`: 不同程序中顯示鍵盤時重置爲中文狀態，`false`時爲上次的狀態
  - `keyboards`: 鍵盤配置（指定默認鍵盤佈局和其它被引用的附屬鍵盤）  
  - `show_candidate`: 顯示候選區（`true`: 顯示；`false`: 不顯示）  
  - `show_comment`: 顯示提示區（`true`: 顯示；`false`: 不顯示）  
  - `show_preview`: 按鍵提示（`true`: 顯示；`false`: 不顯示）  
  - `show_text`: 顯示編碼區（`true`: 顯示；`false`: 不顯示）  
  - `soft_cursor`: 編碼區軟游標（`true`: 顯示；`false`: 不顯示）  
  - `soft_cursor_text`: 編碼區軟光標字元，librime預設爲"‸"  
  - `speak_commit`: 朗讀上屏文字（`true`: 朗讀上屏的文字；`false`: 不朗讀）  
  - `speak_key`: 朗讀按鍵（`true`: 朗讀按下的按鍵名；`false`: 不朗讀）  
  - `latin_locale`: 在英文狀態（ascii_mode）下，朗讀按鍵時所用的語言。  
  - `locale`: 在中文狀態下，朗讀上屏文字和按鍵時所用的語言。  
    ⚠️朗讀功能需要手機的TTS引擎支持。`latin_local`和`local`可以設置的語言也取決於TTS引擎（可以使用系統默認的引擎，也可以安裝訊飛語記等第三方引擎。常見的語言有這些：`zh_TW`, `zh_CN`, `zh_HK`, `en_US`, `ja_JP`, `ko_KR`,……）  
  - `speech_opencc_config`: 語音輸入簡繁轉換（`s2t.json`: 將語音識別的結果轉換成繁體再上屏）  
    需要配合OpenCC組件來使用。轉換的選項有：  
    - `s2t.json`    #簡體→繁體  
    - `t2s.json`    #繁體→簡體  
    - `s2hk.json`    #簡體→香港繁體  
    - `hk2s.json`    #香港繁體→簡體  
    - `s2tw.json`    #簡體→臺灣繁體  
    - `s2twp.json`    #簡體→臺灣繁體，並轉換常用詞彙（网络→網路）  
    - `tw2s.json`    #臺灣繁體→簡體  
    - `tw2sp.json`    #臺灣繁體→簡體，並轉換常用詞彙（網路→网络）  
    - `t2hk.json`    #OpenCC標準繁體→香港繁體  
    - `t2tw.json`    #OpenCC標準繁體→臺灣繁體  
    - 如果不需要轉換，想讓語音引擎按原樣輸出，那就隨便設一個無關的字符串，比如`none`  

   ⚠️同文輸入法的語音輸入依賴的是手機的「語音識別服務」，而且必須安裝「訊飛語記」或者「訊飛語音+」才能使用。 
  
###4. 其它  
備用參數，暫無功能  
  - `background_dim_amount`  
  - `border_width`  
  - `candidate_spacing`  
  - `hilite_padding`  
  - `hilite_spacing`  
  - `latin_font`  
  - `margin_x`  
  - `margin_y`  
  - `min_height`  
  - `min_width`  
  - `shadow_radius`  
  - `spacing`  

####示例：更改按鍵靈敏度  
讓鍵盤的反應速度變快一點。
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
  - `comment_text_color`: 0xff7b868c #編碼提示  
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
  
⚠️看完`fallback_colors`再上示例  
  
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
`fallback_colors`使得配色方案的製作變得非常簡單。我們實際上只需要指定一個`back_color`就可以，其它顏色由trime自己去推導。  
```yaml  
#trime.custom.yaml  
patch:  
  "preset_color_schemes/xxx":  #ID
    back_color: 0xffeef1e7  #背景色
    name: xxx極簡    #配色名稱
```  
這就是一個完整可用的配色方案。  
效果是這樣：  
  <img src="http://imgsrc.baidu.com/forum/pic/item/da8dfcc451da81cb2778ab745566d0160b2431cb.jpg" alt="極簡配色" width="600" height="572">  

這樣看上去還太簡陋了，我們可以稍加修飾：  
```yaml  
#trime.custom.yaml  
patch:  
  "preset_color_schemes/xxx":  #ID
    back_color: 0xffeef1e7  #背景色
    name: xxx極簡    #配色名稱
    key_back_color: 0xffdeedb1   #按鍵背景
    hilited_candidate_back_color: 0xffd4ed89  #候選高亮背景
```  
改進效果圖：  
  <img src="http://imgsrc.baidu.com/forum/pic/item/a3dca694a4c27d1ec5b8137d1cd5ad6edfc438cb.jpg" alt="改進效果" width="600" height="572">  

還可以繼續改進，逐漸增加顏色細節。這樣逐步添加，就不會被過多的參數弄得眼花繚亂了。  

#####常見的問題：  
  - 為什麼按上面這樣打完補丁，顏色沒變化？  
    - 請從配色菜單中選取剛才添加的配色方案「xxx極簡」。 
    - 如果`patch`的格式錯誤，有可能會使補丁失效。（特別要注意patch中的空格）  
  - 為什麼選擇了自己做的配色方案後，同文輸入法就崩潰了？    
    - 配色方案不能沒有`back_color`和`name`。  
    
##四、`android_keys`   
這一部分列出了所有已知的按鍵以及各種可用的條件、功能。目前的主要作用是供我們查閱，在後面定義`preset_keys`和`preset_keyboards`時會用到這些。**不需要對此做修改。**  
###參數含義：  
  `name`: 羅列了已知按鍵的名稱，每個名稱都代表一種按鍵功能。  
  
  `when`: 按鍵功能的各種觸發條件  
  - `ascii`: 西文標籤（處於英文狀態時）  
  - `paging`: 翻頁標籤（翻頁時）  
  - `has_menu`: 選單標籤（出現候選項時——非空碼時）  
  - `composing`: 輸入狀態標籤（處於輸入過程中）  
  - #`always`: 始終  
  - #`hover`: 滑過  
  - `click`: 單按  
  - `long_click`: 長按  
  - #`double_click`: 雙按  
  - `swipe_left`: 左滑  
  - `swipe_right`: 右滑  
  - `swipe_up`: 上滑  
  - `swipe_down`: 下滑  
  ⚠️標註#的暫未實現

`property`: 各種屬性  
  - `width`: 寬度  
  - `height`: 高度  
  - `gap`: 間隔  
  - `preview`: 按鍵提示  
  - `hint`: 提示  
  - `label`: 按鍵標籤  
  - `text`: 文字 （輸出文本）
  - `states`: 狀態標籤  
  - `repeatable`: 連續按鍵 （長按重複）
  - `functional`: 功能鍵
  
`action`: 執行的動作  
  - `command`: 執行命令（輸出時間等）  
  - `option`: 命令參數  
  - `select`: 選擇（鍵盤佈局）  
  - `toggle`: 切換狀態  
  - `send`: 發送按鍵  
  
⚠️示例在後面兩節  

##五、`preset_keys`  
按鍵預定義。  
  - 主要是對`android_keys/name`裡面的按鍵做細節設定。  
  - 也可以在這裡定義全新的按鍵。  

⚠️默認`trime.yaml`的`preset_keys`裡面預置了很多有用的按鍵（比如語音輸入`VOICE_ASSIST`），在定製鍵盤佈局時需要到這裡查閱。這些功能一目瞭然，此處不再贅述。（有少數功能還在完善中，暫時不能使用）

####示例：更改按鍵標籤  
以回車鍵為例。在trime.yaml中，回車鍵默認是這樣定義的：  
```yaml
  Return: {label: Enter, send: Return}  
```
根據yaml格式的規則，也可以這麼寫：  
```yaml
  Return: 
    label: Enter
    send: Return
```
（這兩種寫法是等效的。在回廠時，`trime.yaml`會還原成第一種寫法，而在部署後，會自動變為第二種寫法。）  

由`label: Enter`可知：回車鍵默認顯示的標籤是`Enter`。
如果要把回車鍵顯示成`回車`，打個補丁：  
```yaml
#trime.custom.yaml
patch:
  "preset_keys/Return":
    label: "回車"
    send: Return
```
這樣就行了。  

####示例：更改空格鍵的按鍵提示  
如果輸入方案的名字很長，空格鍵的按鍵提示也會非常長。可以通過定義空格鍵的屬性來解決這個問題。  
`preview`屬性就是用來單獨設定按鍵提示的。  

對於一般的按鍵：  
  - 如果沒有設定`preview`，那麼trime會以按鍵的標籤`label`來做按鍵提示。  
  - 如果也沒有設定`label`，那麼會以按鍵所執行的命令及其相關的狀態來做按鍵提示。（對於空格鍵來說，會使用輸入方案的名字）。  

默認的空格鍵是這樣：  
```yaml
  space: {repeatable: true, functional: false, send: space}
```
等效的寫法：  
```yaml
  space:
    repeatable: true
    functional: false
    send: space
```
可以看到，沒有`preview`，也沒有`label`，我們只需要給它添加`preview`屬性就可以了。  
打補丁：  
```yaml
#trime.custom.yaml
patch:
  "preset_keys/space":
    repeatable: true
    functional: false
    preview: " "  #把空格鍵的按鍵提示設為空格
    send: space
```

####示例：一鍵輸出「日期+時間」  
  
在`preset_keys`中已經預定義了兩個按鍵，`Data`用來輸出日期，`Time`用來輸出時間，這是兩個分開的功能，默認是這樣寫：  
```yaml
  Date: {label`: 日期, send`: function, command`: date, option`: "yyyy-MM-dd"}  
  Time: {label`: 時間, send`: function, command`: date, option`: "HH:mm:ss"}  
```
同樣，可以等效地寫成這樣：  
```yaml
  Date:
    command: date
    label: "日期"
    option: "yyyy-MM-dd"
    send: function
  Time: 
    command: date
    label: "時間"
    option: "HH:mm:ss"
    send: function
```
兩個按鍵怎麼能一鍵輸出呢？  
我們新建一個這樣的按鍵：  
```yaml
  date_time:
    command: date
    label: time
    option: "yyyy-MM-dd  HH:mm:ss"
    send: function
```
這個按鍵的名稱是`date_time`，在鍵盤上顯示的標籤是`time`，它執行的是`command: date`命令，命令的參數是`option: "yyyy-MM-dd  HH:mm:ss"`。（我們通過`option`參數一次性輸出日期和時間）  

我們把新建的按鍵放到鍵盤中試試行不行。    
以標準的朙月拼音為例，完整的補丁內容：  
```yaml
#trime.custom.yaml
patch:
#新增`date_time`鍵
  "preset_keys/date_time":
    command: date
    label: time
    option: "yyyy-MM-dd  HH:mm:ss"
    send: function
#把`data_time`鍵放到預置26鍵鍵盤中（朙月拼音默認使用該鍵盤）
  "preset_keyboards/qwerty":
    ascii_mode: 0
    author: "osfans <waxaca@163.com>"
    height: 55
    keys: [{click: q, long_click: "!", swipe_up: 1}, {click: w, long_click: "@", swipe_up: 2}, {click: e, long_click: "#", swipe_up: 3}, {click: r, long_click: "$", swipe_up: 4}, {click: t, long_click: "%", swipe_up: 5}, {click: y, long_click: "^", swipe_up: 6}, {click: u, long_click: "&", swipe_up: 7}, {click: i, long_click: "*", swipe_up: 8}, {click: o, long_click: "(", swipe_up: 9}, {click: p, long_click: ")", swipe_up: 0}, {width: 5}, {click: a, long_click: select_all, swipe_down: Down, swipe_left: Left, swipe_right: Right, swipe_up: Up}, {click: s, long_click: "~", swipe_down: Page_Down, swipe_left: Home, swipe_right: End, swipe_up: Page_Up}, {click: d, long_click: "-", swipe_down: _}, {click: f, long_click: "+", swipe_down: "="}, {click: g, long_click: "\\", swipe_down: "|"}, {click: h, long_click: "[]", swipe_left: "[", swipe_right: "]"}, {click: j, long_click: "{}", swipe_left: "{", swipe_right: "}"}, {click: k, long_click: ":"}, {click: l, long_click: ";"}, {width: 5}, {click: Shift_L, composing: "'", send_bindings: true, width: 15}, {click: z, long_click: "`"}, {click: x, long_click: cut}, {click: c, long_click: copy}, {click: v, long_click: paste}, {click: b, long_click: date_time, swipe_up: Date}, {click: n, long_click: "\""}, {click: m, long_click: "'"}, {click: BackSpace, width: 15}, {click: Mode_switch, long_click: Menu, width: 15}, {click: Keyboard_symbols, long_click: Keyboard_number}, {click: ",", long_click: "<", paging: Page_Up}, {click: space, width: 30}, {click: ., has_menu: Page_Down, long_click: ">"}, {click: "/", long_click: "?"}, {click: Return, long_click: CommitComment, width: 15}]
    name: "預設26鍵"
    width: 10
```
在補丁中，我們添加了`data_time`功能鍵，又讓`b`鍵`{click: b, long_click: date_time, swipe_up: Date}`在長按時調用我們新建的功能鍵。  
重新部署後，`b`鍵的長按標籤由原來的`時間`變成了`time`，說明改動已經生效。這時長按`b`鍵，就可以一鍵輸出`日期+時間`了，大功告成。    

⚠️還有更簡單的做法是直接把`Time`的`option:`改為`"yyyy-MM-dd  HH:mm:ss"`。上面的做法雖然慢了點，但可以從中瞭解按鍵功能的新建與調用全過程。掌握這個方法，在後面切換新建附屬鍵盤的時候還會用到。  


####示例：讓按鍵帶上功能鍵底色    
當按鍵的`functional`屬性爲`true`時，就會顯示出功能鍵特有的底色（比如回車鍵和退格鍵）。  
假設要讓空格鍵也變爲功能鍵的底色，這樣就可以：  
```yaml
#trime.custom.yaml
patch:
  "preset_keys/space":
    repeatable: true  #長按重複
    functional: true  #使用功能鍵底色
    send: space
```

如果要讓整排數字鍵都變為功能鍵的底色呢？可以這樣：  
```yaml
#trime.custom.yaml
patch:
  "preset_keys/1":
    fuctional: true
    send: 1
  "preset_keys/2":
    fuctional: true
    send: 2
    #依此類推……，把34567890也這麼定義
    
```  
有一種情況要特別注意，在定義標點符號鍵時，`send`最好使用標點對應的英文名字（若直接使用標點符號可能會出錯）。  
比如逗號和句號可以這樣改：  
```yaml
#trime.custom.yaml
patch:
  "preset_keys/,":
    functional: true
    label: ","
    send: comma  #逗號
  "preset_keys/.":
    functional: true
    label: "."
    send: period  #句號
```
⚠️各種符號的英文名字，可以在[`schema.yaml`詳解](https://github.com/LEOYoon-Tsaw/Rime_collections/blob/master/Rime_description.md#七其它)的細項配置第七節中查到。  

##六、`preset_keyboards`  
預置的鍵盤佈局。
###參數含義：  
`default`   （標明按鍵佈局身份的唯一ID，不可重複）  
  - `name`:   #佈局名稱  
  - `author`:    #作者  
  - `ascii_mode`:   #鍵盤的默認狀態（`0`：中文；`1`英文）  
  - `width`:   #按鍵默認寬度（這裏指的是本佈局的默認寬度，可以在按鍵裡面單獨定義某個按鍵的寬度）  
  - `height`:   #每行的高度  
  - `keys`:   #按鍵排列順序  
    **\*每對{}括號代表一個按鍵，按從左到右、從上到下的順序排列。每行的寬度排滿`100`或雖然不足`100`但無法再容納一個按鍵時，轉到下一行繼續排列。**  

###佈局调用：  
`trime.yaml`已經內置了很多種鍵盤佈局，一般常用的輸入方案都可以自動匹配到合適的預置鍵盤。  
⚠️`"style/keyboards"`中默認設置了`.default`，就是用來自動匹配鍵盤佈局的。  

自動匹配的過程是這樣的：  
  - 如果輸入方案的`schema_id`可以找到對應的佈局`ID`，則直接使用這個佈局  
    比如倉頡五代的`schema_id`是`cangjie5`，在`trime.yaml`中剛好有`ID`爲`cangjie5`的鍵盤佈局，那就直接使用它。  
  - 如果匹配不了`ID`，那根據輸入方案的`speller/alphabet`所用的字符，匹配最合適的佈局方案  
    比如朙月拼音的`speller/alphabet`是`zyxwvutsrqponmlkjihgfedcba`，恰好使用了26個英文字母。那就自動套用`預設26鍵`鍵盤。  
  - 如果`ID`和`speller/alphabet`都匹配不到，就用默認的`預設26鍵`鍵盤。  

如果自動匹配的佈局不理想，還可以手動設定。如下面的示例。
####示例：指定朙月拼音使用36鍵鍵盤佈局  
36鍵鍵盤比26鍵的多了一排數字鍵，可以快捷輸入數字。  
上補丁：  
```yaml
#trime.custom.yaml
patch:
  "preset_keyboards/luna_pinyin/import_preset": qwerty0   #`預設36鍵`佈局的`ID`是`qwerty0`
```
如是即可。  

再看看，重新*部署*後，補丁融入`trime.yaml`之中，就被自動變為這種格式：  
```yaml
  luna_pinyin:
    import_preset: qwerty0
```
可以把這理解成：新建了一個`ID`是`luna_pinyin`的佈局，這個佈局引用了`qwerty0`的全部設定。  
這兩種是等效的寫法。  

⚠️如果這裡指定的鍵盤出錯了，就會自動調用`default`鍵盤。  

###佈局调整：  
鍵盤佈局就像積木一樣，是由各種功能組合&排列而成。  

先來看看按鍵是怎麼由一個個功能組合而成的：  

|No.|按鍵|功能|
|:---:|:---:|---|
|1|`{click: g}`|單擊時輸出`g`，沒有其它功能。|
|2|`{width: 5}`|這是一個空白鍵，佔用一定的寬度，沒有實際功能，只用於隔開相鄰的按鍵，形成特殊的效果。|
|3|`{click: space, width: 28}`|單擊輸出空格，按鍵加寬（到`28`）。|
|4|`{click: h, long_click: "'"}`|單擊輸出`h`，長按輸出`‘`撇號。|
|5|`{click: e, label: '水', long_click: '+'}`|單擊輸出`e`，在中文狀態時按鍵標籤是`水`，英文時標籤恢復成`e`，長按輸出`+`。用於倉頡鍵盤|
|6|`{click: v, long_click: ~, swipe_left: Date, swipe_right: Time}`|單擊輸出`v`，長按輸出`~`，左划輸出日期，右划輸出時間 。|
|7|`{click: Shift_L, composing: "'", send_bindings: true, width: 15}`|平時單擊輸出左上檔鍵，在打字過程中變為分詞符號`’`。按鍵加寬到`15`|
|8|`{click: '.', long_click: '>', has_menu: Page_Down}`|平時單擊輸出句點`.`，長按輸出`>`，打字出現候選項時，變為`向下翻頁鍵`。|
|9|`{click: ',', long_click: '<', paging: Page_Up}`|平時輸出`,`，長按輸出`<`，翻頁時變為`向上翻頁鍵`。|
|10|`{click: 0, long_click: ")", has_menu: DeleteCandidate, send_bindings: false}`|單擊輸出`0`，長按輸出`)`，打字出現候選時變為`刪詞鍵`。⚠️`send_bindings` （`true`：由前端處理按鍵；`false`：由librime內核處理按鍵，使key_binder生效。一般不需要這個選項，只在有特殊需求時使用）|
|11|`{click: "ㅎ" , ascii: g}`|單擊時輸出符號“ㅎ”，在英文狀態下輸出`g`|
||　　　　　　　　　　　　　　　　　　　　　　||

我們在`android_keys`和`preset_keys`中提及的觸發條件和按鍵，都可以按這種格式{when: name, when: name, when: name, ……}組合起來，還可以加上一部分的`property`（比如`width`和`label`）。基本上就是這樣來做組合了。  

⚠️如果指定的`name`在`android_keys`和`preset_keys`中都找不到，那就以文本的形式直接輸出（比如`{click: 你好}`，單擊該鍵時，就直接輸出「你好」）。在製作特殊符號鍵盤時，可能需要這種效果。  

按鍵造好了，再按一定的順序排列起來就成了佈局。  

####示例：給鍵盤添加刪詞功能  
對於使用`script_translator`的拼音類輸入方案，如果在打錯詞後，馬上按退格鍵刪除已經上屏的錯詞，可以使錯詞不被記錄到用戶詞典中。但是如果隔的時間太長，或者使用的是`table_translator`形碼方案，那就沒辦法這樣刪詞了。這時候就需要定製鍵盤來輔助我們進行刪詞。  

以朙月拼音為例，先看示意圖：  
<img src="http://imgsrc.baidu.com/forum/pic/item/24a0daf2b2119313910f6c0d62380cd790238d26.jpg" alt="添加刪除功能" width="620" height="585">  

具體做法請看補丁文件。（只要能在補丁中找出圖上的代碼，基本就能理解了）  
```yaml
#trime.custom.yaml
patch:
#1、讓朙月拼音使用36鍵鍵盤佈局
  "preset_keyboards/luna_pinyin/import_preset": qwerty0  
#2、給36鍵鍵盤佈局添加刪詞功能
  "preset_keyboards/qwerty0":
    ascii_mode: 0
    author: "osfans <waxaca@163.com>"
    height: 44
    keys: [{click: 1, long_click: "!"}, {click: 2, long_click: "@"}, {click: 3, long_click: "#"}, {click: 4, long_click: "$"}, {click: 5, long_click: "%"}, {click: 6, long_click: "^"}, {click: 7, long_click: "&"}, {click: 8, long_click: "*", has_menu: Left}, {click: 9, long_click: "(", has_menu: Right}, {click: 0, long_click: ")", has_menu: DeleteCandidate}, {click: q, long_click: _}, {click: w, long_click: "-"}, {click: e, long_click: "+"}, {click: r, long_click: "="}, {click: t, long_click: "|"}, {click: y, long_click: "\\"}, {click: u, long_click: "["}, {click: i, long_click: "]"}, {click: o, long_click: "{"}, {click: p, long_click: "}"}, {width: 5}, {click: a, long_click: select_all}, {click: s, long_click: Home}, {click: d, long_click: End}, {click: f, long_click: Page_Up}, {click: g, long_click: Page_Down}, {click: h, long_click: Left}, {click: j, long_click: Down}, {click: k, long_click: ":"}, {click: l, long_click: ";"}, {width: 5}, {click: Shift_L, composing: "'", send_bindings: true, width: 15}, {click: z, long_click: "`"}, {click: x, long_click: cut}, {click: c, long_click: copy}, {click: v, long_click: paste}, {click: b, long_click: "~"}, {click: n, long_click: "\""}, {click: m, long_click: "'"}, {click: BackSpace, width: 15}, {click: Mode_switch, long_click: Menu, width: 15}, {click: Keyboard_symbols, long_click: Keyboard_number}, {click: ",", long_click: "<", paging: Page_Up}, {click: space, width: 30}, {click: ., has_menu: Page_Down, long_click: ">"}, {click: "/", long_click: "?"}, {click: Return, long_click: CommitComment, width: 15}]
    name: "預設36鍵"
    width: 10
```
⚠️與PC版的Rime一樣，只能從用戶詞典中刪除詞組，若要刪除固態詞典中的詞組，請直接修改``dict.yaml``文件。  

####示例：新建一個副鍵盤  
步驟說明都寫在補丁裡面了。  
⚠️雖然部署後yaml文件會重新整理格式，但我們在編寫補丁時可以按自己更容易理解的格式來寫。
```yaml  
#trime.custom.yaml
patch:
#1、新建一個按鍵佈局xkey
  "preset_keyboards/xkey":  #佈局ID
    author: "xq"   #作者
    name: "數字+操作鍵"  #方便自己辨識的名字
    ascii_mode: 1 #默認進入英文狀態
    height: 44   #每行高度
    width: 11   #按鍵默認寬度（取所有按鍵中用得較多的寬度值，接下來就可以少寫一些width了）  
    keys:   #按鍵排列
      #第一行
      - {click: "#", long_click: cut}
      - {click: "%", long_click: copy}
      - {click: "@", long_click: paste}
      - {click: "+", width: 13}
      - {click: 7, width: 18}
      - {click: 8, width: 18}
      - {click: 9, width: 18}
      #第二行
      - {click: Page_Up}
      - {click: Up}
      - {click: Page_Down}
      - {click: "-", width: 13}
      - {click: 4, width: 18}
      - {click: 5, width: 18}
      - {click: 6, width: 18}
      #第三行
      - {click: Left}
      - {click: Tab}
      - {click: Right}
      - {click: "×", width: 13} 
      - {click: 1, width: 18}
      - {click: 2, width: 18}
      - {click: 3, width: 18}
      #第四行
      - {click: Home}
      - {click: Down}
      - {click: End}
      - {click: "÷", width: 13} 
      - {click: ",", width: 18}
      - {click: 0, width: 18}
      - {click: BackSpace, width: 18}
      #第五行
      - {click: Keyboard_default, long_click: Menu, width: 18}
      - {click: "±", width: 14.9} #如果上下的按鍵沒有嚴格對齊，可以微調寬度
      - {click: "=", width: 13}
      - {click: space, width: 18}
      - {click: ., width: 18}
      - {click: Return, width: 18}

#2、要在主鍵盤中調用它，就得新建一個功能鍵，來開啟這個ID爲xkey的鍵盤
  "preset_keys/Keyboard_xkey":   #按鍵ID
    label: 123    #按鍵標籤
    send: Eisu_toggle  #執行切換鍵盤命令
    select: xkey   #選擇xkey鍵盤
    
#3、把這個切換鍵盤的功能鍵放到主鍵盤中（以朙月拼音所用的預設26鍵鍵盤為例）
  "preset_keyboards/qwerty":
    name: "預設26鍵"
    ascii_mode: 0
    author: "osfans <waxaca@163.com>"
    height: 55
    width: 10
    keys: [{click: q, long_click: "!", swipe_up: 1}, {click: w, long_click: "@", swipe_up: 2}, {click: e, long_click: "#", swipe_up: 3}, {click: r, long_click: "$", swipe_up: 4}, {click: t, long_click: "%", swipe_up: 5}, {click: y, long_click: "^", swipe_up: 6}, {click: u, long_click: "&", swipe_up: 7}, {click: i, long_click: "*", swipe_up: 8}, {click: o, long_click: "(", swipe_up: 9}, {click: p, long_click: ")", swipe_up: 0}, {width: 5}, {click: a, long_click: select_all, swipe_down: Down, swipe_left: Left, swipe_right: Right, swipe_up: Up}, {click: s, long_click: "~", swipe_down: Page_Down, swipe_left: Home, swipe_right: End, swipe_up: Page_Up}, {click: d, long_click: "-", swipe_down: _}, {click: f, long_click: "+", swipe_down: "="}, {click: g, long_click: "\\", swipe_down: "|"}, {click: h, long_click: "[]", swipe_left: "[", swipe_right: "]"}, {click: j, long_click: "{}", swipe_left: "{", swipe_right: "}"}, {click: k, long_click: ":"}, {click: l, long_click: ";"}, {width: 5}, {click: Shift_L, composing: "'", send_bindings: true, width: 15}, {click: z, long_click: "`"}, {click: x, long_click: cut}, {click: c, long_click: copy}, {click: v, long_click: paste}, {click: b, long_click: Time, swipe_up: Date}, {click: n, long_click: "\""}, {click: m, long_click: "'"}, {click: BackSpace, width: 15}, {click: Mode_switch, long_click: Menu, width: 15}, {click: Keyboard_symbols, long_click: Keyboard_xkey}, {click: ",", long_click: "<", paging: Page_Up}, {click: space, width: 30}, {click: ., has_menu: Page_Down, long_click: ">"}, {click: "/", long_click: "?"}, {click: Return, long_click: CommitComment, width: 15}]
    
#我們通過長按符号鍵來開啟这个鍵盤。{click: Keyboard_symbols, long_click: Keyboard_xkey} 

#4、最後在style/keyboards中聲明一下我們要用到xkey這個鍵盤
  "style/keyboards":
    - .default
    - default
    - number
    - symbols
    - xkey  #style/keyboards不能只寫xkey一個，其它用到的鍵盤要照原樣抄過來，不然會出錯
```

副鍵盤就這樣做出來了。效果圖：  
<img src="http://imgsrc.baidu.com/forum/pic/item/eb61f058ccbf6c8156cb2f46bb3eb13531fa4087.jpg" alt="添加附屬鍵盤" width="620" height="387">    
⚠️如果是新建主鍵盤，則可以省略步驟2、3、4，因為trime可以根據鍵盤ID自動調用鍵盤。

##常見問題：補丁不生效？  
有幾種可能，請逐項排查：  
  - 沒有重新**部署**。  
  - 在`trime.custom.yaml`文件中寫了多個`patch:`。請刪除多餘的`patch:`，不管打了多少個補丁，只需要在文件開頭寫一個`patch:`。
  - 補丁格式錯誤，使修改無效。請檢查補丁文件中空格是否正確，是否誤用了\<tab>製表符，括號或引號是否配對，參數名稱的大小寫是否錯誤……。請務必理解必知必會中所說的內容。  
  - 沒有打補丁，而是直接在`trime.yaml`中做更改。部署時，`trime.custom.yaml`會覆蓋`trime.yaml`中的相關內容。如果`trime.custom.yaml`中已經定義了某項參數，再在`trime.yaml`中更改這個參數是無效的。  
  - 誤點了「回廠」菜單，使配置文件初始化了。⚠️回廠時請慎重操作，如果誤把自己修改過的配置文件初始化了，必須從頭開始配置。  
  - 由於存在多個配色及佈局方案，請確認所修改的方案**ID**，不要改到其它方案去了。   

再強調一下，哪怕是一個空格出錯了，也有可能會使一大片的補丁失效。對於初學者來說，修改補丁文件時要格外小心。  
如果實在找不出問題所在，也可以複製這裡的示例補丁（這裡的補丁都已經驗證過了），先瞭解補丁是如何生效的，再回頭對比一下自己的補丁錯在哪裡了。  

最後，因為部署時會把`trime.custom.yaml`的內容合併到`trime.yaml`中，所以如果在調試的過程中刪除了`trime.custom.yaml`中的某項設置，為了確保`trime.yaml`中不會殘留錯誤信息，最好將`trime.yaml`回廠。  另外如果安裝了新版本的同文輸入法，也可以將`trime.yaml`回廠一次，這樣就不會錯過新功能了（如果您從頭到尾都是在`trime.yaml`中做修改，則無法享受到這種便利）。  


僅供參考，歡迎指正。  