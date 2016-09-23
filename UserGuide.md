#簡易索引  

★新手推薦視頻：[【入門】添加方案][0.4]，[【進階】製作Emoji濾鏡][0.5]    
- 請從[這裡][0.0]下載最新版的同文輸入法。  
- 安裝完成後，需要[添加輸入方案][0]，方能使用。
- [東風破(Brise)][0.1]——收錄了各種輸入方案(拼音、雙拼、五筆、註音、倉頡、以及常見的方言方案)。可以下載[Brise方案集][0.2](约6.7M)，再從中選取所需的schema及dict文件，並按上面的方法添加到同文輸入法中。(更多開源輸入方案，[請點這裏獲取][0.3])
- 若要配置輸入法（鍵盤佈局、配色、樣式及各種特色功能），可參考[`trime.yaml`詳解][14]。  
- 所有可能會用到的教程，基本上都可以從下面的`表1`找到。  
- 若要系統學習Rime的相關知識，請前往[Rime的Wiki主頁][1]。

`表1: Rime文件分佈、作用及相關教程`  

|文件&文件夾|作用及相關教程|
|------|------|
|:file_folder:`<詞典名>.userdb`|<u>用戶詞典</u>：存儲用戶輸入習慣。(系統生成，無需更改)|
|:file_folder:`fonts`|<u>自定義字體(可選)</u>：用於改變界面字體。將個性化的字體存放於此文件夾中，再在`trime.yaml`中調用，示例：[更改界面字體][2]|
|:file_folder:`opencc`|<u>簡繁轉換組件(可選)</u>：簡繁轉換。用法參考[這裏][3]|
|:file_folder:`sync`|<u>同步文件夾</u>：備份方案&詞庫及相關配置文件，導出的用戶詞典也存放在此處。詳見[同步用戶資料][4]。(系統生成，無需更改)|
|:page_facing_up:`custom_phrase.txt`|<u>自定義短語(可選)</u>：存儲少量的固定短語等數據。具體用法可參考[這裏][5]與[這裏][5.1]|
|:page_facing_up:`default.yaml`<br>:page_facing_up:`default.custom.yaml`|<u>全局設定及其補丁文件</u>：Rime各個平臺通用的***全局參數*** (功能鍵定義、按鍵捆綁、方案列表、候選條數……)。請參考[定製指南][6]|
|:page_facing_up:`essay.txt`|<u>八股文(可選)</u>：提供統一的詞彙及詞頻信息，供輸入方案使用。由官方發佈更新，無需更改。[這裏][7]是八股文的詳細說明|
|:page_facing_up:`installation.yaml`|<u>安裝信息</u>：保存安裝ID用以區分不同來源的備份數據，也可以在此處設定同步位置。詳見[同步用戶資料][8]|
|:page_facing_up:`<方案標識>.schema.yaml`<br>:page_facing_up:`<方案標識>.custom.yaml `|<u>輸入方案定義及其補丁文件</u>：輸入方案的***設定***。可參考[詳解輸入方案][9] 以及 [`schema.yaml`詳解][10]|
|:page_facing_up:`<詞典名>.dict.yaml`<br>:page_facing_up:`<詞典名>.<分詞庫名>.dict.yaml`|<u>輸入方案詞典及其分詞庫</u>：輸入方案所使用的***詞典***(包含詞條、編碼、構詞碼、權重等信息)。詳見[碼表與詞典][11] 以及 [`dict.yaml`詳解][12]|
|:page_facing_up:`<方案標識>.prism.bin`<br>:page_facing_up:`<詞典名>.table.bin`<br>:page_facing_up:`<詞典名>.reverse.bin`|分別爲<u>Rime棱鏡</u>、<u>Rime固態詞典</u>和<u>Rime反查詞典</u>。是編譯輸入方案所生成的二進制文件。⚠️注意：不要把電腦上的`bin`文件拷貝到手機上用，不能兼容！請讓手機自己部署生成`bin`文件。|
|:page_facing_up:`symbols.yaml`|<u>擴充的特殊符號</u>：提供了比`default.yaml`更爲豐富的特殊符號，可直接在schema中[調用][13]。由官方發佈更新，一般不改|
|:page_facing_up:`trime.yaml`<br>:page_facing_up:`trime.custom.yaml`|<u>同文平臺設定及其補丁文件</u>：定義鍵盤***配色、佈局、樣式等***。可參考[`trime.yaml`詳解][14]|
|:page_facing_up:`user.yaml`|<u>用戶狀態信息</u>：主要用來記憶當前方案。系統生成，無需更改|
|　　　　　　　　　　　　　　　　　|  |

⚠️上面有些鏈接引用了頁內標題，有時候會由於網速或其它原因而不能自動跳轉，請根據鏈接地址尾部的#井號內容定位到指定的標題。  

[0.0]:https://github.com/osfans/trime/releases  
[0]:http://imgsrc.baidu.com/forum/pic/item/e66c81ec08fa513d9ea5850b3b6d55fbb3fbd938.jpg
[0.1]:https://github.com/rime/brise
[0.2]:https://github.com/rime/brise/archive/master.zip
[0.3]:https://github.com/osfans/rime-tool
[0.4]:http://v.qq.com/page/o/z/q/o03023rmczq.html
[0.5]:http://v.qq.com/page/g/s/n/g03242oxqsn.html
[1]:https://github.com/rime/home/wiki
[2]:https://github.com/osfans/trime/wiki/trime.yaml詳解#示例更改界面字體
[3]:https://github.com/rime/home/wiki/CustomizationGuide/0dd06383528e7794013815c1b12c32ec8647ef56#%E4%B8%80%E4%BE%8B%E5%AE%9A%E8%A3%BD%E7%B0%A1%E5%8C%96%E5%AD%97%E8%BC%B8%E5%87%BA
[4]:https://github.com/rime/home/wiki/UserGuide#同步用戶資料
[5]:https://github.com/rime/brise/blob/master/preset/luna_pinyin.schema.yaml#L81_L87
[5.1]:https://github.com/rime/brise/blob/master/preset/luna_pinyin.schema.yaml#L49
[6]:https://github.com/rime/home/wiki/CustomizationGuide#定製指南
[7]:https://github.com/rime/home/wiki/RimeWithSchemata#八股文
[8]:https://github.com/rime/home/wiki/UserGuide#同步用戶資料
[9]:https://github.com/rime/home/wiki/RimeWithSchemata#詳解輸入方案
[10]:https://github.com/LEOYoon-Tsaw/Rime_collections/blob/master/Rime_description.md#schemayaml-詳解
[11]:https://github.com/rime/home/wiki/RimeWithSchemata#碼表與詞典
[12]:https://github.com/LEOYoon-Tsaw/Rime_collections/blob/master/Rime_description.md#dictyaml-詳解
[13]:https://github.com/rime/brise/blob/master/preset/luna_pinyin.schema.yaml#L101
[14]:https://github.com/osfans/trime/wiki/trime.yaml詳解