### Functions

---

<!--ts-->
   * [exists?](#exists)
   * [read](#read)
   * [write](#write)

<!--te-->

---

## exists?

#### Description

Check if given file exists

#### Usage

<pre>
<b>exists?</b> <ins>file</ins> <i>:string</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|dir||check for directory|


#### Returns

- *:boolean*

#### Examples

```red
if exists? "somefile.txt" [ print "file exists!" ]
```

## read

#### Description

Read file from given path

#### Usage

<pre>
<b>read</b> <ins>file</ins> <i>:string</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|lines||read file lines into block|
|json||read json file into a valid value|
|csv||read CSV file into a block of rows|
|withHeaders||read CSV headers|
|html*||read html file into node dictionary|
|markdown*||read markdown and convert to html|
|binary||read as binary|


#### Returns

- *:string*  
- *:binary*  
- *:block*

#### Examples

```red
str: read "somefile.txt"
page: read "http://www.somewebsite.com/page.html"
data: read.json "mydata.json"
md: read.markdown "## Hello" ; "<h2>Hello</h2>"
```

## write

#### Description

Write content to file at given path

#### Usage

<pre>
<b>write</b> <ins>file</ins> <i>:string</i>
      <ins>content</ins> <i>:any</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|json||write value as json|
|binary||write as binary|


#### Returns

- *:null*

#### Examples

```red
write "somefile.txt" "Hello world!"
write.json "data.json" myData
```
