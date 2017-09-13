# CSS 적용 순서
| inline > link 나 header에 나중에 선언된 값       
| import : css에서 다른 css 적용되며 우선 순위는 a가 먼저이고 겹치지 않는 것은 모두 적용된다.     
` 
a.css        
@charset "UTF-8";    
@import url("b.css");   
div { width:200px; background: gray;}    
`    
| 만약 무조건 적용해야 하는 값이 있다면 important를 선언        
`
div { background: yellow !important; color:red;}
`

# mobile device spec
http://mobiphonespec.com/cellphone-screen-resolution.php

# media query
|<link href="stylesheet.css" media="screen and (min-width:1024px)" rel="stylesheet">
| media 조건에 만족할 경우 stylesheet.css 파일을 적용하라.