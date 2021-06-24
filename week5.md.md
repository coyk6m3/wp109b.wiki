# 3/26上課筆記
JavaScript
把一個字串塞進去
隱藏 顯示
```
document.getElementById 取得節點
```
```
ex
<html>
<body>

<h2>What Can JavaScript Do?</h2>

<p>JavaScript can change HTML attribute values.</p>

<p>In this case JavaScript changes the value of the src (source) attribute of an image.</p>

<button onclick="document.getElementById('myImage').src='pic_bulbon.gif'">Turn on the light</button>/*點這個按鈕顯示的圖*/

<img id="myImage" src="pic_bulboff.gif" style="width:100px"/*一開始顯示的圖*/

<button onclick="document.getElementById('myImage').src='pic_bulboff.gif'">Turn off the light</button>/*點這個按鈕顯示的圖*/

</body>
</html>
```

程式碼來源:https://www.w3schools.com/js/tryit.asp?filename=tryjs_intro_lightbulb