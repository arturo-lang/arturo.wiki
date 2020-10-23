### Functions

---

<!--ts-->
   * [all?](#all)
   * [any?](#any)
   * [append](#append)
   * [combine](#combine)
   * [drop](#drop)
   * [empty](#empty)
   * [empty?](#empty-1)
   * [filter](#filter)
   * [first](#first)
   * [flatten](#flatten)
   * [fold](#fold)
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

## empty

#### Description

Empty given collection

#### Usage

<pre>
<b>empty</b> <ins>collection</ins> <i>:literal</i>
</pre>

#### Returns

- *:null*

## empty?

#### Description

Check if given collection is empty

#### Usage

<pre>
<b>empty?</b> <ins>collection</ins> <i>:string</i> <i>:dictionary</i> <i>:block</i>
</pre>

#### Returns

- *:boolean*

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

## flatten

#### Description

Flatten given collection by eliminating nested blocks

#### Usage

<pre>
<b>flatten</b> <ins>collection</ins> <i>:block</i>
</pre>

#### Returns

- *:block*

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

## keys

#### Description

Get list of keys for given dictionary

#### Usage

<pre>
<b>keys</b> <ins>dictionary</ins> <i>:dictionary</i>
</pre>

#### Returns

- *:block*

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

## permutate

#### Description

Get all possible permutations of the elements in given collection

#### Usage

<pre>
<b>permutate</b> <ins>collection</ins> <i>:block</i>
</pre>

#### Returns

- *:block*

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

## sample

#### Description

Get a random element from given collection

#### Usage

<pre>
<b>sample</b> <ins>collection</ins> <i>:block</i>
</pre>

#### Returns

- *:any*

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

## size

#### Description

Get size/length of given collection

#### Usage

<pre>
<b>size</b> <ins>collection</ins> <i>:string</i> <i>:dictionary</i> <i>:block</i>
</pre>

#### Returns

- *:integer*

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

## values

#### Description

Get list of values for given dictionary

#### Usage

<pre>
<b>values</b> <ins>dictionary</ins> <i>:dictionary</i>
</pre>

#### Returns

- *:block*
