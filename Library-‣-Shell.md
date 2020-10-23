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

#### Examples

```red
print execute "pwd"
; /Users/admin/Desktop

split.lines execute "ls"
; => ["tests" "var" "data.txt"]
```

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

#### Examples

```red
loop list "." 'file [
   print file
]

; ./tests
; ./var
; ./data.txt

loop list.relative "tests" 'file [
   print file
]

; test1.art
; test2.art
; test3.art
```
