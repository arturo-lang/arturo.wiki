**Functions**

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

## lower?

#### Description

Check if given string is lowercase

#### Usage

<pre>
<b>lower?</b> <ins>string</ins> <i>:string</i>
</pre>



#### Returns

- *:boolean*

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

## numeric?

#### Description

Check if given string contains a valid number

#### Usage

<pre>
<b>numeric?</b> <ins>string</ins> <i>:string</i>
</pre>



#### Returns

- *:boolean*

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

## render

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

- *:null*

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

## upper?

#### Description

Check if given string is uppercase

#### Usage

<pre>
<b>upper?</b> <ins>string</ins> <i>:string</i>
</pre>



#### Returns

- *:boolean*

## whitespace?

#### Description

Check if given string consists only of whitespace

#### Usage

<pre>
<b>whitespace?</b> <ins>string</ins> <i>:string</i>
</pre>



#### Returns

- *:boolean*