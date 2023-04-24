Welcome to the test-wikis-in-github wiki!

# level 1 header

## level 2 header

### level 3 header

## text and links

To create a paragraph, simply create a block of text that is not separated by one or more blank lines. Blocks of text separated by one or more blank lines will be parsed as paragraphs.

If you want to create a line break, end a line with two or more spaces, then hit Return/Enter.

### links



Markdown has two types of links: inline and reference. For both types of links, the text you want to display to the user is placed in square brackets. For example, if you want your link to display the text “GitHub”, you write \[GitHub\].

To create an inline link, create a set of parentheses immediately after the brackets and write your URL within the parentheses. (e.g., \[GitHub\](https://github.com/)). Relative paths are allowed in inline links.

To create a reference link, use two sets of square brackets. \[\[my internal link\|internal-ref\]\] (escaping two sets of square brackets doesn't work on github) will link to the internal reference internal-ref (like this: [[my internal link|internal-ref]]).


[link to google](google.com)

link to a page about a [green frog](green/frog.md).

link to a [[ section | green/frog#some-header ]] in a page about a green frog.

![an image of a tree](https://upload.wikimedia.org/wikipedia/commons/e/eb/Ash_Tree_-_geograph.org.uk_-_590710.jpg)

Markdown image syntax looks a lot like the syntax for links; it is essentially the same syntax preceded by an exclamation point (!). For example, if you want to link to an image at https://github.com/unicorn.png with the alternate text My Unicorn, you would write \!\[My Unicorn\](https://github.com/unicorn.png).

### emphasis

Asterisks (\*) and underscores (\_) are treated as emphasis and are wrapped with an \<em\> tag, which usually displays as italics in most browsers. Double asterisks (\**) or double underscores (\__) are treated as bold using the \<strong\> tag. To create italic or bold text, simply wrap your words in single/double asterisks/underscores. For example, \*\*My double emphasis text\*\* becomes **My double emphasis text**, and \*My single emphasis text\* becomes *My single emphasis text*.


**bold text**

_italics_

You can indicate code like `this`.

To create inline spans of code, simply wrap the code in backticks (\`). Markdown will turn \`myFunction\` into `myFunction`.

## lists

Markdown supports both ordered and unordered lists. To create an ordered list, simply prefix each line with a number (any number will do — this is why the editor only uses one number.) To create an unordered list, you can prefix each line with *, + or -.

List items can contain multiple paragraphs, however each paragraph must be indented by at least 4 spaces or a tab.

* unordered list element 1
* unordered list element 2

1. ordered list element 1
2. ordered list element 2

## blockquote

> something something text

## code blocks

Markdown wraps code blocks in pre-formatted tags to preserve indentation in your code blocks. To create a code block, indent the entire block by at least 4 spaces or one tab. Markdown will strip the extra indentation you’ve added to the code block.

    function printNumber(x) {
      console.log(`number is: ${x}`);
    }

## horizontal rule

Horizontal rule looks like this:

***

Horizontal rules are created by placing three or more hyphens, asterisks or underscores on a line by themselves. Spaces are allowed between the hyphens, asterisks or underscores.
