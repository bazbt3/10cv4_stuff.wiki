# Here we go, a 10C Markdown primer!

## Basics:

Most of this is 'standard' Markdown formatting.  It's designed to look OK even if not actually displayed as e.g. *italic* or **bold**.

### Text formatting:

Leave a blank line in between paragraphs, the text will run together otherwise.

`*italic*`  
*italic*

`**bold**`  
**bold**

`***italic bold***`  
***bold***

`---` (horizontal line)  
---

### Headings:

`# Heading 1`  
# Heading 1

`## Heading 2`  
## Heading 2

`### Heading 3`  
### Heading 3

etc.

---

## Lists:

### Numbered lists:

`1. One.`  
`1. Two.`  
`1. Three.`

1. One.
1. Two.
1. Three.

### Un-numbered list items:

`* List item.`  
`* Another.`  
`* More!`

* List item.
* Another.
* More!

---

## Quite tricky at first:

They're only tricky until the format sticks in memory!

### Links:

`[Link descriptive text: this is 10C](https://10centuries.org/)`

[Link descriptive text: this is 10C](https://10centuries.org/)

### Images:

Link and image codes work almost identically, the exclamation mark differentiates the link to the image which is rendered on the page, from a link to a page or file.

`![Link descriptive text for a picture](http://bazbt3.github.io/images/blog_post_workflow.jpg)`
  
![Link descriptive text for a picture](http://bazbt3.github.io/images/blog_post_workflow.jpg)

### Image with clickable link to a page (nested Markdown):

`[![Fishlegs](http://bazbt3.github.io/images/fishlegs.png)](http://bazbt3.10centuries.org/2014/02/02/a-sense-of-humour)`

[![Fishlegs](http://bazbt3.github.io/images/fishlegs.png)](http://bazbt3.10centuries.org/2014/02/02/a-sense-of-humour)

(Note that the page URL can be replaced with a link to the image to open in a new browser tab.)

---

### Special to 10C:

`[1. Footnote text]`  
Note, footnotes don't render outside of 10Centuries, there isn't official support in 'standard' Markdown for them.

Here's a fabricated sample:

The 'code':  
`The quick brown fox[1. Bushy-tailed too!] jumps over the lazy dog.  `

The output:  
The quick brown fox¹ jumps over the lazy dog.  
---

 1. Bushy-tailed too!

---



I should really create a page at 10C for this.  Code blocks currently don't render correctly in Blurbs, I'll wait until it's fixed.
