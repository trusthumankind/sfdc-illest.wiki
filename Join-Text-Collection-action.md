The **Join Text Collection** action concatenates a list of text values into a single text value, with delimiter, enclosure and escape character options.

![Join Text Collection action input values](https://user-images.githubusercontent.com/6706834/105354463-97957380-5bbe-11eb-9bf4-2ae757bc3402.png)

### Input values

Input Value | Description
----------- | -----------
Delimiter | A character used to separate individual text values in the given collection. Useful for formatting CSV values or a list of values to inject into a SOQL query.
Enclosure | A character used to wrap each text value. Primarily used for formatting CSV values or a list of values to inject into a SOQL query.
Escape Character | The special character prepended to the enclosure character when enclosing a value that contains the enclosure character.
Text Collection | The collection of text values to join together into a single text value.

### Examples

Text Collection | Delimiter | Enclosure | Escape Character | Output
--------------- | --------- | --------- | ---------------- | ------
a<br />b<br />c | _Don't Include_ | _Don't Include_ | _Don't Include_ | abc
a<br />b<br />c | , | _Don't Include_ | _Don't Include_ | a,b,c
a<br />b<br />c | , | " | _Don't Include_ | a,b,c
a<br />b<br />c | , | " | _Don't Include_ | "a","b","c"
a<br />b<br />`null`<br />c | , | " | _Don't Include_ | "a","b","","c"
Simon says<br />"Please, eat your peas." | , | " | \ | "Simon says","\"Please, eat your peas.\""
Simon says<br />"Please, eat your peas." | , | " | " | "Simon says","""Please, eat your peas."""