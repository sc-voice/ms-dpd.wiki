### Hyphenation
Lamentably, although our modern view now encompasses the world and beyond, our actual viewpoint has shrunk to fit rather claustrophobically in the palm of our hand. And if we wish to read while traveling, we often must rely on that tiny thing in our hand, our mobile phone. For English with its small words, a phone works fine.  However for languages such as Pali that rely on composite words, the readability of text suffers on a phone. 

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

### MS-DPD and DPD Hyphenation

MS-DPD hyphenation is simplistic and differs from DPD hyphenation, 
which relies heavily on sandhi rules and careful interpretation across the larger corpus of Pali literature.
In contrast, MS-DPD relies less on the ambiguity of sandhi rules and restricts itself to the much smaller Mahāsańghīti EBT corpus.
Also, the typographic constraints of MS-DPD are looser (i.e., "hyphenations should fit on a mobile phone screen and be found in the dictionary") than those used by the DPD.
These design criteria result in a hyphenation strategy that is coarser than DPD.
For example, we have:

| app | hyphenation
| :---- | :----
| DPD | vijjā-vimutti-phala-sacchi-kiriyāya (finer)
| MS-DPD | vijjāvimutti-phala-sacchikiriyāya (coarser)

Indeed, sometimes MS-DPD gives up entirely because it currently does not use sandhi rules:

| app | hyphenation
| :---- | :----
| DPD | pariyāya-bhatta-bhojanānuyogamanuyuttā  (āy => a-ay)
| MS-DPD | pariyāyabhattabhojanānuyogamanuyuttā (āy => ?)

### API: hyphenate(word, opts)
MS-DPD hyphenation is provided by the Dictionary class.
It has several options.

```
let dict = await Dictionary.create();
let parts = dict.hyphenate(word, opts);
```

| parameter | default | description
| :---- | :---- | :----
| maxLength | 17 | the preferred maximum length of a hyphenated component
| minLength | 5 | the minimum word length of a hyphenated component
| splitFactor | 0.5 | the position at which the word to be hyphenated is first split
| strategy | plain | hyphenation strategy (plain, ~~sandhi~~)

Example:

```
let opts = { maxLength:17, minLength:5, splitFactor:0.5 };
let word = "attahitaparahitaubhayahitasabbalokahitameva";
dict.hyphenate(word, opts);
// [ attahita, parahita, ubhayahita, sabbalokahitameva ]
```

This API is extensible and future versions of MS-DPD may include a sandhi hyphenation strategy.
