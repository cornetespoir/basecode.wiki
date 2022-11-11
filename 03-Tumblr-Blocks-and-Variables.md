_**Make sure you read the official theme docs!**_

Continuing from the HTML structure of the theme, what separates tumblr themes from regular HTML documents are the blocks and variables. These are unique to tumblr, and are required for displaying a user's blog info and posts. 

Because they are tumblr specific, if you try to copy and paste a tumblr themme onto a website outside of tumblr, it will not display things properly. 

# blocks and variables 

Blocks function like HTML tags and need opening and closing blocks. These give conditions to the content inside of it. All of the blocks look like this `{Block:Name}`. Everything inside of the block will only be rendered if those conditions are met. 

Variables represent content that will be rendered on the page. These do not need to be closed and will look like this `{Variable}`

For example, you can display a post's note count with the variable `{NoteCount}`. You can hide the note count of a post when there are 0 notes by wrapping your note count with the `{Block:NoteCount}` block.
```HTML
{Block:NoteCount}
{NoteCount}
{/block:NoteCount}
```

A review:

The variable `{NoteCount}` contains the number of notes a post has

The block `{Block:NoteCount}` represents the condition "Does this post have notes?" and if the NoteCount is greater than 0, it will display the NoteCount variable that's inside it. If not, then it will skip over the code and not display anything.

Remember the conditions for blocks will apply to everything inside of it. If I forgot to close the block, if a post has 0 notes, it will think everything under it needs to be hidden too! This will also affect closing HTML tags, causing the entire theme to break under the post. __Please close your blocks!__

If you are familiar with JS, there are some blocks that function very similar to components. These will repeat the code inside of it for every instance that the condition is met. For example, you can have up to 15 posts per page on a blog. Using the Posts block, you only need to write the HTML for a post once and the code inside of the block will be reused for each post. 

```HTML
{block:Posts}
<article></article>
{/block:Posts}
```
If you are on a page with 7 posts, then you will see 7 <article> tags. If there are 3, there will only be 3.

## User info

An important part of blog themes is displaying the user's profile picture, description, and the links necessary to navigate their blog. Since you can customize what parts of your blog info you can show/hide, tumblr has a lot of blocks and variables for this.

## images, title, and descriptions
This theme uses the [global appearance options](https://www.tumblr.com/docs/en/custom_themes#global_appearance), but the most basic variables you need are the following:

`{Title}`
`{Description}`
`{PortraitURL-128}` (there are different sizes. 128 is the largest. keep in mind this is only the url. You still need an img tag) 

Everything else depends on how much you want the user to customize.

An example of how this theme uses the global appearance options:

```HTML
  <header class="flex centered {block:ShowHeaderImage}show-header{block:ShowHeaderImage}">
     <img src="{portraitURL-96}" class="avatar {AvatarShape}">
  </header>
```

The `{Block:ShowHeaderImage}` block will render content if the user has enabled a header image on their blog. Here I'm using it to conditionally add a class. By default the header has no background image, but the show-header class in my CSS does. So when the user enables a header image, it will add the class and apply a background image!

Then, the `{portraitURL-96}` variable will render the user's profile picture at a 96px x 96px size.

Lastly the `{AvatarShape}` variable provides 'round' or 'square' based on what the user selects. I created .round and .square classes in my CSS to conditionally style the picture based on that selection.

### Links

Have you ever used a theme with an ask link that won't leave even when you turn it off? Blocks can solve that!

Normally you would create a link like this:

```HTML
<a href="/ask">Ask</a>
```
But if you use `{block:AsksEnabled}`, it will disappear when the user turns their asks off. 

A very common way to let a user create custom links is to create text inputs in the theme options. This is definitely still a way to do that, but there are some limitations. A user can only add as many links as you create options for.  Tumblr has a built in feature that allows the user to create as many links as they want, and you can render those on your theme using `{Block:HasPages}`

```HTML
{block:HasPages} <!-- conditionally renders this section if the user has created any custom pages -->
   {block:Pages} <!-- container for each page. will render multiple ones if they exist -->
     <a href={URL}> <!-- {URL} is the variable for custom page links -->
       {Label} <!-- {Label} is the variable for custom page titles -->
     </a> <!-- closing anchor tag
    {block:Pages} <!-- closing Pages block.  -->
{block:HasPages} <!-- closing HasPages block -->
```

More info on how these blocks are working:
`{block:HasPages}` is only checking for pages existing.  putting the link in here without the Pages block will not give you all the custom pages.
`{block:Pages}` is only handling a list of all of the pages. You could technically use this without HasPages, but it will try to render something even when someone doesn't have any pages which can mess up the theme.


### Localized strings

Not traditional blocks and vairables, but [localized strings](https://www.tumblr.com/docs/en/localizing_themes) are used like variables and contain content that will change based on the user's language! 


Now that you have a better understanding of how blocks and variables are used, we can move on to the most important part of a tumblr theme.


