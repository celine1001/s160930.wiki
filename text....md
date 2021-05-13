* 텍스트가 넘어갈 때 ...

한 줄 일 경우
````
p{display:block;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;}
````
여러 줄 일 경우
````
p{
 display: -webkit-box;
display: -ms-flexbox;
display: box;
max-height:44px;
overflow:hidden;
vertical-align:top;
text-overflow: ellipsis;
white-space: normal; 
word-break:break-all;
word-wrap: break-word; 
-webkit-box-orient:vertical;
-webkit-line-clamp:2;
}
````
