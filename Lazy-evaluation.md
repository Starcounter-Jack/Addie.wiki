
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
Will evaluate to
```clojure
(0 2 4 6 8 10 12 14 16 18)
```