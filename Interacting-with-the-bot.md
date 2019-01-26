* [Commands](#commands)
<table>
    <tr>
        <td><a href="#appendstring-string">append</a></td>
        <td><a href="#atint-index">at</a></td>
        <td><a href="#betweenstring-start-string-end--int-offset">between</a></td>
    </tr>
</table>

## Commands

About commands

##### append(string $string)

Returns a new string with $string appended.

```php
s('fòô')->append('bàř'); // 'fòôbàř'
```

##### at(int $index)

Returns the character at $index, with indexes starting at 0.

```php
s('fòôbàř')->at(3); // 'b'
```

##### between(string $start, string $end [, int $offset])

Returns the substring between $start and $end, if found, or an empty
string. An optional offset may be supplied from which to begin the
search for the start string.

```php
s('{foo} and {bar}')->between('{', '}'); // 'foo'
```
