예시: http://offeng.dangi.co.kr/promotion/entrant
````
<div>
 <input type="text" id="textFile1_1" name="textFile" class="text full" placeholder="선택된 파일 없음" readonly />
 <span class="select_file">
  <input type="file" name="file1_1" id="frm1_1" onchange="setFilePath1_1();"/>
 </span>
</div>
````

````
input[type="text"]{width:211px;padding:16px 10px;border:1px solid #000;font-size:16px;color:#8f8f8f;font-weight:bold;}
.select_file{display:inline-block;overflow:hidden;position:relative;width:113px;height:53px;vertical-align:middle;border:1px solid #000;background:url('') no-repeat center top;cursor:pointer;}
.select_file input[type="file"]{position:absolute;top:0;right:0;height:50px;margin:3px 0 0;font-size:13px;cursor:pointer;opacity:0;}
````
