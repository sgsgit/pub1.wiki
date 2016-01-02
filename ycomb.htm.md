```

ya = (f) ->
 U do
   (x) ->
    f do
      (y) ->
           a= x x
           a y



y = (f) ->
 U do
   (x) ->
    f do
      (y) -> x(x) (y)

##

# 3lines
y3= (f) -> U do
      (x) -> f do
        (y) -> a = x x ; a y ;

f3= (f) -> U  (x)  ->  f (y)->   (x x ) y # oneline fix3 #

fixb = (f) ->
  a= (x) -> -> f(x x) ...arguments
  a a
##
```

