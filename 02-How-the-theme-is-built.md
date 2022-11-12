# HTML structure

Feel free to skip through any parts you are already familiar with. This wiki is written under the assumption that you know little HTML by default.

Tumblr themes function just like any other HTML document. The document starts off with `<!DOCTYPE html>` and the entire thing is wrapped in `<html>`. 

`<!DOCTYPE html>` is what tells the browser that we are using HTML5. It is just a declaration and is outside of/before the rest of the document.
 
`<html>` tags are the container of the entire document. Everything aside from the line above will go inside these tags.

### Quick HTML syntax overview
 
If you are unfamiliar with HTML syntax, almost all html elements will follow this format:

```HTML
<tagname attribute="value"> content </tagname>
```

These:
```HTML
<tagname> </tagname>
```
are your element tags. Different tags serve different purposes and tell the browser what it's expected to do with them. For example, your browser will know that
```HTML
<strong>bold!</strong>
```
will make your text **bold!**

Similarly, it knows that a (anchor) tags are for links. However, this
```HTML
<a>link</a>
```
won't do anything other than format your link. 

This is where attributes come in! Attributes give the browser extra information that the element tags don't provide. 

Attributes usually follow this format `attribute="value"`

For anchor tags, links are given to the browser with the href attribute
following the format above, this is what a link will look like:

```HTML
<a href="https://raw.githubusercontent.com/cornetespoir/basecode/master/base.html">my base code</a>
```
[my base code](https://raw.githubusercontent.com/cornetespoir/basecode/master/base.html)


You won't be expected to have all of these memorized! There are references of tags and attributes here:

- [HTML tags reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)

- [HTML attributes reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes)

Now onto the rest of the theme's structure!

## `<head>` tags

The head tags of an HTML document contain information that doesn't need to be displayed on the actual page. This is where stylesheets, favicons, titles, and in this case, tumblr theme options, go! Your CSS if you're using internal style tags will also go here. I will cover that more in another section. 

## `<body>` tags

This is where the actual theme is! Any text, image, videos, etc that you see on the page are being rendered in the body tag. 

This theme's body tag is separated into the following sections

- Main container
  - Sidebar
  - Post section
    - Individual posts
    - Pagination

Very loosely it can be reduced to this:

```HTML
<main> <!-- main container -->
  <aside></aside> <!-- sidebar -->
  <section> <!-- post section -->
    <article></article> <!-- individual articles -->
    <div></div> <!-- pagination -->
  </section> <!-- closing post section -->
</main> <!-- closing main container -->
```
There is much more content in the actual theme, but these are the main containers. 

Pay close attention to closing tags. Almost all tags require them. The ones that don't are called [void elements](https://developer.mozilla.org/en-US/docs/Glossary/Void_element), and are only non closable because they can never have any child elements. 

Basically, if you can put content inside of it, it needs to be closed. 

```HTML
<img src="image.png"/>
```
Has no child element. The image is the element. It doesn't need a closing tag

```HTML
<a href="/">link</a>
```
This has content in it. If I left the closing tag off, the browser would think the content under it is *also* its child, making everything under this a tag a link too!

---

Try to use semantic HTML5 tags if you can. Using only `<div>` for your containers works too, but I find that this

``` HTML
<div class="container">
<div class="header"></div>
<div class="article"></div>
</div>
```
is less clear than this

```HTML
<main>
<header></header>
<article></article>
</main>
```

***
This theme is fully functional without editing any code, so you don't need any HTML or CSS knowledge to use it. If you want to edit, and especially if you want to use this to make your own themes, I highly encourage you to get as familiar with HTML and CSS as possible. I recommend MDN web docs for more in depth explanations, but you can also use w3schools for very simple explanations. 

CSS-tricks is also very useful!