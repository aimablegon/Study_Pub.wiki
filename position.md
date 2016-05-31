####position 종류

1. static = 기본 디폴트 상태, 포지션을 설정하지 않으면 이 상태가 기본상태이다.
> 반응형 웹에서 포지션이 선언되었던 것들을 기본 값으로 돌릴 때, 사용한다.

2. relative = 현재 위치로 부터 상대적으로 움직인다.(마진하고는 틀리다.)
> 현재위치로부터 쏜다. 
>> 위치는 그대로 있지만 디스플레이상에서만 위치변동된 것처럼 보인다.
>>> 유체이탈의 상태, 현재위치는 보존되있는 상태.

3. absolute = 현재위치와 상관없이 절대적으로 움직인다.
> 자기 위치 없다.(float와 비슷) → 현재 위치 자체가 없다고 보면 된다.
>> 아무곳이나 다 갈 수 있고, 자기보다 위에 있는 엘리먼트 영향 안받는다.
>>> 지정된 위치에서 시작된다.
>>>> 게임에서 텔레포트 같은 느낌.
>>>>> margin:0 auto;로 되어있을 때 사용 불가하다.

4. fixed = absolute처럼 절대적이지만 고정적이다.
> 부모자식간의 관계성이 성립이 안되며, 브라우저 자체가 부모로써 브라우저를 따라간다.


#### position 속성

1. top
2. right
3. bottom
4. left
5. z-index = 포토샾에서의 레이어 쌓이는 순서처럼, 인덱스의 수가 높을수록 위에 쌓여 화면에 보인다.
> 그룹 안에 인덱스의 숫자가 높아도 상위에 있는 그룹을 이길 순 없다.
>> 포지션이 선언되어 있어야 사용이 가능하다.



a) relative에서 사용시
> ex)top:10px이라고 한다면 위에서 아래쪽으로 10px 밀어낸다.
>> 기준점에서 밀어낸다는 느낌.
>>> 현재 위치에서 밀어낸다는 느낌.

b) absolute에서 사용시
> ex)top:10px;이라고 한다면 위에서 아래쪽으로 10px 떨어진다.
>> 좌표값을 기준으로 10px 밀어낸다는 느낌.





######부모와 자식간의 관계

* 나보다 상위의 부모되는 요소에 position(:relative;/:absolute; 둘중 어느것도 상관없다.)이 선언되어 있으면 부모자식간의 관계로 연결시켜준다.

> fixed를 부모로 쓰고 그 안의 아들요소를 relative나 absolute로 사용 가능 하지만 그반대는 안된다.

>> ````
<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Document</title>
    <style>
        .wrapper{border:1px #F00 solid; width:600px; height:600px; position:relative;}
        .wrap{width: 500px; height: 500px; border:1px #F00 solid;}
        .box{width: 200px; height: 220px; border:1px #F00 solid; position:absolute;}
    </style>
</head>
<body>
    <div class="wrapper">
        <div class="wrap">
            <div class="box"></div>
        </div>
    </div>
</body>

</html>
````
