We've covered how the theme is built, what the blocks and variables are, and how the posts are rendered on the page. This covers the structure, but it still needs styling and customization options.

The CSS I included in the base code utilizes CSS variables. This makes it a little easier to control the classes instead of having a bunch of blocks and variables everywhere. Also, this allows you to create external stylesheets. You just need to include the :root selector in your <style> tag, and everything else can be in an external stylesheet and still be compatible with the theme options. 

Outside of tumblr, external stylesheets are more standard. I find that most themes will not do this, though, since users will often want to edit their theme's HTML themselves. However, ideally we don't want the users to have to go into the code at all. Tumblr has a lot of options you can put in your themes for users to control almost any element of a theme. 

Your theme options will go in the `<head>` tag of your theme's HTML. They follow the same structure as meta tags and can include custom blocks, images, text, and drop downs. 

```HMTML
  <meta name="image:background" content="" />
```
This is an example of a background image option. Adding this will show up on the customize panel like this:

![image](https://user-images.githubusercontent.com/35387318/201448263-952a424d-8850-44ec-9cde-b0f096154c64.png)

You can insert these using what you put in the name attribute. in this case it will be `{image:background}`

![image](https://user-images.githubusercontent.com/35387318/201448313-9f469423-f0b9-431c-a6c7-d2b24303ee72.png)


One of the most versatile options is the custom If blocks. I included an example of one for the background image

![image](https://user-images.githubusercontent.com/35387318/201448359-1f30ed4f-74b5-43f5-8d9f-67361f403661.png)

if:background creates a toggle option for the users to turn on/off

![image](https://user-images.githubusercontent.com/35387318/201448377-b4e3dee1-1ea7-4d20-b517-8233db7a95e3.png)

Then we can use that custom block like {block:ifFullBackground} or {block:ifNotFullBackground}. 

***


Text options are also very powerful. Most of the time I see it used for captions, labels, or extra links. But it can even be used for custom widths, borders, etc! 

As nice as that is for user customization, this leaves a lot of room open for user error. If you want users to have a custom border style, you could have a {text:border style} option, and use border-style: {text:border style} in your css. but what if the user doesn't know the valid CSS values for borders? 

In these cases, it might be better to use a select option. We can still give users more control than just an on/off switch, but not so much control that they potentially add invalid CSS. This is how it would look:


```HTML
<meta name="select:border style" title="dotted" content="dotted">
<meta name="select:border style" title="solid" content="solid">
<meta name="select:border style" title="dashed" content="dashed">
```

```CSS

:root {
--border-style: {select:border style};
}

article {
border: 1px var(--border-style) black;
}
```

![image](https://user-images.githubusercontent.com/35387318/201448847-978630f0-2919-4809-aa61-56bc8d89f594.png)

***

Editing CSS can be done without editing the code with the usage of the `{CustomCSS}` variable. Put this at the bottom of your CSS so users can add their own CSS using the advanced options:

![image](https://user-images.githubusercontent.com/35387318/201448147-d6c5aea7-d7aa-4a84-bd38-86b60defb75e.png)

