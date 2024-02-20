
## Mixing and Combine

### Template
```
[close up:1.5; latina girl], hair type, hair type, hair color, [++hair], facial features, facial features
```

### Prompt
```
close up:1.5, latina girl, ombre|windswept, berry hair, big teeth|glossy lips
```

### Tips
1. You can combine 2 prompts by edit the template text, while we fixing the drag-drop. In example above, `hair type`, and `facial features`, Mixer character: "|"
2. Use "++" to remove the near by "coma", it cant be use on prefix and suffix also
3. use "[]" square parrenthess to mark a static words, in example above [close up:1.5; latina girl]
4. use ";" to write comma every where
5. Text to images likely will process your prompt like Array where "," (coma) is their separator. Yup, [JSON](wikipedia.org/wiki/JSON)

# More Example

### Template
```
[medium shot:1.5; japan girl], facial features, facial features, facial features, [++ and ++],
hair type, hair type, hair color, [with ++], body features
```

| prompt | generated | notes |
| --- | --- | --- |
| [medium shot:1.5; japan girl] | medium shot:1.5, japan girl | static word, ";" turn to "," |
| facial features, facial features, facial features |  watery eyes|mischievous-smile|mischievous-eyes | With Mixer character |
| [++ and ++] | and | "[++" remove previous coma, "++]" remove next coma |
| hair type, hair type | ringlets|loose-waves | With Mixer character |
| hair color | amethyst hair | |
| [with ++] | with | static word, "++]" remove next coma |
| body features | with hairy armpit features | |

### prompt
```
medium shot:1.5, japan girl, watery eyes|mischievous-smile|mischievous-eyes and ringlets|loose-waves, amethyst hair, with hairy armpit features
```

The way AI will process your "text to image prompt":

* medium shot:1.5, 
* japan girl, 
* watery eyes|mischievous-smile|mischievous-eyes and ringlets|loose-waves, 
* amethyst hair, 
* with hairy armpit features

