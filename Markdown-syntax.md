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

## Very Important Text

***Bold'n'Italic***

```markdown
***Who likes lots of password stars?***
```

```markdown
___Space = %20___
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

[Wiki Homepage](https://github.com/vitaliklevin/nature-vs-spirits/wiki)

```markdown
[Best pictures from Vitaliy Levin's website](https://vitaliklevin.github.io/picofmonth/)
```

```markdown
You are going to https://google.com, aren't you?
```

```markdown
Visit [README file][readmefile], please.

[readmefile]: https://github.com/vitaliklevin/nature-vs-spirits#readme
```

```html
<a href="https://vitaliklevin.github.io/" title="My website">My website</a>
```

## Image

![A pixel worm tries to find the content](https://vitaliklevin.github.io/files/images/not-found.png)

```markdown
![Face with Party Horn and Party Hat](https://vitaliklevin.github.io/files/svg/1f973.svg)
```

```html
<img width="128px" height="128px"
  alt="Face with Party Horn and Party Hat"
  title="Face with Party Horn and Party Hat"
  src="https://vitaliklevin.github.io/files/svg/1f973.svg">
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
[![Test Value](https://vitaliklevin.github.io/files/svg/1f4e1.svg)](#a-code-block)
```

```html
<a href="#headings" title="Test Value">
  <img src="https://vitaliklevin.github.io/files/images/nves-box.png"
    alt="Test Value">
</a>
```

## An array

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

| Smile         | Description      |
| ------------- | ---------------- |
| 🍔            | Hamburger        |
| 🎁            | A present        |
| ℹ️            | Information icon |

```plain
| A header | It is also a header        |
| -------- | -------------------------- |
| Foo      | Programmers like this word |
| Bug      | They hate this word        |
```

## Note

> Nice bike

```markdown
> Test value
```

```html
<blockquote>Test value</blockquote>
```

## Keycode

<kbd>Alt+F4</kbd>

```html
<kbd>Test value</kbd>
```

## A code block

```csharp
using UnityEngine;
public class Example: MonoBehaviour {
    // It is a comment in a C Sharp script.
    private int myBrains;
    void Start() {
        myBrains = 0;
    }
}
```

    ```csharp
    using UnityEngine;
    /// <summary>
    /// An XML comment to the one of the worst scripts ever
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