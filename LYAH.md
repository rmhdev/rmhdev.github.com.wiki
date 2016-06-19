# Helpful articles

[Functional programming basics. What's it all about?][fp-basics]
By Robert C. Martin

> Abandon all assignment, ye who enter here.

**Referential Transparency**

>  in any given sentence, you can replace the words in that sentence with their definitions, and not change the meaning of the sentence.

[fp-basics]: https://pragprog.com/magazines/2013-01/functional-programming-basics

**Interesting function**

Read it carefully, lots of things are happening here!

```haskell
(take 25 (squares-of (integers)))
```

# Book

**Basic GHCI**

```bash
$ ghci
Prelude> :l baby.hs
[1 of 1] Compiling Main             ( baby.hs, interpreted )
Ok, modules loaded: Main.
*Main> doubleMe 2
4
*Main> :q
Leaving GHCi.
$ 
```

**Lists**

* Lists are homogenous data structures

```
[1,2,3,4,5,6]
['h','e','l','l','o']
```

Concatenation of lists (watch out with left size!)

```
ghci> ['w','o'] ++ ['o','t']
['w','o','o','t']
```

Concatenate an element with a list

```
ghci> 5:[1,2,3,4,5]  
[5,1,2,3,4,5]
```

Get element in position i

```
ghci> [9.4,33.2,96.2,11.2,23.25] !! 1  
33.2
```

List functions:

* `head`: give me the first element
* `tail`: give me all elements except first
* `last`: give me the last element
* `init`: give me all elements except last
* `length`: give me the number of elements
* `null`: is the list empty?
* `reverse`
* `take n`: extract the first `n` elements
* `drop n`: remove the first `n` elements
* `maximum`
* `minimum`
* `sum`
* `product`
* `elem`: is `n` in the list?