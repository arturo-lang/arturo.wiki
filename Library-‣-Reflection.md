### Functions

---

<!--ts-->
   * [attr](#attr)
   * [attr?](#attr-1)
   * [attrs](#attrs)
   * [benchmark](#benchmark)
   * [help](#help)
   * [info](#info)
   * [inspect](#inspect)
   * [is?](#is)
   * [set?](#set)
   * [stack](#stack)
   * [symbols](#symbols)
   * [type](#type)

<!--te-->

---

## attr

#### Description

Get given attribute, if it exists

#### Usage

<pre>
<b>attr</b> <ins>attribute</ins> <i>:string</i>
</pre>

#### Returns

- *:null*  
- *:any*

#### Examples

```red
multiply: function [x][
    if? attr? "with" [
        x * attr "with"
    ]
    else [
        2*x
    ]
]

print multiply 5
; 10

print multiply.with: 6 5
; 60
greet: function [x][
    print ["Hello" x "!"]
    print attrs
]

greet.later "John"

; Hello John!
; [
;    later:    true
; ]
```

## attr?

#### Description

Check if given attribute exists

#### Usage

<pre>
<b>attr?</b> <ins>attribute</ins> <i>:string</i>
</pre>

#### Returns

- *:boolean*

#### Examples

```red
greet: function [x][
    if? not? attr? 'later [
        print ["Hello" x "!"]
    ]
    else [
        print [x "I'm afraid I'll greet you later!"]
    ]
]

greet.later "John"

; John I'm afraid I'll greet you later!
```

## attrs

#### Description

Get dictionary of set attributes

#### Usage

<pre>
<b>attrs</b> 
</pre>

#### Returns

- *:dictionary*

#### Examples

```red
greet: function [x][
    print ["Hello" x "!"]
    print attrs
]

greet.later "John"

; Hello John!
; [
;    later:    true
; ]
```

## benchmark

#### Description

Benchmark given code

#### Usage

<pre>
<b>benchmark</b> <ins>action</ins> <i>:block</i>
</pre>

#### Returns

- *:null*

#### Examples

```red
benchmark [
    ; some process that takes some time
    loop 1..10000 => prime?
]

; [benchmark] time: 0.065s
```

## help

#### Description

Print complete list of built-in functions

#### Usage

<pre>
<b>help</b> 
</pre>

#### Returns

- *:null*

#### Examples

```red
help

; abs      (value)   get the absolute value for given integer
; acos     (angle)   calculate the inverse cosine of given angle
; acosh    (angle)   calculate the inverse hyperbolic cosine of given angle
; ...
```

## info

#### Description

Print info for given symbol

#### Usage

<pre>
<b>info</b> <ins>symbol</ins> <i>:string</i> <i>:literal</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|get||return info as a dictionary|


#### Returns

- *:null*  
- *:dictionary*

#### Examples

```red
info 'print

; |------------------------------------------------------------------
;           print  print given value to screen with newline
; |------------------------------------------------------------------
; |          usage  print value  :any
; |
; |        returns  :null
; |------------------------------------------------------------------

print info.get 'print

; [
;    name:           print
;    description:    print given value to screen with newline
;    alias:
;    arguments:      [
;        [
;            name:           value
;            type:           [
;                :any
;            ]
;        ]
;    ]
;    attributes:     [
;    ]
;    return:         [
;        :null
;    ]
; ]
```

## inspect

#### Description

Print full dump of given value to screen

#### Usage

<pre>
<b>inspect</b> <ins>value</ins> <i>:any</i>
</pre>

#### Returns

- *:null*

#### Examples

```red
inspect 3                 ; 3 :integer

a: "some text"
inspect a                 ; some text :string
```

## is?

#### Description

Check if given parameter is of a specific datatype

#### Usage

<pre>
<b>is?</b> <ins>type</ins> <i>:type</i>
    <ins>value</ins> <i>:any</i>
</pre>

#### Returns

- *:boolean*

#### Examples

```red
is? :string "hello"       ; => true
is? :block [1 2 3]        ; => true
is? :integer "boom"       ; => false
boom: 12
print set? 'boom          ; true

print set? 'zoom          ; false
```

## set?

#### Description

Check if given variable is defined

#### Usage

<pre>
<b>set?</b> <ins>symbol</ins> <i>:literal</i>
</pre>

#### Returns

- *:boolean*

#### Examples

```red
boom: 12
print set? 'boom          ; true

print set? 'zoom          ; false
```

## stack

#### Description

Get current stack

#### Usage

<pre>
<b>stack</b> 
</pre>

#### Returns

- *:dictionary*

#### Examples

```red
10 15           ; push something to the stack
print stack

; [ 10 ]
```

## symbols

#### Description

Get currently defined symbols

#### Usage

<pre>
<b>symbols</b> 
</pre>

#### Returns

- *:dictionary*

#### Examples

```red
a: 2
b: "hello"

print symbols

; [
;    a: 2
;    b: "hello"
; ]
```

## type

#### Description

Get datatype of given value

#### Usage

<pre>
<b>type</b> <ins>value</ins> <i>:any</i>
</pre>

#### Returns

- *:type*
