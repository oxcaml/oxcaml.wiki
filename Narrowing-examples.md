```ocaml
let sum a =
  let s = ref 0 in
  for i = 0 to Array.length - 1 do
    s := a.(i) + !s
  done;
  !s
```