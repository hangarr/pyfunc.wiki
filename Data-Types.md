## Clojure
### collections
* List: `(1 2 3 4)` (indexed)
* Vector: `[1 2 3 4]` (indexed)
* Map: `{:a 1 :b 2 :c 3 :d 4}`
* Set: `#{:a :b :c :d}`


## Python
### collections
* Tuple: `(1, 2, 3, 4)` (indexed)
* List: `[1, 2, 3, 4]` (indexed)
* Dictionary: `{"a" : 1, "b" : 2, "c" : 3, "d" : 4}`
* Set: `{"a", "b", "c", "d"}`

## Python `pyrsistent`
### collections
* PList (persistent sequence) `plist([1, 2, 3, 4])` (not indexed)
* PVector (persistent list) `pvector([1, 2, 3, 4])` (indexed)
* PMap (persistent map) `pmap({"a" : 1, "b" : 2, "c" : 3, "d" : 4})`
* PSet (persistent set) `pset([1, 2, 3, 4])`
* PBag (persistent bag) `pbag([1, 2, 3, 4])`
* PRecord (PMap with fixed fields)