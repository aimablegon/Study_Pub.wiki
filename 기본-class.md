####[[문서기본구조]]

````
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Document</title>
    사이트 정보
</head>
<body>
    컨텐츠가 보이는 곳
</body>
</html>
````

*html을 작성할때 기본적으로 만들어야할 구조입니다.
> head에는 정보를 body에는 보여질 컨텐츠를 입력하면 됩니다.

* <!--주석-->
> 단축키 ctrl + / 
>> 아톰창에만 보이고 실제 브라우저 창에서 보인다.

* 기본적으로 열었으면 / 추가 하고 닫아야 한다.

* 글씨를 더블클릭하면 글씨 선택가능 
> 단축키(ctrl+d)를 누르면 선택한 글씨와 같은 글씨(같은 말)을 선택 할 수 있다.
>> 선택한 글씨 모두 변경가능 (단, atom에서만 가능)



####[[제목]]
* http://www.w3schools.com/html/html_headings.asp 

* h1~ h6

*  h${title}*6  + tap 을 누르면
    <h1>title</h1>
    <h2>title</h2>
    <h3>title</h3>
    <h4>title</h4>
    <h5>title</h5>
    <h6>title</h6>


####[[문법]]
* http://www.w3schools.com/html/html_elements.asp

* 엘리먼트= 요소 

* 요소 = 빈요소를 제외한 모든 요소 
> `<h1></h1>` 이렇게 닫아 줘야 한다.

* [[빈요소]] = 요소와 같이 닫을 필요 없다.
> `<input /> 이렇게 닫아 줘야 한다.


####[[속성]]
* http://www.w3schools.com/html/html_attributes.asp

* 속성은 값을 이야기 한다.
> `<input 속성= "값" />`
>>속성안에 속성을 더 넣을 수 있다.
>>> `<input type="text" size="40"/>`


####[[문서구조]]
* http://www.w3schools.com/html/html_basic.asp

* <html lang="en"> → lang="en" →언어 설정(en=영어/ko=한글)
> 실제 문서타입하고 아톰 하단오른쪽에 있는 언어 설정이랑 같아야 한다.

* h1~ h6는 순서대로 써야 한다.



####[[단락]]
*http://www.w3schools.com/html/html_paragraphs.asp

* 오남용 하지 않도록 조심해야 한다.
> p태그 대신 br태그 쓰지 않도록 한다.

* 단락을 만들때, 장문의 글을 이용할 때 사용한다.


#### [[입력]]
* http://www.w3schools.com/TAGS/att_input_type.asp

* `<input type="text"/"password"/"radio"/"checkbox"/"button"/"submit"/"reset"/"file" />`
> fieldset > legend > label > input



####[[리스트]]
* http://www.w3schools.com/html/html_lists.asp

* ul>li, ol>li, dl>dt>dd



####[[테이블]]
*http://www.w3schools.com/html/html_tables.asp

* table > caption [>colgroup>col] > (thead [>tr>th]) > tbody [>tr>td] > (tfoot [>tr>td]) 
> `<table border="" width="" summary="">`


###