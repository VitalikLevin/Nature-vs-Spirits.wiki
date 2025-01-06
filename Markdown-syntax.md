## Headings

# H1

```markdown
# Large
```

```html
<h1>Large</h1>
```

## H2

```markdown
## Very big
```

```html
<h2>Very big</h2>
```

### H3

```markdown
### Big
```

```html
<h3>Big</h3>
```

#### H4

```markdown
#### Medium size
```

```html
<h4>Medium size</h4>
```

##### H5

```markdown
##### Small
```

```html
<h5>Small</h5>
```

###### H6

```markdown
###### Very small
```

```html
<h6>Very small</h6>
```

## Something bold

**Bold**

```markdown
__One of the ways__
```

```markdown
**Test value**
```

```html
<strong>It is not a test value</strong>
```

## Something italic

_Italic_

```markdown
_Test value_
```

```markdown
*The second way*
```

```html
<em>Hello from 2025!</em>
```

## Very Important Text

***Bold'n'Italic***

```markdown
***Who likes lots of password stars?***
```

```markdown
___Space = %20___
```

```html
<strong><em>That's how Bold Italic looks in HTML output</em></strong>
```

## Monospace text

`Name of a branch`

```markdown
`Test value`
```

```html
<code>Hello from 2023!</code>
```

## Mistaken text

~~Here we go again.~~

```markdown
~~TODO: Paste text.~~
```

```html
<del>That was a bad game.</del>
```

## Link

[Wiki Homepage](https://github.com/vitaliklevin/nature-vs-spirits/wiki "This link leads to Homepage")

```markdown
[Reddit](https://reddit.com "Reddit Homepage")
```

```markdown
["Best" pictures from Vitaliy Levin's website](https://vitaliklevin.github.io/picofmonth/)
```

```markdown
You are going to https://google.com, aren't you?
```

```markdown
Watch the [source code][src] of this page, please.

[src]: https://raw.githubusercontent.com/wiki/VitalikLevin/Nature-vs-Spirits/Markdown-syntax.md
```

```html
<a href="https://vitaliklevin.github.io/" title="My website">My website</a>
```

## Image

![A pixel worm tries to find the content](https://vitaliklevin.github.io/files/images/not-found.png "not-found.jpg")

```markdown
![Face with Party Horn and Party Hat](https://vitaliklevin.github.io/files/svg/emoji/1f973.svg "Just a title")
```

```markdown
![Face with Party Horn and Party Hat](https://vitaliklevin.github.io/files/svg/emoji/1f973.svg)
```

```html
<img width="128px" height="128px"
  alt="Face with Party Horn and Party Hat"
  title="Face with Party Horn and Party Hat"
  src="https://vitaliklevin.github.io/files/svg/emoji/1f973.svg">
```

### Image with link

<a href="#top" title="Return to top">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/VitalikLevin/VitalikLevin.github.io/blob/d97ae9a1c7998f3a7267bccf19fe9e6cf33516e2/files/svg/top.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://github.com/VitalikLevin/VitalikLevin.github.io/blob/0d7205870a00ea47a694a5663be4421df7eedadc/files/svg/top.svg">
    <img alt="Return to top" src="https://github.com/VitalikLevin/VitalikLevin.github.io/blob/0d7205870a00ea47a694a5663be4421df7eedadc/files/svg/top.svg">
  </picture>
<a>

```markdown
[![Test Value](https://vitaliklevin.github.io/files/svg/by-sa.svg)](#a-code-block)
```

```html
<a href="#headings">
  <img src="https://vitaliklevin.github.io/files/images/nves-box.png"
    alt="Test Value">
</a>
```

## Hidden text with a summary

<details>
  <summary>What I must do today</summary>

  I must write some code today.
</details>

```html
<details>
  <summary>Test array</summary>

  Who turned off the Internet?
</details>
```

## A table

| Emoji | Description      | Code                    |
| ----- | ---------------- | ----------------------- |
| 🍔     | Hamburger        | `:hamburger:`           |
| 🎁    | A present        | `:gift:`                |
| ℹ️    | Information icon | `:information_source:`  |

```markdown
| A header | Second header    |
| -------- | ---------------- |
| Foo      | Magic word       |
| 42       | Purpose of life  |
```

## Blockquote

> Nice bike

```markdown
> Test value
```

```html
<blockquote>Test value</blockquote>
```

### Multiline

```markdown
> This text is a text-fish.
> You will go bananas after reading this bunch of words.
```

### GitHub note

> [!NOTE]
> Test value can't destroy your PC.

```markdown
> [!NOTE]
> Don't use easy passwords like `123456` or `qwerty`.
```

### GitHub warning

> [!WARNING]
> You are too weak for running.

```markdown
> [!WARNING]
> 0xDEAD is a hex meme not a word.
```

### GitHub caution

> [!CAUTION]
> This is a legacy trick.

```markdown
> [!CAUTION]
> Your password is too weak.
```

## Keycode

<kbd>Alt</kbd>+<kbd>F4</kbd>

```html
<kbd>F11</kbd>
```

## A code block

```css
/* A CSS Comment */
:root {
  font-family: "JetBrains Mono Regular", "Roboto Mono", monospace;
}
```

    ```csharp
    using UnityEngine;
    /// <summary>
    /// An XML comment to the Hello World script
    /// </summary>
    public class Foo {
        void Start() {
            Debug.Log("I am a programmer");
        }
    }
    ```

## A comment

```html
<!-- What did I write here? -->
```