* 텍스트가 넘어갈 때 ...

한 줄 일 경우
````
p{display:block;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;}
````
여러 줄 일 경우
````
p{
 display: block;
    line-height: 150%;
    display: -webkit-box;
    -webkit-box-orient: vertical;
    -webkit-line-clamp: 2;
    align-self: stretch;
    overflow: hidden;
}

{display: -webkit-box;-webkit-box-orient: vertical;-webkit-line-clamp: 3;align-self: stretch;overflow: hidden;}
````
