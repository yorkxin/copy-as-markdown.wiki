NOTE: this is a brainstorming, not a feature yet.

Template in Mustache language.

## Reference Style

```
{{#links}}
- [{{title}}][{{number}}]
{{/links}}

{{#links}}
[{{number}}]:{{url}}
{{/links}}
```

```
- [Example 1][1]
- [Example 2][2]
- [Example 3][3]

[1]:https://example.com/1
[2]:https://example.com/2
[3]:https://example.com/3
```

## Ordered List (Grouped)

```
{{#groups}}
{{#is_ungrouped}}
{{#links}}
{{number}}. [{{title}}]({{url}})
{{/links}}
{{/is_ungrouped}}
{{^is_ungrouped}}
{{number}}. {{name}}
{{#links}}
  {{number}}. [{{title}}]({{url}})
{{/links}}
{{/is_ungrouped}}
{{/groups}}
```

```
1. [Example 1](https://example.com/1)
2. Group A
  1. [Example 2](https://example.com/2)
  2. [Example 3](https://example.com/3)
3. [Example 4](https://example.com/4)
```

## Simple Texts

Commonly used on some hacker-friendly news websites...

```
{{#links}}[{{@index}}]{{/links}}

{{#links}}
[{{@index}}]:{{url}}
{{/links}}
```

```
[0][1][2][3]

[0]:https://example.com/1
[1]:https://example.com/2
[2]:https://example.com/3
[3]:https://example.com/4
```

## Org Mode

```
{{#links}}
+ [[{{url}}][{{title}}]]
{{/links}}
```

```
+ [[https://example.com/1][Example 1]]
+ [[https://example.com/2][Example 2]]
+ [[https://example.com/3][Example 3]]
+ [[https://example.com/4][Example 4]]
```

## MediaWiki

```
{{#links}}
* [{{url}} {{title}}]
{{/links}}
```

```
* [https://example.com/1 Example 1]
* [https://example.com/2 Example 2]
* [https://example.com/3 Example 3]
* [https://example.com/4 Example 4]
```