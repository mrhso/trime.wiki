#簡易索引  
- 請從[Google Play][0.00]或者[這裡][0.01]下載最新版的同文輸入法。  
- 安裝完成後，可能需要[添加輸入方案][0]，方能使用。
- [東風破(Brise)][0.1]——收錄了各種輸入方案(拼音、雙拼、五筆、註音、倉頡、以及常見的方言方案)。請參考東風破的[使用說明][0.2]，下載輸入方案所對應的schema及dict文件，並按上面的方法添加到同文輸入法中。(更多開源輸入方案，[請點這裏獲取][0.3])
- 若要配置輸入法（鍵盤佈局、配色、樣式及各種特色功能），可參考[`trime.yaml`詳解][14]。  
- 更多教程，可以從下面的`表1`找到。  
- 若要系統學習Rime的相關知識，請前往[Rime的Wiki][1]。

`表1: Rime文件分佈、作用及相關教程`  

|文件&文件夾|作用及相關教程|
|------|------|
|:file_folder:`<詞典名>.userdb`|<u>用戶詞典</u>：存儲用戶輸入習慣。(系統生成，無需更改)|
|:file_folder:`fonts`|<u>自定義字體(可選)</u>：用於改變界面字體。將個性化的字體存放於此文件夾中，再在`trime.yaml`中調用，示例：[更改界面字體][2]|
|:file_folder:`opencc`|<u>簡繁轉換組件(可選)</u>：簡繁轉換。用法參考[這裏][3]|
|:file_folder:`sync`|<u>同步文件夾</u>：備份方案&詞庫及相關配置文件，導出的用戶詞典也存放在此處。詳見[同步用戶資料][4]。(系統生成，無需更改)|
|:page_facing_up:`custom_phrase.txt`|<u>自定義短語(可選)</u>：存儲少量的固定短語等數據。配置步驟：①[新建短語翻譯器][5.1] ②[配置翻譯器][5] ③往custom_phrase.txt添加自定義短語 （[樣例文件][5.2]）|
|:page_facing_up:`default.yaml`<br>:page_facing_up:`default.custom.yaml`|<u>全局設定及其補丁文件</u>：Rime各個平臺通用的***全局參數*** (功能鍵定義、按鍵捆綁、方案列表、候選條數……)。請參考[定製指南][6]|
|:page_facing_up:`essay.txt`|<u>八股文(可選)</u>：提供統一的詞彙及詞頻信息，供輸入方案使用。由官方發佈更新，無需更改。[這裏][7]是八股文的詳細說明|
|:page_facing_up:`installation.yaml`|<u>安裝信息</u>：保存安裝ID用以區分不同來源的備份數據，也可以在此處設定同步位置。詳見[同步用戶資料][8]|
|:page_facing_up:`<方案標識>.schema.yaml`<br>:page_facing_up:`<方案標識>.custom.yaml `|<u>輸入方案定義及其補丁文件</u>：輸入方案的***設定***。可參考[詳解輸入方案][9] 以及 [`schema.yaml`詳解][10]|
|:page_facing_up:`<詞典名>.dict.yaml`<br>:page_facing_up:`<詞典名>.<分詞庫名>.dict.yaml`|<u>輸入方案詞典及其分詞庫</u>：輸入方案所使用的***詞典***(包含詞條、編碼、構詞碼、權重等信息)。詳見[碼表與詞典][11] 以及 [`dict.yaml`詳解][12]|
|:page_facing_up:`<方案標識>.prism.bin`<br>:page_facing_up:`<詞典名>.table.bin`<br>:page_facing_up:`<詞典名>.reverse.bin`|分別爲<u>Rime棱鏡</u>、<u>Rime固態詞典</u>和<u>Rime反查詞典</u>。是編譯輸入方案所生成的二進制文件。⚠️注意：不要把電腦上的`bin`文件拷貝到手機上用，不能兼容！請讓手機自己部署生成`bin`文件。|
|:page_facing_up:`symbols.yaml`|<u>擴充的特殊符號</u>：提供了比`default.yaml`更爲豐富的特殊符號，可直接在schema中[調用][13]。由官方發佈更新，一般不改|
|:page_facing_up:`trime.yaml`<br>:page_facing_up:`trime.custom.yaml`|<u>同文平臺設定及其補丁文件</u>：定義鍵盤***配色、佈局、樣式等***。可參考[`trime.yaml`詳解][14]|
|:page_facing_up:`user.yaml`|<u>用戶狀態信息</u>：用來保存當前所使用的方案和主題ID，以及各種開關的狀態。系統生成，無需更改|
|　　　　　　　　　　　　　　　　　|  |

[0.00]:https://play.google.com/store/apps/details?id=com.osfans.trime
[0.01]:https://github.com/osfans/trime/releases  
[0]:http://imgsrc.baidu.com/forum/pic/item/e66c81ec08fa513d9ea5850b3b6d55fbb3fbd938.jpg
[0.1]:https://github.com/rime/brise
[0.2]:https://github.com/rime/brise/blob/master/README.md#phonetic-based-input-methods
[0.3]:https://github.com/osfans/rime-tool
[1]:https://github.com/rime/home/wiki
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
[13]:https://github.com/rime/rime-luna-pinyin/blob/master/luna_pinyin.schema.yaml#L100-L101
[14]:https://github.com/osfans/trime/wiki/trime.yaml詳解