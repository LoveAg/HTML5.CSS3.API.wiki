# HTML5버전
| 웹표준 정의 : W3C, WHATWT(WAHT workGroup) : 브라우저 회사 모임(?)<br/>
| xHTML 출시 목적은 HTML을 좀 더 구조화하기 위함(xml화)이었으나 까다로운 문법으로 사용하기 어려워 발전되지 못하고 사양되었다.<br/>
| HTML5는 WATHWT에서 나온 표준라이브러리이고 W3C에서 권고안으로 채택한 것이다. <br/>

# DTD
`<!DOCTYPE html>, <!doctype html>` <br/>

# Block Element
| 자동 줄바꿈</br>
| div, p, ol, ul, table, form, aside(광고), figure</br> 
| tbody : rendering engine이 알아서 추가해줌.</br>

#  Inline Element
| span </br>
| 줄바꿈이 되지 않고 넓이 지정이 불가능하며 상하 margin 설정이 불가능하다. </br>

#  Inline-Block ( style display:inline-block; )   
| 자동줄바꿈이 되지 않고 넓이 지정이 가능하다.     

# none
| 안보인다.    

# Style
| box-sizing: border-box - border까지 포함하여 Box size를 적용한다. </br>
| 글꼴단위 </br>    
  em : 브라우저 기본 폰트의 대문자 M을 기준으로 가변적이기 때문에 브라우저의 확대/축소를 하면 같이 크기가 달라진다.</br>    
| 자식선택자</br>    
  style에서 > 로 자식을 선택한다. (ex. nav > ul { list-style: square; } </br>    
| display : inline, block - 표시방법을 inline or block 으로 변경한다.