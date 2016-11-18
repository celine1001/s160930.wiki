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
 margin-top:1px;
 max-height:80px;
 overflow:hidden;
 vertical-align:top;
 text-overflow: ellipsis;
 word-break:break-all;
 -webkit-box-orient:vertical;
 -webkit-line-clamp:3;
}
````
