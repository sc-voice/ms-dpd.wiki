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

Splitting words too much leads to a dilution of meaning (is it an "obstacle to perception" or "cessation of perception"?).
And since meaning is so important in a dictionary, we should preserve meaning by being very conservative about hyphenation.
For this reason, MS-DPD hyphenation is _not_ exhaustive.
MS-DPD hyphenation stops when the hyphenated parts are each:

* in the MS-DPD Early Buddhist Text (EBT) dictionary
* at or below `maxLength` 
* at or above `minLength`

MS-DPD prioritizes the meaning of a word over typographic aesthetics.

### API: hyphenate(word, opts)

```
let dict = await Dictionary.create();
let parts = dict.hyphenate(word, opts);
```

| parameter | default | description
| :---- | :---- | :----
| maxLength | 17 | the preferred maximum length of a hyphenated component
| minLength | 5 | the minimum word length of a hyphenated component
| splitFactor | 0.5 | the position at which the word to be hyphenated is first split

Example:

```
let opts = { maxLength:17, minLength:5, splitFactor:0.5 };
let word = "attahitaparahitaubhayahitasabbalokahitameva";
dict.hyphenate(word, opts);
// [ attahita, parahita, ubhayahita, sabbalokahitameva ]
```