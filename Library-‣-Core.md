### Functions

---

<!--ts-->
   * [call](#call)
   * [case](#case)
   * [clear](#clear)
   * [do](#do)
   * [else](#else)
   * [exit](#exit)
   * [globalize](#globalize)
   * [if](#if)
   * [if?](#if-1)
   * [input](#input)
   * [let](#let)
   * [new](#new)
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

## case

#### Description

Initiate a case block to check for different cases

#### Usage

<pre>
<b>case</b> <ins>predicate</ins> <i>:block</i>
</pre>



#### Returns

- *:null*

## clear

#### Description

Clear terminal

#### Usage

<pre>
<b>clear</b> 
</pre>



#### Returns

- *:null*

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

## else

#### Description

Perform action, if last condition was not true

#### Usage

<pre>
<b>else</b> <ins>alternative</ins> <i>:block</i>
</pre>



#### Returns

- *:null*

## exit

#### Description

Exit program

#### Usage

<pre>
<b>exit</b> 
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|with|<i>:integer</i>|return given exit code|


#### Returns

- *:null*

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

## input

#### Description

Print prompt and get user input

#### Usage

<pre>
<b>input</b> <ins>prompt</ins> <i>:string</i>
</pre>



#### Returns

- *:string*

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

## new

#### Description

Create new value by cloning given one

#### Usage

<pre>
<b>new</b> <ins>value</ins> <i>:any</i>
</pre>



#### Returns

- *:any*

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

## prints

#### Description

Print given value to screen

#### Usage

<pre>
<b>prints</b> <ins>value</ins> <i>:any</i>
</pre>



#### Returns

- *:null*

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

## return

#### Description

Return given value from current function

#### Usage

<pre>
<b>return</b> <ins>value</ins> <i>:any</i>
</pre>



#### Returns

- *:null*

## try

#### Description

Perform action and catch possible errors

#### Usage

<pre>
<b>try</b> <ins>action</ins> <i>:block</i>
</pre>



#### Returns

- *:null*

## try?

#### Description

Perform action, catch possible errors and return status

#### Usage

<pre>
<b>try?</b> <ins>action</ins> <i>:block</i>
</pre>



#### Returns

- *:boolean*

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