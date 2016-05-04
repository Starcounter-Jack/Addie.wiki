## Welcome to Addie!

Addie is a modern functional Clojure style Lisp. We built it to be simple to embed into your existing software.


### Example 
```clojure
⏜
def AllEvenPositiveNumbers
    ⏜ 
    let  ﹇ 
         CalcNextNumber ⏜
                        fn-lazy [previous]
                           ⏜ 
                           let [next (+ previous 2)]
                           (cons next (CalcNextNumber next))
                           ⏝
                        ⏝
         ﹈
         (cons 0 (CalcNextNumber 0))
    ⏝
⏝
(take 10 AllEvenPositiveNumbers)
```
Will print
```clojure
(0 2 4 6 8 10 12 14 16 18)
```