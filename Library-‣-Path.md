### Functions

---

<!--ts-->
   * [extract](#extract)
   * [module](#module)
   * [relative](#relative)

<!--te-->

---

## extract

#### Description

Extract components from path

#### Usage

<pre>
<b>extract</b> <ins>path</ins> <i>:string</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|directory||get path directory|
|basename||get path basename (filename+ext)|
|filename||get path filename|
|extension||get path extension|
|scheme||get scheme field from URL|
|host||get host field from URL|
|port||get port field from URL|
|user||get user field from URL|
|password||get password field from URL|
|path||get path field from URL|
|query||get query field from URL|
|anchor||get anchor field from URL|


#### Returns

- *:string*  
- *:dictionary*

## module

#### Description

Get module path for given name

#### Usage

<pre>
<b>module</b> <ins>name</ins> <i>:string</i> <i>:literal</i>
</pre>

#### Returns

- *:null*  
- *:string*

#### Examples

```red
print module 'html        ; /usr/local/lib/arturo/html.art

do.import module 'html    ; (imports given module)
```

## relative

**Alias:** `./`

#### Description

Get relative path for given path based on current script's location

#### Usage

<pre>
<b>relative</b> <ins>path</ins> <i>:string</i>
</pre>

#### Returns

- *:string*

#### Examples

```red
; we are in folder: /Users/admin/Desktop

print relative "test.txt"
; /Users/admin/Desktop/test.txt
```
