### Functions

---

<!--ts-->
   * [as](#as)
   * [to](#to)

<!--te-->

---

## as

#### Description

Format given value as given type (attribute)

#### Usage

<pre>
<b>as</b> <ins>value</ins> <i>:any</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|binary||format integer as binary|
|hex||format integer as hexadecimal|
|octal||format integer as octal|
|ascii*||transliterate string to ASCII|


#### Returns

- *:any*

#### Examples

```red
print as.binary 123           ; 1111011
print as.octal 123            ; 173
print as.hex 123              ; 7b

print as.ascii "thís ìß ñot à tést"
; this iss not a test
```

## to

#### Description

Convert value to given type

#### Usage

<pre>
<b>to</b> <ins>type</ins> <i>:type</i>
   <ins>value</ins> <i>:any</i>
</pre>

#### Returns

- *:any*

#### Examples

```red
to :string 2020               ; "2020"
to :integer "2020"            ; 2020

to :integer `A`               ; 65
to :char 65                   ; `A`

to :integer 4.3               ; 4
to :floating 4                ; 4.0

to :boolean 0                 ; false
to :boolean 1                 ; true
to :boolean "true"            ; true

to :literal "symbol"          ; 'symbol
to :string 'symbol            ; "symbol"
to :string :word              ; "word"

to :block "one two three"     ; [one two three]
```
