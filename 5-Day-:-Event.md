# EVENT
| stopPropagation() : 자식의 이벤트가 부모쪽으로 전파되는데(이벤트 버블링) 그것을 막기 위해 호출되는 함수.     
| prevnetDefault() : 기본 이벤트를 막는 함수.     

# WebStorage
| Key-Value hashMap 형태로 저장해야 한다.      
| localStorage, sessionStorage 이용한다.     

`
if(ckbValue)
{
	window.localStorage.setItem("id", idValue);
} else {
	window.localStorage.removeItem("id");
}

....     
var itemValue = window.localStorage.getItem("id");
var idObj = document.querySelector("form>input[name=id]");
idObj.value = itemValue;
`