* [Commands](#commands)
<table>
    <tr>
        <td><a href="#keyword">keyword</a></td>
        <td><a href="#tag">tag</a></td>
        <td><a href="#title-not-implemented-yet">title (not implemented)</a></td>
        <td><a href="#transformlink-not-implemented-yet">transformlink (not implemented)</a></td>
    </tr>
</table>

## Commands

Commands are recognized by the bot when commented on the page posts. 
Every time the bot runs checks the last post for commands and uses the first valid comment it finds (starts searching by most recent).

##### keyword

The bot will use the keywords given in his next search.
* Keywords must be separated by spaces.
* Min 1 keyword, Max 3 keywords.
* Max keyword length 20 chars.

```
keyword <k1> <k2> <k3>
```
Note keyword search with multiple keywords might be vague since returns results that have the keywords in the their title, description, or keywords for deviation search, name, group tagline, description, custom tag for group search, etc.

##### tag

The bot will use the tags given in his next search.
* Tags must be separated by spaces.
* Min 1 tag, max 3 tags.
* Max tag length 20 chars.

```
tag <t1> <t2> <t3>
```

##### title (**not implemented yet**)

The bot will use the title given in his next search.

```
title <t>
```

##### transform-link (**not implemented yet**)

Transforms the DeviantArt link given

```
transform-link <link>
```


