透過以下的教學可以了解如何運用degit來建立基礎檔案

# 開始前

建議先了解關於json及Node.js的基本使用，可參考[https://developer.mozilla.org/zh-TW/docs/Learn/JavaScript/Objects/JSON](https://developer.mozilla.org/zh-TW/docs/Learn/JavaScript/Objects/JSON)、[https://nodejs.org/en/](https://nodejs.org/en/)。

# 開始製作
1. 安裝Node.js，可從[https://nodejs.org/en/](https://nodejs.org/en/)下載，或用nvm安裝。
2. 打開命令提示字元(或cygwin、bash、powershell)可以透過指令來執行指令的程式。
3. 輸入 `npm -v` 後按Enter，如顯示出版本號則可以確認npm已安裝。
4. 切換目錄到要下載sk5short-one的資料夾，通常用 `cd [要切換的目錄路徑]` 可以切換。
5. 輸入 `npx degit sk5s/sk5short-one` 或指定特定版本 `npx degit sk5s/sk5short-one#v1.1.0` 。
6. 用文字編輯器修改index.html
7. 短連結設定 找到：
```
let book = {
  'test' : 'https://sk5s.cyou/'
}
```
變數book儲存所有短語所對應到的轉址連結 例如：`'test' : 'https://sk5s.cyou/',`代表訪問 `.../index.html?r=test` ，會自動用javascript轉址到`https://sk5s.cyou/`，網址理論上可以自由增加。

8. 修改預設連結 找到：
`let defaultLink = 'https://sk5s.cyou/'`
將括號中的字換成您想要的預設連結，連結錯誤(短語找不到)將會轉到預設連結

9. 假設book設定為
```
let book = {
  'test' : 'https://sk5s.cyou/',
  'hcsc' : 'https://hcsc-25th.github.io/',
  'youtube' : 'https://www.youtube.com/'
}
```
- 前往 `{能訪問index.html的網址}?r=test`，將會轉址到`https://sk5s.cyou/`
- 前往 `{能訪問index.html的網址}?r=hcsc`，將會轉址到`https://hcsc-25th.github.io/`
- 前往 `{能訪問index.html的網址}?r=youtube`，將會轉址到`https://www.youtube.com/`

10. 將index.html上傳到網路伺服器上面(README等檔案可以不用上傳)

完成啦