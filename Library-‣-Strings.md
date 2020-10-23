### Functions

---

<!--ts-->
   * [capitalize](#capitalize)
   * [color](#color)
   * [levenshtein](#levenshtein)
   * [lower](#lower)
   * [lower?](#lower-1)
   * [match](#match)
   * [numeric?](#numeric)
   * [pad](#pad)
   * [prefix](#prefix)
   * [prefix?](#prefix-1)
   * [render](#render)
   * [replace](#replace)
   * [strip](#strip)
   * [suffix](#suffix)
   * [suffix?](#suffix-1)
   * [upper](#upper)
   * [upper?](#upper-1)
   * [whitespace?](#whitespace)

<!--te-->

---

## capitalize

#### Description

Convert given string to capitalized

#### Usage

<pre>
<b>capitalize</b> <ins>string</ins> <i>:string</i> <i>:literal</i>
</pre>

#### Returns

- *:null*  
- *:string*

#### Examples

```red
print capitalize "hello World"      ; "Hello World"

str: "hello World"
capitalize 'str                     ; str: "Hello World"
```

## color

#### Description

Get colored version of given string

#### Usage

<pre>
<b>color</b> <ins>string</ins> <i>:string</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|rgb|<i>:integer</i>|use specific RGB color|
|bold||bold color|
|black||black foreground|
|red||red foreground|
|green||green foreground|
|yellow||yellow foreground|
|blue||blue foreground|
|magenta||magenta foreground|
|cyan||cyan foreground|
|white||white foreground|
|gray||gray foreground|


#### Returns

- *:string*

#### Examples

```red
print color.green "Hello!"                ; Hello! (in green)
print color.red.bold "Some text"          ; Some text (in red/bold)
```

## levenshtein

#### Description

Get the Levenshtein edit distance between given strings

#### Usage

<pre>
<b>levenshtein</b> <ins>stringA</ins> <i>:string</i>
            <ins>stringB</ins> <i>:string</i>
</pre>

#### Returns

- *:integer*

#### Examples

```red
print levenshtein "for" "fur"         ; 1
print levenshtein "one" "one"         ; 0
```

## lower

#### Description

Convert given string to lowercase

#### Usage

<pre>
<b>lower</b> <ins>string</ins> <i>:string</i> <i>:literal</i>
</pre>

#### Returns

- *:null*  
- *:string*

#### Examples

```red
print lower "hello World, 你好!"      ; "hello world, 你好!"

str: "hello World, 你好!"
lower 'str                           ; str: "hello world, 你好!"
```

## lower?

#### Description

Check if given string is lowercase

#### Usage

<pre>
<b>lower?</b> <ins>string</ins> <i>:string</i>
</pre>

#### Returns

- *:boolean*

#### Examples

```red
lower? "ñ"               ; => true
lower? "X"               ; => false
lower? "Hello World"     ; => false
lower? "hello"           ; => true
```

## match

#### Description

Get matches within string using given regular expression

#### Usage

<pre>
<b>match</b> <ins>string</ins> <i>:string</i>
      <ins>regex</ins> <i>:string</i>
</pre>

#### Returns

- *:block*

#### Examples

```red
print match "hello" "hello"             ; => ["hello"]
match "x: 123, y: 456" "[0-9]+"         ; => [123 456]
match "this is a string" "[0-9]+"       ; => []
```

## numeric?

#### Description

Check if given string contains a valid number

#### Usage

<pre>
<b>numeric?</b> <ins>string</ins> <i>:string</i>
</pre>

#### Returns

- *:boolean*

#### Examples

```red
numeric? "hello"           ; => false
numeric? "3.14"            ; => true
numeric? "18966"           ; => true
numeric? "123xxy"          ; => false
```

## pad

#### Description

Align string by adding given padding (spaces)

#### Usage

<pre>
<b>pad</b> <ins>string</ins> <i>:string</i> <i>:literal</i>
    <ins>padding</ins> <i>:integer</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|center||add padding to both sides|
|right||add right padding|


#### Returns

- *:string*

#### Examples

```red
pad "good" 10                 ; => "      good"
pad.right "good" 10           ; => "good      "
pad.center "good" 10          ; => "   good   "

a: "hello"
pad 'a 10            ; a: "     hello"
```

## prefix

#### Description

Add given prefix to string

#### Usage

<pre>
<b>prefix</b> <ins>string</ins> <i>:string</i> <i>:literal</i>
       <ins>start</ins> <i>:string</i>
</pre>

#### Returns

- *:null*  
- *:string*

#### Examples

```red
prefix "ello" "h"                  ; => "hello"

str: "ello"
prefix 'str                        ; str: "hello"
```

## prefix?

#### Description

Check if string starts with given prefix

#### Usage

<pre>
<b>prefix?</b> <ins>string</ins> <i>:string</i>
        <ins>start</ins> <i>:string</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|regex||match against a regular expression|


#### Returns

- *:boolean*

#### Examples

```red
prefix? "hello" "he"          ; => true
prefix? "boom" "he"           ; => false
```

## render

**Alias:** `~`

#### Description

Render template with |string| interpolation

#### Usage

<pre>
<b>render</b> <ins>template</ins> <i>:string</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|with|<i>:dictionary</i>|use given dictionary|


#### Returns

- *:string*

#### Examples

```red
x: 2
greeting: "hello"
print ~"|greeting|, your number is |x|"       ; hello, your number is 2

data: #[
    name: "John"
    age: 34
]

print render.with: data
    "Hello, your name is |name| and you are |age| years old"

; Hello, your name is John and you are 34 years old
```

## replace

#### Description

Look for substring in given string and replace them given replacement

#### Usage

<pre>
<b>replace</b> <ins>string</ins> <i>:string</i> <i>:literal</i>
        <ins>match</ins> <i>:string</i>
        <ins>replacement</ins> <i>:string</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|regex||match against a regular expression|


#### Returns

- *:null*  
- *:string*

#### Examples

```red
replace "hello" "l" "x"           ; => "hexxo"

str: "hello"
replace 'str "l" "x"              ; str: "hexxo"
```

## strip

#### Description

Strip whitespace from given string

#### Usage

<pre>
<b>strip</b> <ins>string</ins> <i>:string</i> <i>:literal</i>
</pre>

#### Returns

- *:null*  
- *:string*

#### Examples

```red
strip "  this is a string "        ; => "this is a string"

str: "  some string  "
strip 'str                         ; str: "some string"
```

## suffix

#### Description

Add given suffix to string

#### Usage

<pre>
<b>suffix</b> <ins>string</ins> <i>:string</i> <i>:literal</i>
       <ins>ending</ins> <i>:string</i>
</pre>

#### Returns

- *:null*  
- *:string*

#### Examples

```red
suffix "hell" "o"                  ; => "hello"

str: "hell"
suffix 'str                        ; str: "hello"
```

## suffix?

#### Description

Check if string ends with given suffix

#### Usage

<pre>
<b>suffix?</b> <ins>string</ins> <i>:string</i>
        <ins>ending</ins> <i>:string</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|regex||match against a regular expression|


#### Returns

- *:boolean*

#### Examples

```red
suffix? "hello" "lo"          ; => true
suffix? "boom" "lo"           ; => false
```

## upper

#### Description

Convert given string to uppercase

#### Usage

<pre>
<b>upper</b> <ins>string</ins> <i>:string</i> <i>:literal</i>
</pre>

#### Returns

- *:null*  
- *:string*

#### Examples

```red
print upper "hello World, 你好!"       ; "HELLO WORLD, 你好!"

str: "hello World, 你好!"
upper 'str                           ; str: "HELLO WORLD, 你好!"
```

## upper?

#### Description

Check if given string is uppercase

#### Usage

<pre>
<b>upper?</b> <ins>string</ins> <i>:string</i>
</pre>

#### Returns

- *:boolean*

#### Examples

```red
upper? "Ñ"               ; => true
upper? "x"               ; => false
upper? "Hello World"     ; => false
upper? "HELLO"           ; => true
```

## whitespace?

#### Description

Check if given string consists only of whitespace

#### Usage

<pre>
<b>whitespace?</b> <ins>string</ins> <i>:string</i>
</pre>

#### Returns

- *:boolean*

#### Examples

```red
whitespace? "hello"           ; => false
whitespace? " "               ; => true
whitespace? "\n \n"           ; => true
```
