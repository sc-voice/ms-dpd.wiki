### Hyphenation
Lamentably, although our modern view now encompasses the world and beyond, our actual viewpoint has shrunk to fit rather claustrophobically in the palm of our hand. And if we wish to read while traveling, we must rely on our mobile phones. For English with its small words, a phone works fine.  However for languages such as Pali that rely on composite words, the readability of text suffers on a phone. 

<img src="https://raw.githubusercontent.com/sc-voice/ms-dpd/refs/heads/main/public/img/attahitaparahitaubhayahitasabbalokahitameva.png">

For readability, we need to hyphenate. 

> attahita-parahita-ubhayahita-sabbalokahitameva

### Hyphenation and Meaning
Sometimes a word is just the sum of its parts. "VolksWagen" is literally "Volk+Wagen" or _people's car_.

However, in other cases meanings can shift subtly as we break down words. And this meaning shift can also be compounded by ambiguous composition. For example, the word _saññānirodha_ could naively be split in several ways:

| word | meaning |
| :---- | :----
| saññānirodha | ending of perception; cessation of recognition
| saññāni-rodha | perceiving; regarding (as); with perception 
|  | obstruction; obstacle; hazard 
| saññā-nirodha | perceiving; regarding (as); with perception ... 
|  | ending (of); cessation (of); termination (of); finishing (of)...

To preserve meaning of long words, MS-DPD hyphenation is _not_ exhaustive. Hyphenation stops when the hyphenated parts are each:

* in the MS-DPD Early Buddhist Text (EBT) dictionary
* at or below `maxLength` 
* at or above `minLength`

MS-DPD hyphenation maximizes fidelity of meaning at the expense of typographic aesthetics.

```
let dict = await Dictionary.create();
let parts = dict.hyphenate(word, opts);

* **maxLength** the maximum length of a hyphenated component (17)
* **minLength** the minimum word length of hyphenated component (5)
* **splitFactor** the position at which the word to be hyphenated is first split (0.5)