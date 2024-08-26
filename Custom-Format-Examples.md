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

Use `{{ol}}` for the current 1-based index of nesting. 

Note that, according to Markdown spec, nested items must have leading spaces + 1 more than the leading texts of its parent. For example, if the parent is `10. `, then its child should have four leading spaces, e.g. `    1.`, because `10.` is three characters. If you are sure that you will not export more than 100 tabs in a group, use 4 leading spaces.

```
{{#groups}}
{{#is_ungrouped}}
{{#links}}
{{ol}}. [{{title}}]({{url}})
{{/links}}
{{/is_ungrouped}}
{{^is_ungrouped}}
{{ol}}. {{name}}
{{#links}}
   {{ol}}. [{{title}}]({{url}})
{{/links}}
{{/is_ungrouped}}
{{/groups}}
```

```
1. [Example 1](https://example.com/1)
2. [Example 2](https://example.com/2)
3. My Group
   1. [Example 3](https://example.com/3)
   2. [Example 4](https://example.com/4)
4. [Example 5](https://example.com/5)
5. [Example 6](https://example.com/6)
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