透過以下的教學可以了解如何運用github來當網頁伺服器建立簡易短網址網頁

# 開始前
建議先了解關於github page及json的基本使用，可參考[https://pages.github.com/](https://pages.github.com/)、[https://developer.mozilla.org/zh-TW/docs/Learn/JavaScript/Objects/JSON](https://developer.mozilla.org/zh-TW/docs/Learn/JavaScript/Objects/JSON)

# 開始製作
1. 到sk5short-one github主頁，點Use this template按鈕
2. 選取你的帳號或組織(Owner)
3. 輸入repo name(將可能影響縮短後的連結名稱)
4. 免費github帳戶需選擇public
5. create from template
6. 用文字編輯器修改`index.html`
7. 短連結設定
找到：

```javascript
let book = {
  'test' : 'https://www.sk5s.cyou/'
}
```
變數book儲存所有短語所對應到的轉址連結
例如：`'test' : 'https://www.sk5s.cyou/',`代表訪問 `.../index.html?r=test` ，會自動用javascript轉址到`https://www.sk5s.cyou/`，網址理論上可以自由增加。

8. 修改預設連結
找到：

```javascript
let defaultLink = 'https://www.sk5s.cyou/'
```
將括號中的字換成您想要的預設連結，連結錯誤(短語找不到)將會轉到預設連結

9. commit
10. 從橫的導覽列到Setting -> Pages，source選擇main，save
11. 複製上方顯示的提示連結 ` Your site is ready to be published at ...`，直接前往會被轉至預設連結
12. 假設book設定為
```javascript
let book = {
  'test' : 'https://www.sk5s.cyou/',
  'hcsc' : 'https://hcsc-25th.github.io/',
  'youtube' : 'https://www.youtube.com/'
}
```
- 前往 `{步驟11取得的網址}?r=test`，將會轉址到`https://www.sk5s.cyou/`
- 前往 `{步驟11取得的網址}?r=hcsc`，將會轉址到`https://hcsc-25th.github.io/`
- 前往 `{步驟11取得的網址}?r=youtube`，將會轉址到`https://www.youtube.com/`

完成啦