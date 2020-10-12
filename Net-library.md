**Functions**

---

<!--ts-->
   * [download](#download)
   * [mail](#mail)
   * [serve](#serve)

<!--te-->

---


## download

#### Description

Download file from url to disk

#### Usage

<pre>
<b>download</b> <ins>url</ins> <i>:string</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|as|<i>:string</i>|set target file|


#### Returns

- *:null*

## mail

#### Description

Send mail using given message and configuration

#### Usage

<pre>
<b>mail</b> <ins>recipient</ins> <i>:string</i>
     <ins>message</ins> <i>:dictionary</i>
     <ins>config</ins> <i>:dictionary</i>
</pre>



#### Returns

- *:null*

## serve

#### Description

Start web server using given routes

#### Usage

<pre>
<b>serve</b> <ins>routes</ins> <i>:dictionary</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|port|<i>:integer</i>|use given port|
|verbose||print info log|


#### Returns

- *:null*