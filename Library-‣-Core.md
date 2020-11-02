### Functions

---

<!--ts-->
   * [array](#array)
   * [call](#call)
   * [case](#case)
   * [clear](#clear)
   * [dictionary](#dictionary)
   * [do](#do)
   * [else](#else)
   * [exit](#exit)
   * [function](#function)
   * [globalize](#globalize)
   * [if](#if)
   * [if?](#if-1)
   * [input](#input)
   * [let](#let)
   * [native](#native)
   * [new](#new)
   * [panic](#panic)
   * [pause](#pause)
   * [pop](#pop)
   * [print](#print)
   * [prints](#prints)
   * [push](#push)
   * [repeat](#repeat)
   * [return](#return)
   * [try](#try)
   * [try?](#try-1)
   * [until](#until)
   * [var](#var)
   * [when?](#when)
   * [while](#while)

<!--te-->

---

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

## call

#### Description

Call function with given list of parameters

#### Usage

<pre>
<b>call</b> <ins>function</ins> <i>:string</i> <i>:literal</i> <i>:function</i>
     <ins>params</ins> <i>:block</i>
</pre>

#### Returns

- *:any*

#### Examples

```red
multiply: function [x y][
    x * y
]

call 'multiply [3 5]          ; => 15

call $[x][x+2] [5]            ; 7
```

## case

#### Description

Initiate a case block to check for different cases

#### Usage

<pre>
<b>case</b> <ins>predicate</ins> <i>:block</i>
</pre>

#### Returns

- *:null*

#### Examples

```red
a: 2
case [a]
    when? [<2] -> print "a is less than 2"
    when? [=2] -> print "a is 2"
    else       -> print "a is greater than 2"
```

## clear

#### Description

Clear terminal

#### Usage

<pre>
<b>clear</b> 
</pre>

#### Returns

- *:null*

#### Examples

```red
clear             ; (clears the screen)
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

## do

#### Description

Evaluate and execute given code

#### Usage

<pre>
<b>do</b> <ins>code</ins> <i>:string</i> <i>:block</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|import||execute at root level|


#### Returns

- *:null*  
- *:any*

#### Examples

```red
do "print 123"                ; 123

do [
    x: 3
    print ["x =>" x]          ; x => 3
]

do.import [
    x: 3
]
print ["x =>" x]              ; x => 3

print do "https://raw.githubusercontent.com/arturo-lang/arturo/master/examples/projecteuler/euler1.art"
; 233168
```

## else

#### Description

Perform action, if last condition was not true

#### Usage

<pre>
<b>else</b> <ins>alternative</ins> <i>:block</i>
</pre>

#### Returns

- *:null*

#### Examples

```red
x: 2
z: 3

if? x>z [
    print "x was greater than z"
]
else [
    print "nope, x was not greater than z"
]
```

## exit

#### Description

Exit program

#### Usage

<pre>
<b>exit</b> 
</pre>

#### Returns

- *:null*

#### Examples

```red
exit              ; (terminates the program)

exit.with: 3      ; (terminates the program with code 3)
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

## globalize

#### Description

Make all symbols within current context global

#### Usage

<pre>
<b>globalize</b> 
</pre>

#### Returns

- *:null*

## if

#### Description

Perform action, if given condition is true

#### Usage

<pre>
<b>if</b> <ins>condition</ins> <i>:boolean</i>
   <ins>action</ins> <i>:block</i>
</pre>

#### Returns

- *:null*

#### Examples

```red
x: 2

if x=2 -> print "yes, that's right!"
; yes, that's right!
```

## if?

#### Description

Perform action, if given condition is true and return condition

#### Usage

<pre>
<b>if?</b> <ins>condition</ins> <i>:boolean</i>
    <ins>action</ins> <i>:block</i>
</pre>

#### Returns

- *:boolean*

#### Examples

```red
x: 2

result: if? x=2 -> print "yes, that's right!"
; yes, that's right!

print result
; true

z: 3

if? x>z [
    print "x was greater than z"
]
else [
    print "nope, x was not greater than z"
]
```

## input

#### Description

Print prompt and get user input

#### Usage

<pre>
<b>input</b> <ins>prompt</ins> <i>:string</i>
</pre>

#### Returns

- *:string*

#### Examples

```red
name: input "What is your name? "
; (user enters his name: Bob)

print ["Hello" name "!"]
; Hello Bob!
```

## let

#### Description

Set symbol to given value

#### Usage

<pre>
<b>let</b> <ins>symbol</ins> <i>:string</i> <i>:literal</i>
    <ins>value</ins> <i>:any</i>
</pre>

#### Returns

- *:null*

#### Examples

```red
let 'x 10         ; x: 10
print x           ; 10
```

## native

#### Description

Execute native function with given arguments

#### Usage

<pre>
<b>native</b> <ins>name</ins> <i>:string</i> <i>:literal</i>
       <ins>arguments</ins> <i>:block</i>
</pre>

#### Returns

- *:null*

## new

#### Description

Create new value by cloning given one

#### Usage

<pre>
<b>new</b> <ins>value</ins> <i>:any</i>
</pre>

#### Returns

- *:any*

## panic

#### Description

Exit program with error message

#### Usage

<pre>
<b>panic</b> <ins>message</ins> <i>:string</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|code|<i>:integer</i>|return given exit code|


#### Returns

- *:null*

## pause

#### Description

Pause program's execution for the given amount of milliseconds

#### Usage

<pre>
<b>pause</b> <ins>time</ins> <i>:integer</i>
</pre>

#### Returns

- *:null*

## pop

#### Description

Pop top <n> values from stack

#### Usage

<pre>
<b>pop</b> <ins>n</ins> <i>:integer</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|discard||do not return anything|


#### Returns

- *:any*

## print

#### Description

Print given value to screen with newline

#### Usage

<pre>
<b>print</b> <ins>value</ins> <i>:any</i>
</pre>

#### Returns

- *:null*

#### Examples

```red
print "Hello world!"          ; Hello world!
prints "Hello "
prints "world"
print "!"

; Hello world!
```

## prints

#### Description

Print given value to screen

#### Usage

<pre>
<b>prints</b> <ins>value</ins> <i>:any</i>
</pre>

#### Returns

- *:null*

#### Examples

```red
prints "Hello "
prints "world"
print "!"

; Hello world!
```

## push

#### Description

Push given value to stack

#### Usage

<pre>
<b>push</b> <ins>value</ins> <i>:any</i>
</pre>

#### Returns

- *:null*

## repeat

#### Description

Repeat action the given number of times

#### Usage

<pre>
<b>repeat</b> <ins>times</ins> <i>:integer</i>
       <ins>action</ins> <i>:block</i>
</pre>

#### Returns

- *:null*

#### Examples

```red
repeat 3 [
    print "hi there"
]

; hi there
; hi there
; hi there
```

## return

#### Description

Return given value from current function

#### Usage

<pre>
<b>return</b> <ins>value</ins> <i>:any</i>
</pre>

#### Returns

- *:null*

#### Examples

```red
f: function [x][
    loop 1..x 'y [
        if y=5 [ return y*2 ]
    ]
    return x*2
]

print f 3         ; 6
print f 6         ; 10
```

## try

#### Description

Perform action and catch possible errors

#### Usage

<pre>
<b>try</b> <ins>action</ins> <i>:block</i>
</pre>

#### Returns

- *:null*

#### Examples

```red
try [
    ; let's try something dangerous
    print 10 / 0
]

; we catch the exception but do nothing with it
try? [
    ; let's try something dangerous
    print 10 / 0
]
else [
    print "something went terribly wrong..."
]

; something went terribly wrong...
```

## try?

#### Description

Perform action, catch possible errors and return status

#### Usage

<pre>
<b>try?</b> <ins>action</ins> <i>:block</i>
</pre>

#### Returns

- *:boolean*

#### Examples

```red
try? [
    ; let's try something dangerous
    print 10 / 0
]
else [
    print "something went terribly wrong..."
]

; something went terribly wrong...
```

## until

#### Description

Execute action until the given condition is true

#### Usage

<pre>
<b>until</b> <ins>action</ins> <i>:block</i>
      <ins>condition</ins> <i>:block</i>
</pre>

#### Returns

- *:null*

#### Examples

```red
i: 0
until [
    print ["i =>" i]
    i: i + 1
][i = 10]

; i => 0
; i => 1
; i => 2
; i => 3
; i => 4
; i => 5
; i => 6
; i => 7
; i => 8
; i => 9
```

## var

#### Description

Get symbol value by given name

#### Usage

<pre>
<b>var</b> <ins>symbol</ins> <i>:string</i> <i>:literal</i>
</pre>

#### Returns

- *:any*

## when?

#### Description

Check if a specific condition is fulfilled and if so, execute given action

#### Usage

<pre>
<b>when?</b> <ins>condition</ins> <i>:block</i>
      <ins>action</ins> <i>:block</i>
</pre>

#### Returns

- *:boolean*

#### Examples

```red
a: 2
case [a]
    when? [<2] -> print "a is less than 2"
    when? [=2] -> print "a is 2"
    else       -> print "a is greater than 2"
```

## while

#### Description

Execute action while the given condition is true

#### Usage

<pre>
<b>while</b> <ins>condition</ins> <i>:block</i>
      <ins>action</ins> <i>:block</i>
</pre>

#### Returns

- *:null*

#### Examples

```red
i: 0
while [i<10][
    print ["i =>" i]
    i: i + 1
]

; i => 0
; i => 1
; i => 2
; i => 3
; i => 4
; i => 5
; i => 6
; i => 7
; i => 8
; i => 9
```
