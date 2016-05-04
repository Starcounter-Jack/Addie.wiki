## Welcome to Addie!

Addie is a modern functional Clojure style Lisp. We built it to be simple to embed into your existing software.

```clojure
⏜
def AllEvenPositiveNumbers
    ⏜ 
    let  ﹇ 
         nextNumber ⏜
                    fn [previousNumber] 
                    (cons (+ previousNumber 2) (nextNumber previousNumber))
                    ⏝
         ﹈
         (cons 0 (nextNumber 0)
    ⏝
⏝
(take 10 AllEvenPositiveNumbers)
```
Will print
```clojure
(0 2 4 6 8 10 12 14 16 18)
```