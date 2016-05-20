* tr = 테이블로우 (가로줄)

* th = 제목

* td = 테이블데이터 (한칸 한칸)

* thead(테이블 안의 제목) / tbody(테이블 안의 내용) / tfoot(표의 합계)
> 읽히는 순서 : thead > tfoot > tbody
>> 웹표준의 접근성이 높이기 위해 중요한 타이틀(thead) 다음에 테이블에 대한 일관적인 것들(tfoot)을 먼저 읽어준다.
>>> thead / tfoot 은 필수요소는 아니지만 tbody는 필수요소이다.

* colgroup = 셀에 대한 width 값이나 디자인적 요소를 사용할때 이용
> rowgroup 없음 => scpoe에 나오는 colgroup과 다름

* caption = 표의 제목. 필수임

* summary = 세부설명. 필수아님.
> 현재 `<talbe border="1" width=100% summary="세부설명">`
>> html 5가 활성화 되면 ``<table border="1" width="100%">
            <summary>세부설명</summary>``

### 셀 합치기

* colspan = 왼쪽에서 오른쪽으로 합친다.
> ex) `<th colspan="2">text</th>` 또는 `<td colspan="2">text</td>`

* rowspan = 위에서 아래쪽으로 합친다.
> ex) `<th rowspan="2">text</th>` 또는 `<td rowspan="2">text</td>`

* tbody와 tfoot은 합칠수 없다.
> tbody는 tbody끼리, tfoot은 tfoot끼리 합친다.


### 테이블 읽는 방향 설정

* scope="row" = 가로로 읽는다.
> 그룹으로 묶인것을 가로로 읽을 땐 scope="rowgroup" 으로 입력한다.

* scope="col" = 세로로 읽는다.
> 그룹으로 묶인것을 세로로 읽을 땐 scope="colgroup" 으로 입력한다.

* 표가 많아서 순서대로 읽어 주고 싶을 때 (ex=금융권)
> `<td headers="고유id(읽어주고 싶은 순서대로 쓴다">text</td>`


