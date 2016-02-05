#簡易索引  

- 安裝完成後，需要***[添加輸入方案](http://imgsrc.baidu.com/forum/pic/item/e66c81ec08fa513d9ea5850b3b6d55fbb3fbd938.jpg)***，方能使用。
- 若要配置方案及界面，可按下面`表1`查找相關教程  
- **若要系統學習Rime的相關知識，請點[這裏](https://github.com/rime/home/wiki)，前往Rime的Wiki主頁。**

`表1: Rime文件分佈、作用及相關教程`  

文件&文件夾| |作用及相關教程
------|------|------|------
<詞典名>.userdb|用戶詞典文件夾|存儲用戶輸入習慣。系統生成，無需更改
fonts|自定義字體文件夾(可選)|用於改變界面字體。將個性化的字體存放於此文件夾中，再在trime.yaml中調用。
opencc|簡繁轉換組件(可選)|簡繁轉換。用法參考[這裏](https://github.com/LEOYoon-Tsaw/Rime_collections/blob/master/Rime_description.md#五simplifier)
sync|同步文件夾|備份方案&詞庫及相關配置文件，導出的用戶詞典也存放在此處。詳見[同步用戶資料](https://github.com/rime/home/wiki/UserGuide#同步用戶資料) （系統生成，無需更改）
custom_phrase.txt|自定義短語(可選)|存儲少量的固定短語等數據。具體用法可參考[這裏](https://github.com/rime/brise/blob/master/preset/luna_pinyin.schema.yaml#L81)
default.yaml<br>default.custom.yaml|全局設定<br>全局設定的補丁|**Rime各個平臺通用的全局參數**（功能键定义、按键捆绑、方案列表、候选条数……）。參考[定製指南](https://github.com/rime/home/wiki/CustomizationGuide#定製指南)
essay.txt|八股文(可選)|提供統一的詞彙及詞頻信息，供輸入方案使用。由官方發佈更新，無需更改。[這裏](https://github.com/rime/home/wiki/RimeWithSchemata#八股文)是八股文的詳細說明
installation.yaml|安裝信息|保存安裝ID用以區分不同來源的備份數據。參見[同步用戶資料](https://github.com/rime/home/wiki/UserGuide#同步用戶資料)
<方案標識>.schema.yaml<br><方案標識>.custom.yaml |輸入方案定義<br>輸入方案補丁|**跟輸入方案相關的設定**。[詳解輸入方案](https://github.com/rime/home/wiki/RimeWithSchemata#詳解輸入方案)<br>[schema.yaml詳解](https://github.com/LEOYoon-Tsaw/Rime_collections/blob/master/Rime_description.md#schemayaml-詳解)
<方案標識>.dict.yaml<br><方案標識>.<分詞庫名>.dict.yaml|輸入方案詞典<br>分詞庫|**詞庫**（包含詞條、編碼、構詞碼、權重等信息）。[碼表與詞典](https://github.com/rime/home/wiki/RimeWithSchemata#碼表與詞典)<br>[dict.yaml詳解](https://github.com/LEOYoon-Tsaw/Rime_collections/blob/master/Rime_description.md#dictyaml-詳解)
<方案標識>.prism.bin<br><詞典名>.table.bin<br><詞典名>.reverse.bin|Rime棱鏡<br>Rime固態詞典<br>Rime反查詞典|編譯輸入方案所生成的二進制文件。系統生成，無需更改
symbols.yaml|擴充的特殊符號|提供了比default.yaml更爲豐富的特殊符號，以供輸入方案調用。直接在schema中[調用](https://github.com/rime/brise/blob/master/preset/luna_pinyin.schema.yaml#L101)。由官方發佈更新，一般不改
trime.yaml<br>trime.custom.yaml|同文平臺設定<br>同文平臺設定的補丁|**定義鍵盤配色、佈局、樣式等**。可參考[trime.yaml註釋](https://github.com/osfans/trime/blob/develop/assets/rime/trime.yaml)
user.yaml|用戶狀態信息|主要用来记忆当前方案。系統生成，無需更改
