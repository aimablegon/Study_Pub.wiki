##### display 종류

1. block = 대표태그 div
> 레이아웃적 요소를 꾸밀 수 있다.
>> width, height, margin, padding  다 먹힌다.

2. inline = 대표태그 span
> 디자인적 요소를 꾸밀 수 있다.
>> width, height, margin, padding 안먹힌다.
>>> `body{text-align:right/left/center;}` 인라인 요소 정렬가능하다.

3. inline-block = 대표태그 img/ input/ buttom
> inline과 block의 장점을 섞어 놓은 것이다.
>> width, height, margin, padding 값 먹히고, 스타일적 요소들을 꾸며준다(정렬가능).
>>> 이거 때문에 float쓰는거 많이 줄었다고 샘이 말씀하심.

4. list-item = 대표태그 ul/ ol/ li/ dl/ dt/ dd
> ````  
li{list-style:none;}
    li{display:block; list-style:disc;}
    /*이렇게 쓰면 disc가 안나옴
    그래서 
    li{display:list-item; list-style:disc;}
    로 사용한다.*/ ````

5. table = 대표태그 table
> table-cell을 여러개 할 땐, table로 감싸준다.

6. table-cell = 대표태그 th/ td
> 테이블의 칸을 만든다.
>> vertical과 관련있다.
>>> 한 영역이 다른 영역을 침범하지 않고 사용가능하다.
>>>> 단독으로 사용가능하다.






* ie css 핵
> ie css 핵이라고 구글에 검색해봐.












