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

This illustrates immutability in Clojure.  (Note: extraneous repl lines are deleted and clarifying comments are added outside the repl)
```
;; basic type
user=> (def this-ref 2)                     ;; create immutable data and a reference to it
#'user/this-ref
user=> (println this-ref)
2

user=> (def that-ref this-ref)              ;; add a second reference to the immutable data
#'user/that-ref
user=> (println that-ref)
2

user=> (def this-ref (- this-ref 1))        ;; point first reference to new data
#'user/this-ref
user=> (println this-ref)
1
user=> (println that-ref)
2

;; collection
user=> (def this-set #{1 2 3 4 5})          ;; create immutable data and reference to it
#'user/this-set
user=> (println this-set)
#{1 4 3 2 5}

user=> (def that-set this-set)              ;; add a reference to the same immutable data
#'user/that-set
user=> (println that-set)
#{1 4 3 2 5}

user=> (def this-set (disj this-set 1))     ;; point first reference to transformed copy of immutable data
#'user/this-set
user=> (println this-set)
#{4 3 2 5}
user=> (println that-set)
#{1 4 3 2 5}
```

### Python
Actually Python doesn't have variables it has names, which are equivalent to Clojure references.

But Python has mutable data.  This illustrates the mutability in Python. (Note: extraneous repl lines are deleted and clarifying comments are added outside the repl)
```
# basic type
>>> this_ref = 2                            # create mutable data and a name for it
>>> print(this_ref)
2

>>> that_ref = this_ref                     # create a copy of the data and a name for it
>>> print(that_ref)
2

>>> this_ref = this_ref - 1                 # mutate the original data, copy is unchanged
>>> print(this_ref)
1
>>> print(that_ref)
2

# collection
>>> this_set = {1, 2, 3, 4, 5}              # create mutable data and a name for it
>>> print(this_set)
{1, 2, 3, 4, 5}

>>> that_set = this_set                     # add a second name for the mutable data
>>> print(that_set)
{1, 2, 3, 4, 5}

>>> this_set.remove(1)                      # mutate the data, both names still point to data
>>> print(this_set)                         # NOTE: The remove() function doesn't return anything
{2, 3, 4, 5}
>>> print(that_set)
{2, 3, 4, 5}
```

### Python alternative
```
# collection
>>> this_set = {1, 2, 3, 4, 5}              # create mutable data and a name for it
>>> print(this_set)
{1, 2, 3, 4, 5}

>>> that_set = this_set                     # add a second name for the mutable data
>>> print(that_set)
{1, 2, 3, 4, 5}

>>> this_set = set(this_set)
>>> this_set.remove(1)                      # mutate the data copy, each name points to different copy
>>> print(this_set)                         # NOTE: The remove() function doesn't return anything
{2, 3, 4, 5}
>>> print(that_set)
{1, 2, 3, 4, 5}
```

### Simulating immutability in Python
```
>>> import copy

>>> def immutable(obj, method, arg):
...   objc = copy.deepcopy(obj)
...   method(objc, arg)
...   return(objc)
... 
>>> this_set
{1, 2, 3, 4, 5}
>>> immutable(this_set, set.remove, 1)
{2, 3, 4, 5}
>>> this_set
{1, 2, 3, 4, 5}

>>> def immutables(obj, method, arg):
...   objc = copy.copy(obj)
...   method(objc, arg)
...   return(objc)
... 
>>> this_set
{1, 2, 3, 4, 5}
>>> immutables(this_set, set.remove, 1)
{2, 3, 4, 5}
>>> this_set
{1, 2, 3, 4, 5}
```