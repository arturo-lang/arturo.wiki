### Functions

---

<!--ts-->
   * [exists?](#exists)
   * [read](#read)
   * [unzip](#unzip)
   * [write](#write)
   * [zip](#zip)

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
if exists? "somefile.txt" [
    print "file exists!"
]
```

## read

**Alias:** `<<`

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
; reading a simple local file
str: read "somefile.txt"

; also works with remote urls
page: read "http://www.somewebsite.com/page.html"

; we can also "read" JSON data as an object
data: read.json "mydata.json"

; or even convert Markdown to HTML on-the-fly
html: read.markdown "## Hello"     ; "<h2>Hello</h2>"
```

## unzip

#### Description

Unzip given archive to destination

#### Usage

<pre>
<b>unzip</b> <ins>destination</ins> <i>:string</i>
      <ins>original</ins> <i>:string</i>
</pre>

#### Returns

- *:null*

#### Examples

```red
unzip "folder" "archive.zip"
```

## write

**Alias:** `>>`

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
; write some string data to given file path
write "somefile.txt" "Hello world!"

; we can also write any type of data as JSON
write.json "data.json" myData
```

## zip

#### Description

Zip given files to file at destination

#### Usage

<pre>
<b>zip</b> <ins>destination</ins> <i>:string</i>
    <ins>files</ins> <i>:block</i>
</pre>

#### Returns

- *:null*

#### Examples

```red
zip "dest.zip" ["file1.txt" "img.png"]
```
