### Functions

---

<!--ts-->
   * [module](#module)
   * [relative](#relative)

<!--te-->

---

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
