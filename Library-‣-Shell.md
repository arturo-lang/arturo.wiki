### Functions

---

<!--ts-->
   * [execute](#execute)
   * [list](#list)

<!--te-->

---


## execute

#### Description

Execute given shell command

#### Usage

<pre>
<b>execute</b> <ins>command</ins> <i>:string</i>
</pre>



#### Returns

- *:string*

## list

#### Description

Get files at given path

#### Usage

<pre>
<b>list</b> <ins>path</ins> <i>:string</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|select|<i>:string</i>|select files satisfying given pattern|
|relative||get relative paths|


#### Returns

- *:block*