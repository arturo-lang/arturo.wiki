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

## attr?

#### Description

Check if given attribute exists

#### Usage

<pre>
<b>attr?</b> <ins>attribute</ins> <i>:string</i>
</pre>



#### Returns

- *:boolean*

## attrs

#### Description

Get dictionary of set attributes

#### Usage

<pre>
<b>attrs</b> 
</pre>



#### Returns

- *:dictionary*

## benchmark

#### Description

Benchmark given code

#### Usage

<pre>
<b>benchmark</b> <ins>action</ins> <i>:block</i>
</pre>



#### Returns

- *:null*

## help

#### Description

Print complete list of built-in functions

#### Usage

<pre>
<b>help</b> 
</pre>



#### Returns

- *:null*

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

## inspect

#### Description

Print full dump of given value to screen

#### Usage

<pre>
<b>inspect</b> <ins>value</ins> <i>:any</i>
</pre>



#### Returns

- *:null*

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

## set?

#### Description

Check if given variable is defined

#### Usage

<pre>
<b>set?</b> <ins>symbol</ins> <i>:literal</i>
</pre>



#### Returns

- *:boolean*

## stack

#### Description

Get current stack

#### Usage

<pre>
<b>stack</b> 
</pre>



#### Returns

- *:dictionary*

## symbols

#### Description

Get currently defined symbols

#### Usage

<pre>
<b>symbols</b> 
</pre>



#### Returns

- *:dictionary*

## type

#### Description

Get datatype of given value

#### Usage

<pre>
<b>type</b> <ins>value</ins> <i>:any</i>
</pre>



#### Returns

- *:type*