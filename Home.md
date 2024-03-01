## Overview 

This module provides support for conducting regular expression searches
and substitutions over mapped text. When the user provides a mapping
from one set of representations (REP1) to another (REP2), the input 
string is mapped from REP1 onto REP2. The regular expression operation 
is carried out over REP2. In the case of searches, the results are 
mapped back to their position in REP1 and returned as a Syllabare_Match
object, or as the relevant substrings, depending on the return type of
the underlying re function. In the case of substitutions, substituted 
portions are mapped back to characters available in REP1, when possible.
Syllabare_Match objects are designed to behave like re.Match objects, 
with a few additional attributes.  As such, the output of this library                                   
may usually be handled in the same manner as the output of the standard 
re library.

## Example Use Cases

### Syllabaries

The original motivation for syllabare was to generalize my kre library to work with any [syllabary](https://en.wikipedia.org/wiki/Syllabary). Syllabaries use single characters to represent full syllables, but linguists are often interested in looking at patterns involving individual sounds in these syllables. Adding a mapping from each characters in the syllabary to the sound sequence it represents allows user to work with data in its original form while easily identifying patterns or making substitutions on the basis of the sound sequences they represent.

### General Case

Syllabare is useful anytime your data can be represented in multiple ways, and you want to be able to search through data in one representation (REP1) based on a pattern in a different representation (REP2). Often, the second representation will be sets of features that correspond to characters/words of the initial representation.

In linguistics, we use a phonetic alphabet such as the [International Phonetic Alphabet](https://en.wikipedia.org/wiki/International_Phonetic_Alphabet) to represent speech sounds. The letters in this alphabet correspond not only to sounds, but also to the articulatory features of those sounds. For example, English consonants map onto three features: a voice setting, a place of articulation, and a manner of articulation. The word <testing> is represented in IPA as /tɛstɪŋ/, though we could also represent it as a sequence of feature sets, as below.

| IPA | Features |
| ---- | ---- |
| t | vl alveolar plosive |
| ɛ | open-mid front unrounded vowel |
| s | vl alveolar fricative |
| t | vl alveolar plosive |
| ɪ | lowered-close front unrounded vowel |
| ŋ | vd velar nasal |

The IPA representation is more compact and easier to work with, but we frequently need to refer to features as well and make substitutions on the basis of individual features. Syllabare makes it easy apply feature-based (REP2) rules on familiar (REP1) strings, as the following examples show.

```
> import syllabare as syl
> syl.set_map('maps/ipa.json')

> # Substitute voiceless (vl) sounds with their voiced (vd) counterparts
> syl.sub(r'vl', r'vd', 'tɛstɪŋ')
'dɛzdɪŋ'

> # Change the place of articulation
> syl.sub(r'alveolar', r'velar', 'tɛstɪŋ')
'kɛxkɪŋ'
```

## Mappings

One of the key features of syllabare is that users can provide it with their own mappings as a simple json file. The keys represent the characters as they will occur in the *string* of the regular expression function, while the corresponding values represent they will be identified in the *pattern* and *replacement* arguments. The format is demonstrated in the following examples, which are small portions of the included sample maps.

|Hiragana|Cherokee|IPA|
|--------|--------|---|
|{       | {      | { |
| "ぁ": "a",  | "Ꭰ": "A",   | "p": "vl bilabial plosive", |
| "あ": "A",  | "Ꭱ": "E",   | "b": "vd bilabial plosive",|
| "ぃ": "i",  | "Ꮪ": "DU",  | "m": "vd bilabial nasal", |
| "か": "KA", | "Ꮫ": "DV",  | "t": "vl alveolar plosive",|
| "が": "GA", | "Ꮬ": "DLA", | "d": "vd alveolar plosive",|
| "き": "KI", | "Ꮭ": "TLA", | "e": "close-mid front unrounded vowel",|
| "ぎ": "GI", | "ꮬ": "dla"  | "ø": "close-mid front rounded vowel",| 
| ...         | ...         | ... |
| } | } | }

When using the substitution option, syllabare will typically need to convert (or 'reconstruct') the substituted portion of the text, now in REP2, back to the appropriate form in REP1. It uses a reverse map to do this, and it will output the substituted portion as-is (in REP2) if it fails to find a mapping back to REP1. Currently, syllabare will attempt to reconstruct substituted portions of text from left to right, and it will match the longest possible key (in the reverse dictionary) at each step. For example, if the reverse dictionary contained keys {"a": "c", "ab": "d", "ba": "e"}, reconstruction of the sequence "aba" would yield "dc" rather than "ce". There are plans to implement options to provide more control over the reconstruction process in the future.

It is important to note that the choices made in the mapping itself will affect how effective your search and substitutions will be. In some cases, revising the mapping may make the data much easier to search. For example, adding some markup to the IPA mapping might make it easier to accomplish some tasks. With the following markup, we can easily target the 'manner' of articulation without worrying about features that may contain multiple words.

Marked-up IPA Mapping:
```
{
"b": "voicing/vd/ place/bilabial/ manner/plosive/",
"m": "voicing/vd/ place/bilabial/ manner/nasal/",
"x": "voicing/vl/ place/velar/ manner/fricative/",
"ʟ": "voicing/vd/ place/velar/ manner/lateral approximant/"
"k": "voicing/vl/ place/velar/ manner/plosive/,"
"ɡ": "voicing/vd/ place/velar/ manner/plosive/"
}
```

```
# Change every manner feature to "plosive"
> syl.sub("manner/(.*?)/", "manner/plosive/", "bmxʟ")
bbkg
```

## Boundaries

By default, syllabare does NOT track boundaries between input 
characters from REP1. Depending on the mapping, this may lead to
unexpected results. In such cases, the use of boundaries can provide
more control over the searches, at the expense of requiring slightly 
more complicated regular expression patterns. To use boundaries, pass in
`boundaries=True` to any function, indicate the boundary delimiter with
the `delimiter` keyword argument (';' by default), and then include the
delimiter in search pattern and/or replacement argument. The delimiter
should not be included in the input string, as it will be added
automatically. Note that when the search string contains characters not 
in REP1, delimiters are only added around characters present in REP1.
