# EVENT
| stopPropagation() : 자식의 이벤트가 부모쪽으로 전파되는데(이벤트 버블링) 그것을 막기 위해 호출되는 함수.     
| prevnetDefault() : 기본 이벤트를 막는 함수.     

**| form객체는 button에 의해 이벤트 발생 시 action의 url로 이동하고 action이 선언되어 있지 않을 경우 현재 페이지를 Reload 한다.    **
**그러므로 페이지 이동을 하고 싶지 않을 경우 이벤트를 막아야 한다.**

# WebStorage
| Key-Value hashMap 형태로 저장해야 한다.      
| localStorage, sessionStorage 이용한다.     

`window.localStorage.setItem("id", idValue);
window.localStorage.removeItem("id"); 
var itemValue = window.localStorage.getItem("id");     
`