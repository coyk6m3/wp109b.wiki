<!DOCTYPE html>
<html>
<body>

<h2>The src Attribute</h2>
<p>HTML images are defined with the img tag, and the filename of the image source is specified in the src attribute:</p>

<img src="img_girl.jpg" width="500" height="600">
<pre>
大小通常不改圖片會跑掉
想要雙影號顯現出來就加單影號
</pre>

<p style="color:red;">This is a red paragraph.</p>
<pre>
可以打顏色也可以打色號EX:#ff0000紅色
                         R G B
<pre/>                         

</body>
</html>

<!DOCTYPE html>
<html>
<body>
<hr/>
<h2>HTML Paragraph</h2>
<p>
This paragraph
contains a lot of lines
in the source code,
but the browser 
ignores it.
</p>

<p>
This paragraph
contains      a lot of spaces
in the source     code,
but the    browser 
ignores it.
</p>

<pre>
中間很多打空格也不會顯現出來
加空白打& nbsp;(&和n之間沒有空格)
打沒有結束標記的最好加斜線
<pre/>
<p>
The number of lines in a paragraph depends on the size of the browser window. If you resize the browser window, the number of lines in this paragraph will change.
</p>

</body>
</html>

<hr/>
<h2>HTML Style</h2>
<!DOCTYPE html>
<html>
<head>
<style>
p {
  margin: 20px;
  border: 2px solid powderblue;
  padding: 30px;
}
body {background-color: rgba(255,80,80,0.1);}
h1   {color: #ffaa00;}
p    {color: green;}

</style>
</head>
<body>
<pre>
從外到內 margin border padding
body {background-color: rgba(255,80,80,0.1);}
h1   {color: #ffaa00;}
p    {color: green;}
可以套用全部

     R   G  B
rgba(255,80,80,0.1)
   ^透明度       ^透明度
</pre>

<h3>This is a heading</h3>
<p>I am normal</p>
<p style="color:red;">I am red</p>
<p style="color:blue;">I am blue</p>
<p style="font-size:50px;">I am big</p>


</body>
</html>
