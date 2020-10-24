### Functions

---

<!--ts-->
   * [all?](#all)
   * [any?](#any)
   * [append](#append)
   * [array](#array)
   * [combine](#combine)
   * [dictionary](#dictionary)
   * [drop](#drop)
   * [empty](#empty)
   * [empty?](#empty-1)
   * [filter](#filter)
   * [first](#first)
   * [flatten](#flatten)
   * [fold](#fold)
   * [function](#function)
   * [in](#in)
   * [in?](#in-1)
   * [index](#index)
   * [join](#join)
   * [key?](#key)
   * [keys](#keys)
   * [last](#last)
   * [loop](#loop)
   * [map](#map)
   * [max](#max)
   * [min](#min)
   * [permutate](#permutate)
   * [range](#range)
   * [remove](#remove)
   * [reverse](#reverse)
   * [sample](#sample)
   * [select](#select)
   * [set](#set)
   * [shuffle](#shuffle)
   * [size](#size)
   * [slice](#slice)
   * [sort](#sort)
   * [split](#split)
   * [take](#take)
   * [unique](#unique)
   * [values](#values)

<!--te-->

---

## all?

#### Description

Check if all of collection's item satisfy given condition

#### Usage

<pre>
<b>all?</b> <ins>collection</ins> <i>:block</i>
     <ins>params</ins> <i>:literal</i> <i>:block</i>
     <ins>condition</ins> <i>:block</i>
</pre>

#### Returns

- *:boolean*

## any?

#### Description

Check if any of collection's item satisfy given condition

#### Usage

<pre>
<b>any?</b> <ins>collection</ins> <i>:block</i>
     <ins>params</ins> <i>:literal</i> <i>:block</i>
     <ins>condition</ins> <i>:block</i>
</pre>

#### Returns

- *:boolean*

## append

**Alias:** `++`

#### Description

Append value to given collection

#### Usage

<pre>
<b>append</b> <ins>collection</ins> <i>:char</i> <i>:string</i> <i>:literal</i> <i>:block</i>
       <ins>value</ins> <i>:any</i>
</pre>

#### Returns

- *:null*  
- *:string*  
- *:block*

#### Examples

```red
append "hell" "o"         ; => "hello"
append [1 2 3] 4          ; => [1 2 3 4]
append [1 2 3] [4 5]      ; => [1 2 3 4 5]

print "hell" ++ "o!"      ; hello!
print [1 2 3] ++ 4 ++ 5   ; [1 2 3 4 5]

a: "hell"
append 'a "o"
print a                   ; hello

b: [1 2 3]
'b ++ 4
print b                   ; [1 2 3 4]
```

## array

**Alias:** `@`

#### Description

Create array from given block by calculating all internal values

#### Usage

<pre>
<b>array</b> <ins>source</ins> <i>:string</i> <i>:block</i>
</pre>

#### Returns

- *:block*

#### Examples

```red
none: @[]               ; none: []
a: @[1 2 3]             ; a: [1 2 3]

b: 5
c: @[b b+1 b+2]         ; c: [5 6 7]

d: @[
    3+1
    print "we are in the block"
    123
    print "yep"
]
; we are in the block
; yep
; => [4 123]
```

## combine

#### Description

Get combination of elements in given collections

#### Usage

<pre>
<b>combine</b> <ins>collection</ins> <i>:block</i>
        <ins>collection</ins> <i>:block</i>
</pre>

#### Returns

- *:block*

#### Examples

```red
combine ["one" "two" "three"] [1 2 3]
; => [[1 "one"] [2 "two"] [3 "three"]]
```

## dictionary

**Alias:** `#`

#### Description

Create dictionary from given block or file by getting all internal symbols

#### Usage

<pre>
<b>dictionary</b> <ins>source</ins> <i>:string</i> <i>:block</i>
</pre>

#### Returns

- *:dictionary*

#### Examples

```red
none: #[]               ; none: []
a: #[
    name: "John"
    age: 34
]
; a: [name: "John", age: 34]

d: #[
    name: "John"
    print "we are in the block"
    age: 34
    print "yep"
]
; we are in the block
; yep
; => [name: "John", age: 34]
```

## drop

#### Description

Drop first <number> of elements from given collection and return the remaining ones

#### Usage

<pre>
<b>drop</b> <ins>collection</ins> <i>:string</i> <i>:literal</i> <i>:block</i>
     <ins>number</ins> <i>:integer</i>
</pre>

#### Returns

- *:null*  
- *:string*  
- *:block*

#### Examples

```red
str: drop "some text" 5
print str                     ; text

arr: 1..10
drop 'arr 3                   ; arr: [4 5 6 7 8 9 10]
```

## empty

#### Description

Empty given collection

#### Usage

<pre>
<b>empty</b> <ins>collection</ins> <i>:literal</i>
</pre>

#### Returns

- *:null*

#### Examples

```red
a: [1 2 3]
empty 'a              ; a: []

str: "some text"
empty 'str            ; str: ""
```

## empty?

#### Description

Check if given collection is empty

#### Usage

<pre>
<b>empty?</b> <ins>collection</ins> <i>:string</i> <i>:dictionary</i> <i>:block</i>
</pre>

#### Returns

- *:boolean*

#### Examples

```red
empty? ""             ; => true
empty? []             ; => true
empty? #[]            ; => true

empty [1 "two" 3]     ; => false
```

## filter

#### Description

Get collection's items by filtering those that do not fulfil given condition

#### Usage

<pre>
<b>filter</b> <ins>collection</ins> <i>:literal</i> <i>:block</i>
       <ins>params</ins> <i>:literal</i> <i>:block</i>
       <ins>condition</ins> <i>:block</i>
</pre>

#### Returns

- *:null*  
- *:block*

#### Examples

```red
print filter 1..10 [x][
    even? x
]
; 1 3 5 7 9

arr: 1..10
filter 'arr 'x -> even? x
print arr
; 1 3 5 7 9
```

## first

#### Description

Return the first item of the given collection

#### Usage

<pre>
<b>first</b> <ins>collection</ins> <i>:string</i> <i>:block</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|n|<i>:integer</i>|get first <n> items|


#### Returns

- *:any*

#### Examples

```red
print first "this is some text"       ; t
print first ["one" "two" "three"]     ; one

print first.n:2 ["one" "two" "three"] ; one two
```

## flatten

#### Description

Flatten given collection by eliminating nested blocks

#### Usage

<pre>
<b>flatten</b> <ins>collection</ins> <i>:block</i>
</pre>

#### Returns

- *:block*

#### Examples

```red
arr: [[1 2 3] [4 5 6]]
print flatten arr
; 1 2 3 4 5 6

arr: [[1 2 3] [4 5 6]]
flatten 'arr
; arr: [1 2 3 4 5 6]
```

## fold

#### Description

Fold collection's items by applying given action and an initial seed value

#### Usage

<pre>
<b>fold</b> <ins>collection</ins> <i>:literal</i> <i>:block</i>
     <ins>params</ins> <i>:literal</i> <i>:block</i>
     <ins>action</ins> <i>:block</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|seed|<i>:any</i>|use specific seed value|
|right||perform right folding|


#### Returns

- *:null*  
- *:block*

#### Examples

```red
fold 1..10 [x,y]-> x + y
; => 55 (1+2+3+4..)

fold 1..10 .seed:1 [x,y][ x * y ]
; => 3628800 (10!)

fold 1..3 [x y]-> x - y
; => -6

fold.right 1..3 [x y]-> x - y
; => 2
```

## function

**Alias:** `$`

#### Description

Create function with given arguments and body

#### Usage

<pre>
<b>function</b> <ins>arguments</ins> <i>:block</i>
         <ins>body</ins> <i>:block</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|export|<i>:block</i>|export given symbols to parent|
|pure||denotes pure function with no access to parent|


#### Returns

- *:function*

#### Examples

```red
f: function [x][ x + 2 ]
print f 10                ; 12

f: $[x][x+2]
print f 10                ; 12

multiply: function [x,y][
    x * y
]
print multiply 3 5        ; 15

publicF: function .export['x] [z][
    print ["z =>" z]
    x: 5
]

publicF 10
; z => 10

print x
; 5

pureF: function.pure [sth][
    print ["sth =>" sth]
    print ["is x set?" set? 'x]
]

pureF 23
; sth => 23
; is x set? false
```

## in

#### Description

Insert value in collection at given index

#### Usage

<pre>
<b>in</b> <ins>collection</ins> <i>:string</i> <i>:literal</i> <i>:dictionary</i> <i>:block</i>
   <ins>index</ins> <i>:integer</i> <i>:string</i>
   <ins>value</ins> <i>:any</i>
</pre>

#### Returns

- *:string*  
- *:dictionary*  
- *:block*

#### Examples

```red
in [1 2 3 4] 0 "zero"
; => ["zero" 1 2 3 4]

print in "heo" 2 "ll"
; hello

dict: #[
    name: John
]

in 'dict 'name "Jane"
; dict: [name: "Jane"]
ind: index "hello" "e"
print ind                 ; 1

print index [1 2 3] 3     ; 2

type index "hello" "x"
; :null
```

## in?

#### Description

Check if value exists in given collection

#### Usage

<pre>
<b>in?</b> <ins>collection</ins> <i>:string</i> <i>:dictionary</i> <i>:block</i>
    <ins>value</ins> <i>:any</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|regex||match against a regular expression|


#### Returns

- *:boolean*

#### Examples

```red
arr: [1 2 3 4]

in? arr 5             ; => false
in? arr 2             ; => true

user: #[
    name: "John"
    surname: "Doe"
]

in? dict "John"       ; => true
in? dict "Paul"       ; => false

in? keys dict "name"  ; => true

in? "hello" "x"       ; => false
```

## index

#### Description

Return first index of value in given collection

#### Usage

<pre>
<b>index</b> <ins>collection</ins> <i>:string</i> <i>:dictionary</i> <i>:block</i>
      <ins>value</ins> <i>:any</i>
</pre>

#### Returns

- *:null*  
- *:integer*  
- *:string*

#### Examples

```red
ind: index "hello" "e"
print ind                 ; 1

print index [1 2 3] 3     ; 2

type index "hello" "x"
; :null
```

## join

#### Description

Join collection of strings into string

#### Usage

<pre>
<b>join</b> <ins>collection</ins> <i>:literal</i> <i>:block</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|with|<i>:string</i>|use given separator|


#### Returns

- *:null*  
- *:block*

#### Examples

```red
arr: ["one" "two" "three"]
print join arr
; onetwothree

print join.with:"," arr
; one,two,three

join 'arr
; arr: "onetwothree"
```

## key?

#### Description

Check if dictionary contains given key

#### Usage

<pre>
<b>key?</b> <ins>collection</ins> <i>:dictionary</i>
     <ins>key</ins> <i>:string</i> <i>:literal</i>
</pre>

#### Returns

- *:boolean*

#### Examples

```red
user: #[
    name: "John"
    surname: "Doe"
]

key? user 'age            ; => false
if key? user 'name [
    print ["Hello" user\name]
]
; Hello John
```

## keys

#### Description

Get list of keys for given dictionary

#### Usage

<pre>
<b>keys</b> <ins>dictionary</ins> <i>:dictionary</i>
</pre>

#### Returns

- *:block*

#### Examples

```red
user: #[
    name: "John"
    surname: "Doe"
]

keys user
=> ["name" "surname"]
```

## last

#### Description

Return the last item of the given collection

#### Usage

<pre>
<b>last</b> <ins>collection</ins> <i>:string</i> <i>:block</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|n|<i>:integer</i>|get last <n> items|


#### Returns

- *:any*

#### Examples

```red
print last "this is some text"       ; t
print last ["one" "two" "three"]     ; three

print last.n:2 ["one" "two" "three"] ; two three
```

## loop

#### Description

Loop through collection using given iterator and block

#### Usage

<pre>
<b>loop</b> <ins>collection</ins> <i>:dictionary</i> <i>:block</i>
     <ins>params</ins> <i>:literal</i> <i>:block</i>
     <ins>action</ins> <i>:block</i>
</pre>

#### Returns

- *:null*

#### Examples

```red
loop [1 2 3] 'x [
    print x
]
; 1
; 2
; 3

loop 1..3 [x][
    print ["x =>" x]
]
; x => 1
; x => 2
; x => 3

loop [A a B b C c] [x y][
    print [x "=>" y]
]
; A => a
; B => b
; C => c

user: #[
    name: "John"
    surname: "Doe"
]

loop user [k v][
    print [k "=>" v]
]
; name => John
; surname => Doe
```

## map

#### Description

Map collection's items by applying given action

#### Usage

<pre>
<b>map</b> <ins>collection</ins> <i>:literal</i> <i>:block</i>
    <ins>params</ins> <i>:literal</i> <i>:block</i>
    <ins>action</ins> <i>:block</i>
</pre>

#### Returns

- *:null*  
- *:block*

#### Examples

```red
print map 1..5 [x][
    2*x
]
; 2 4 6 8 10

arr: 1..5
map 'arr 'x -> 2*x
print arr
; 2 4 6 8 10
```

## max

#### Description

Get maximum element in given collection

#### Usage

<pre>
<b>max</b> <ins>collection</ins> <i>:block</i>
</pre>

#### Returns

- *:null*  
- *:any*

#### Examples

```red
print max [4 2 8 5 1 9]       ; 9
```

## min

#### Description

Get minimum element in given collection

#### Usage

<pre>
<b>min</b> <ins>collection</ins> <i>:block</i>
</pre>

#### Returns

- *:null*  
- *:any*

#### Examples

```red
print min [4 2 8 5 1 9]       ; 1
```

## permutate

#### Description

Get all possible permutations of the elements in given collection

#### Usage

<pre>
<b>permutate</b> <ins>collection</ins> <i>:block</i>
</pre>

#### Returns

- *:block*

#### Examples

```red
permutate [A B C]
; => [[A B C] [A C B] [C A B] [B A C] [B C A] [C B A]]
```

## range

**Alias:** `..`

#### Description

Get list of numbers in given range (inclusive)

#### Usage

<pre>
<b>range</b> <ins>from</ins> <i>:integer</i>
      <ins>to</ins> <i>:integer</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|step|<i>:integer</i>|use step between range values|


#### Returns

- *:block*

#### Examples

```red
print range 1 4       ; 1 2 3 4
1..10                 ; [1 2 3 4 5 6 7 8 9 10]
```

## remove

**Alias:** `--`

#### Description

Remove value from given collection

#### Usage

<pre>
<b>remove</b> <ins>collection</ins> <i>:string</i> <i>:literal</i> <i>:dictionary</i> <i>:block</i>
       <ins>value</ins> <i>:any</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|key||remove dictionary key|
|once||remove only first occurrence|
|index|<i>:integer</i>|remove specific index|


#### Returns

- *:null*  
- *:string*  
- *:dictionary*  
- *:block*

#### Examples

```red
remove "hello" "l"        ; => "heo"
print "hello" -- "l"      ; heo

str: "mystring"
remove 'str "str"
print str                 ; mying

print remove.once "hello" "l"
; helo

remove [1 2 3 4] 4        ; => [1 2 3]
```

## reverse

#### Description

Reverse given collection

#### Usage

<pre>
<b>reverse</b> <ins>collection</ins> <i>:string</i> <i>:literal</i> <i>:block</i>
</pre>

#### Returns

- *:null*  
- *:string*  
- *:block*

#### Examples

```red
print reverse [1 2 3 4]           ; 4 3 2 1
print reverse "Hello World"       ; dlroW olleH

str: "my string"
reverse 'str
print str                         ; gnirts ym
```

## sample

#### Description

Get a random element from given collection

#### Usage

<pre>
<b>sample</b> <ins>collection</ins> <i>:block</i>
</pre>

#### Returns

- *:any*

#### Examples

```red
sample [1 2 3]        ; (return a random number from 1 to 3)
print sample ["apple" "appricot" "banana"]
; apple
```

## select

#### Description

Get collection's items that fulfil given condition

#### Usage

<pre>
<b>select</b> <ins>collection</ins> <i>:literal</i> <i>:block</i>
       <ins>params</ins> <i>:literal</i> <i>:block</i>
       <ins>condition</ins> <i>:block</i>
</pre>

#### Returns

- *:null*  
- *:block*

#### Examples

```red
print select 1..10 [x][
    even? x
]
; 2 4 6 8 10

arr: 1..10
select 'arr 'x -> even? x
print arr
; 2 4 6 8 10
```

## set

#### Description

Set collection's item at index to given value

#### Usage

<pre>
<b>set</b> <ins>collection</ins> <i>:string</i> <i>:dictionary</i> <i>:block</i>
    <ins>index</ins> <i>:integer</i> <i>:string</i> <i>:literal</i>
    <ins>value</ins> <i>:any</i>
</pre>

#### Returns

- *:null*

#### Examples

```red
myDict: #[
    name: "John"
    age: 34
]

set myDict 'name "Michael"        ; => [name: "Michael", age: 34]

arr: [1 2 3 4]
set arr 0 "one"                   ; => ["one" 2 3 4]
```

## shuffle

#### Description

Get given collection shuffled

#### Usage

<pre>
<b>shuffle</b> <ins>collection</ins> <i>:literal</i> <i>:block</i>
</pre>

#### Returns

- *:null*  
- *:block*

#### Examples

```red
shuffle [1 2 3 4 5 6]         ; => [1 5 6 2 3 4 ]

arr: [2 5 9]
shuffle 'arr
print arr                     ; 5 9 2
```

## size

#### Description

Get size/length of given collection

#### Usage

<pre>
<b>size</b> <ins>collection</ins> <i>:string</i> <i>:dictionary</i> <i>:block</i>
</pre>

#### Returns

- *:integer*

#### Examples

```red
str: "some text"
print size str                ; 9

print size "你好!"              ; 3
```

## slice

#### Description

Get a slice of collection between given indices

#### Usage

<pre>
<b>slice</b> <ins>collection</ins> <i>:string</i> <i>:block</i>
      <ins>from</ins> <i>:integer</i>
      <ins>to</ins> <i>:integer</i>
</pre>

#### Returns

- *:string*  
- *:block*

#### Examples

```red
slice "Hello" 0 3             ; => "Hell"
print slice 1..10 3 4         ; 4 5
```

## sort

#### Description

Sort given block in ascending order

#### Usage

<pre>
<b>sort</b> <ins>collection</ins> <i>:literal</i> <i>:block</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|as|<i>:literal</i>|localized by ISO 639-1 language code|
|sensitive||case-sensitive sort|
|descending||sort descending|


#### Returns

- *:null*  
- *:block*

#### Examples

```red
a: [3 1 6]
print sort a                  ; 1 3 6

print sort.descending a       ; 6 3 1

b: ["one" "two" "three"]
sort 'b
print b                       ; one three two
```

## split

#### Description

Split collection to components

#### Usage

<pre>
<b>split</b> <ins>collection</ins> <i>:string</i> <i>:literal</i> <i>:block</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|words||split string by whitespace|
|lines||split string by lines|
|by|<i>:string</i>|split using given separator|
|regex|<i>:string</i>|match against a regular expression|
|at|<i>:integer</i>|split collection at given position|
|every|<i>:integer</i>|split collection every number of elements|


#### Returns

- *:null*  
- *:block*

#### Examples

```red
split "hello"                 ; => [`h` `e` `l` `l` `o`]
split.words "hello world"     ; => ["hello" "world"]

split.every: 2 "helloworld"
; => ["he" "ll" "ow" "or" "ld"]

split.at: 4 "helloworld"
; => ["hell" "oworld"]

arr: 1..9
split.at:3 'arr
; => [ [1 2 3 4] [5 6 7 8 9] ]
```

## take

#### Description

Return first <number> of elements from given collection

#### Usage

<pre>
<b>take</b> <ins>collection</ins> <i>:string</i> <i>:literal</i> <i>:block</i>
     <ins>number</ins> <i>:integer</i>
</pre>

#### Returns

- *:null*  
- *:string*  
- *:block*

#### Examples

```red
str: take "some text" 5
print str                     ; some

arr: 1..10
take 'arr 3                   ; arr: [1 2 3]
```

## unique

#### Description

Get given block without duplicates

#### Usage

<pre>
<b>unique</b> <ins>collection</ins> <i>:literal</i> <i>:block</i>
</pre>

#### Returns

- *:null*  
- *:block*

#### Examples

```red
arr: [1 2 4 1 3 2]
print unique arr              ; 1 2 4 3

arr: [1 2 4 1 3 2]
unique 'arr
print arr                     ; 1 2 4 3
```

## values

#### Description

Get list of values for given dictionary

#### Usage

<pre>
<b>values</b> <ins>dictionary</ins> <i>:dictionary</i>
</pre>

#### Returns

- *:block*

#### Examples

```red
user: #[
    name: "John"
    surname: "Doe"
]

values user
=> ["John" "Doe"]
```
