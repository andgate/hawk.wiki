### If-Elif-Else
Hawk has basic control flow statements.
```
foobar x : Int -> String :=
  if x < 0
    ^ "foo"
  elif x > 0
    ^ "bar"
  else
    ^ "foobar"
```