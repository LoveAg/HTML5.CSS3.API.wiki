# 변수의 Scope
| Window라는 최상위 내장 객체가 있다.    
| var 없이 선언된 객체는 Window 안에 속해지며 최상의 Scope를 갖게된다.
| 반복문에서 선언된 객체도 Window 안에 속해진다.    

# Object
`
var person1 = {     
	name : '홍길동',     
	age : 18,     
	work : function() { console.log("날아다닌다."); }         
};     
     
console.log(person1.name + " : " + person1.age);     
person1.work();     
` 

# document
| document 내장 객체는 dom을 담당하는 객체이다.     

| id로 객체를 찾고자 할때는 아래와 같이 한다. (#id)    
`var btLineObj = document.querySelector("#btLine");`