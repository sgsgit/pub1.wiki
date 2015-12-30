```
jslibs

##
U=function(x){return x(x)}

y2= function (f) {

 var a=function (x ) {

   var b=function (v) {

    return x(x) (v) ; 

   }

  return f(b) ;

 } 

return U(a)

}



var fac =   function(f) {

    return function (n) {

        return n > 1 ? n * f(n - 1) : 1;

    };

};



console.log (  y2 ( fac ) (3) ) 



//## nodejs test ok 
```