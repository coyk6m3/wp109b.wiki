# 報告

## 個人網頁

1. 參考一些W3School範例
2. 上一張下一張功能求助朋友
3. 版面設計自己純手工打造

## 網頁介紹

這四隻倉鼠是我和我的室友們養的，一人一隻，做成網頁這樣我想看的時候隨時可以看他們

```
<script>
  // 初始圖片的檔案名稱
  var x =13;
  // 切換上一張圖片的函數
  function prev() {
    var ele = document.getElementById('img');
    if(x == 13) {
      ele.src = '17.jpg';
      x = 17;
    } 
    else {
      x--;
      ele.src = x + '.jpg';
    }
  }
  // 切換下一張圖片的函數
  function next() {
    var ele = document.getElementById('img');
    if(x == 17){
      x = 13;
      ele.src = '13.jpg';
    } 
    else {
      x++;
      ele.src = x + '.jpg';
    }
  }
</script>
```
1. 使用 document.getElementById 取得圖片的區塊
2. 將圖片按照順序編號，例如：11.jpg, 12.jpg
3. 實際邏輯如下：
> 按下下一張的按鈕時，判斷x的值，如果x等於最後一張的編號，則跳到第一張，並將x設為第一張圖片的編號
否則將x設為下一個編號

> 按下上一張的按鈕時，判斷x的值，如果x等於第一張的編號，則跳到最後一張，並將x設為最後一張圖片的編號
否則將x設為上一個編號
4. 依據上述的邏輯，決定要顯示的圖片編號後，即可使用 `ele.src = x + '.jpg'`設定img標籤的url，正確的顯示在畫面上

## 參考資料

程式碼(html/css)： https://www.w3schools.com

相簿輪播功能求助有相關經驗的人