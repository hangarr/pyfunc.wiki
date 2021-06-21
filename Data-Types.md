## Clojure data types
### collections
* List: `(1 2 3 4)` (indexed)
* Vector: `[1 2 3 4]` (indexed)
* Map: `{:a 1 :b 2 :c 3 :d 4}`
* Set: `#{:a :b :c :d}`


## Python data types
### collections
* Tuple: `(1, 2, 3, 4)` (indexed)
* List: `[1, 2, 3, 4]` (indexed)
* Dictionary: `{"a" : 1, "b" : 2, "c" : 3, "d" : 4}`
* Set: `{"a", "b", "c", "d"}`

## Python `pyrsistent` data types
### collections
* PList (persistent sequence) `plist([1, 2, 3, 4])` (not indexed)
* PVector (persistent list) `pvector([1, 2, 3, 4])` (indexed)
* PMap (persistent map) `pmap({"a" : 1, "b" : 2, "c" : 3, "d" : 4})`
* PSet (persistent set) `pset([1, 2, 3, 4])`
* PBag (persistent bag) `pbag([1, 2, 3, 4])`
* PRecord (PMap with fixed fields)

## Immutable data and copying

### Clojure
All data in clojure is immutable. There are no variables.

This illustrates immutability in Clojure
```
user=> (def this-set #{1 2 3 4 5})          ;; create immutable data and reference to it
#'user/this-set
user=> (println this-set)
#{1 4 3 2 5}

user=> (def that-set this-set)              ;; add a reference to the same immutable data
#'user/that-set
user=> (println that-set)
#{1 4 3 2 5}

user=> (def this-set (disj this-set 1))     ;; make a transformed copy
#'user/this-set
user=> (println this-set)
#{4 3 2 5}
user=> (println that-set)
#{1 4 3 2 5}

```