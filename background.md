* background는 배경을 말한다. 

* "background:값, 색상, 선의종류등등 ;" 으로 적는다.
> 그러나, 단독으로 보다 background-***이런식으로 쓴다.

#####background의 종류
1.background-image:url(파일 위치); = 백그라운드에 이미지 넣기

2.background-color: 색상; = 백그라운드에 색상 넣기
> red라는 컬러를 16진수로 바꾼것이 `#000000`
>> `#000000 이것을  이진수로 바꾼것이 #000`

3.background-position: 값;
> :x축 위치 y축위치;(음수 양수 다 가능하다.)

> :center center;(가운데로 온다.)

> :left bottom;(왼쪽, 오른쪽, 위쪽 아래쪽으로 표시가능하다.)
		    
> :70% 30%; (퍼센트로 가능하다)
		     
>:center bottom 20px;(x는 센터 y는 아래서 20떨어져 있음을 이야기 한다)

>> 이미지에만 적용 가능

4.background-repeat:값;
>:no-repeat;(한번만, 반복안한다.)	
		  
> :repeat-x;(가로로 반복해서 사용한다.)
		   
> :repeat-y(세로로 반복해서 사용한다.)
		
5.background-size:값;
> :width값 heigth;
		 
> :cover; (가로값과 세로값 중 짧은 쪽의 사이즈를 맞춘다.)
		
> :contain;(가로값과 세로값 중 긴 쪽의 사이즈를 맞춘다.)

6.background-attachment = 백그라운드를 고정시켜주는거 



* 두 태그를 같이 변경시키고 싶을땐 ','컴마로 표시해서 연결시켜준다.
> `html,body{height: 100%;}`



#####백그라운드 영역에서 이미지 안보일때
1. 영역선택이 잘 되어있는지 확인(img링크)
2. 영역설정이 잘 되어있는지 확인(width값)



######*background color는 
``
.mainBgColor {background-color:#F00 !important;}
.subBgColor {background-color:#F00 !important;}
``
/*캐스캐이딩때문에*/

> 속성값으로 안쓰고 아이디로 쓰면 아이디는 한 페이지 밖에 쓸수 없기 때문에 클라스로 주는 것이다. 클라스로 주어도 캐스캐이딩에서 밀려나기 때문에 imporant를 준다.
>> 이럴때 important 사용하는거.