### Functions

---

<!--ts-->
   * [close](#close)
   * [open](#open)
   * [query](#query)

<!--te-->

---

## close

#### Description

Close given database

#### Usage

<pre>
<b>close</b> <ins>database</ins> <i>:database</i>
</pre>

#### Returns

- *:null*

## open

#### Description

Opens a new database connection and returns database

#### Usage

<pre>
<b>open</b> <ins>name</ins> <i>:string</i>
</pre>

#### Attributes

|Attribute|Type|Description|
|---|---|---|
|sqlite||support for SQLite databases|
|mysql||support for MySQL databases|


#### Returns

- *:database*

## query

#### Description

Execute command in given database

#### Usage

<pre>
<b>query</b> <ins>database</ins> <i>:database</i>
      <ins>command</ins> <i>:string</i>
</pre>

#### Returns

- *:null*
