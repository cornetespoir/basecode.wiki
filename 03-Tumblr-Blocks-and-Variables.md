_**Make sure you read the official theme docs for a more complete list of blocks and variables!**_

Continuing from the HTML structure of the theme, what separates tumblr themes from regular HTML documents are the blocks and variables. These are unique to tumblr, and are required for displaying a user's blog info and posts. 

Because they are tumblr specific, if you try to copy and paste a tumblr themme onto a website outside of tumblr, it will not display things properly. 

# Blocks vs Variables 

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

***

# Extra blocks and variables

These aren't required, but are extremely useful in creating unique and customizable themes!

## Highlighted  and Related Posts

This base code utilizes the highlighted post blocks to showcase the posts that will typically appear at the top of your dashboard/mobile theme. On the preview blog, these appear under the sidebar

![image](https://user-images.githubusercontent.com/35387318/201445215-dbc21a7d-8389-4295-89e4-292663021e25.png)

They are rendered the same way HasPages and Posts work

```HTML
  {block:HasHighlightedPosts}
        <div id="highlighted">
            {block:HighlightedPosts}
               <a href="{Permalink}">
                   <img src="{PhotoURL-250}" alt="{PhotoAlt}">
               </a>
             {/block:HighlightedPosts}
         </div>
   {/block:HasHighlightedPosts}
```
For the purpose of this base code, I am only supporting images, but this can be customized further to include more content! 

It's important to wrap your highlighted post container *inside* of you HasHighlightedPosts block, that way it will only be rendered if the blog has highlighted posts (not all do!). Otherwise, you will have an empty div that can potentially mess up the layout of nearby elements. 

[Related Posts](https://www.tumblr.com/docs/en/custom_themes#related-posts) function the same way!

## PostType and TagsAsClasses

`{PostType}` and `{TagsAsClasses}`are both very powerful variables for styling your posts. PostType will return a string of that you can use to select posts by their specific type. 

This base code uses it as a class ``` <article class="{posttype}-post posts">```
In this example, if a post is a photo post, the class will end up being photo-post. Then we create a photo-post class in our CSS. This is especially useful for posts that might require more specific styling that don't need to apply to the other post types (like quote or answer posts). 

TagsAsClasses will create strings based on the tags of that individual post. I use this in one of my portfolio themes to allow users to determine the size of their posts based on those tags. That theme has a .large class, so if a user tags their post as #large, then that class will now apply to that post. 

Keep in mind that people can put whatever they want in their tags, so you might want to add something unique before this variable to avoid duplicates. Something like this:
```HTML
<article class="{posttype}-post posts-tagged-{TagsAsClasses}">
```
Here's what both of these look like in action when inspecting a photo post with the #gif tag

![image](https://user-images.githubusercontent.com/35387318/201445794-79bc85cb-64b8-42c2-8038-132234c32c1c.png)

## No Posts and Page blocks

{block:NoPosts} can be used to render  content whenever there are no posts yet on that blog. This can be used in addition to {block:NoSearchResults}

Similarly, you can use blocks to render content different content on tag, search, permalink, home, and index pages.

If I wanted to display an intro *only* on the homepage (page 1), I can put

```HTML
{block:HomePage}
<p>Hello!</p>
{/block:HomePage}
```
If I wanted something to only appear on index pages (meaning this will not appear on tag, search, or permalink pages), I would follow the same format as above but with {block:Index}.

Permalink pages are individual posts, usually after clicking on the note count or post date. These will usually have extra info on them like the list of who liked/reblogged that post. 

You can also style the ask and submit pages! All pages (other than custom layout pages and the archive) will be rendered as a text post. You can use {block:AskPage} to add additional content to your ask page. 
If I put it here, for example:

![image](https://user-images.githubusercontent.com/35387318/201446325-0a28d179-ba06-4026-913f-2ece4a97d133.png)

Then it will appear on top of the ask box:

![image](https://user-images.githubusercontent.com/35387318/201446370-28ad16f1-c174-4e57-a947-81ec099639da.png)


***

**Localized strings**

Not traditional blocks and vairables, but [localized strings](https://www.tumblr.com/docs/en/localizing_themes) are used like variables and contain content that will change based on the user's language! 


Now that you have a better understanding of how blocks and variables are used, we can move on to the most important part of a tumblr theme.


