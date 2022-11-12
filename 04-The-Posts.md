The post blocks and variables are arguably the most important parts of a theme. Without them it's pretty much just an about page. 

All posts are rendered with `{block:Posts}`. Nothing post related will display outside of that block. This means you should put your post element inside of these blocks.

For example

```HTML
<section>
 {block:Posts}
  <article>
  </article>
 {/block:Posts}
</section>
```
This is how I usually structure my posts. This way, all posts will be inside of the section tag, and each post will be wrapped in an article tag. 

Similar to HasPages that was mentioned in chapter 3, {block:Posts} will repeat the code inside of it for every post that needs to be rendered on the page. A common mistake is adding a hard coded ID to your post element. IDs can only be used once per page, and your posts code will be re-used every time a post is added, meaning this ID will be appearing multiple times on the page. Instead of something like this:

```HTML
<!-- do not do this -->
<article id="posts"></article>
```

Opt for classes instead. If you must use an ID, you can use the built in ID variable for a unique ID to be generated for each post.

```HTML
<article id="{PostId}" class="posts"></article>
```

# Post Types

Before NPF, there were only separate post types. The modern post editor is capable of supporting any kind of content you want to give it. You can have a video, audio, text, and photos in one post if you want to. While tumblr is moving forward with NPF, legacy posts are still supported and therefore need to be included in themes too. All NPF posts are considered Text posts. 

A theme is able to render those separated posts with the post type blocks, which are all listed on tumblr's theme docs. 

## Text Posts
Text posts are the most widely used post type, and will soon be the only "post type" following the launch of the new post editor (again, NPF posts are considered text posts). 

The blocks and variables listed on the theme docs for text posts are [{block:Text}, {Title}, and {Body}](https://www.tumblr.com/docs/en/custom_themes#text-posts), and can be used like this:

```HTML 
<section>
 {block:Posts}
  <article>
<!-- text posts -->
   {Block:Text}
<!-- Title text -->
     <h2>{Title}</h2>
<!-- Body text -->
     <div>{Body}</div>
   {/block:Text}
  </article>
 {/block:Posts}
</section>
```
This is the simplest way to display a text post, but there are more variables we can use!

### Reblogs and Original Posts

There are blocks and variables used to determine if a post was made by the blog using the theme or if it was reblogged from another user. We can use this to label replies similar to how they appear on the dashboard. 
```HTML
{block:NotReblog} {/block:NotReblog}
```
NotReblog used for content you want to appear on Original posts only. if a post was reblogged, nothing inside of these blogs will show. 

```HTML
{block:RebloggedFrom} {/block:RebloggedFrom}
```

RebloggedFrom is the reblog equivalent of NotReblog.

Let's take a look at the basic structure of a text post with the reblog chain:

```HTML
            {block:Text}
                {block:Notreblog}
                <div class="caption original-post">
                    {block:Title}
                    <h2>{Title}</h2>
                    {/block:Title}
                {Body}
                </div>
                {/block:Notreblog}
                {block:Rebloggedfrom}
                <div class="reblog-list">
                    {block:Reblogs}
                        <div class="reblogs">
                        <div class="reblog-header">
                          <a href="{permalink}" {block:isdeactivated}class="inactive"{/block:isdeactivated}>
                                {username}
                            </a>
                        </div>
                        <div class="reblog-content">
                            {Body}
                        </div>
                    </div>
                {/block:Reblogs}
            </div>
            {/block:RebloggedFrom}
        {/block:Text}
```

Here we are using the basic blocks and variables for _**original **_posts
```HTML
 {block:Notreblog}
    <div class="caption original-post">
         {block:Title}
           <h2>{Title}</h2>
         {/block:Title}
         {Body}
     </div>
{/block:Notreblog}
```

But for reblogged posts, we are also going to use the Reblogs block.

Just using {Body} will give you the old post format, the blockquotes. These aren't "wrong", but long reblog chains will get extremely squished together. Using the Reblogs block will list out each individual reblog like the dashboard does instead of a nested blockquote chain. 

Reblogs works exactly like Posts and Pages does where all of the HTML inside of it will be repeated based on how many reblogged replies there are.

```{block:IsDeactivated} {/block:IsDeactivated}``` and ```{block:IsActive} {/block:IsActive}``` can help add additional styling for blogs (in this case, we can add "deactivated" on hover like the dashboard by adding an inactive class). 

We can consolidate this more with captions and answer post replies! This text post code is fine as is, but [I included an explanation of a shorter version in the captions section](https://github.com/cornetespoir/basecode/wiki/04-The-Posts#captions).


# Photos
While text posts will be the primary post types going forward, the other post types are still important. Arguably the next most important post type to support is photos.

While creating a photo post is just under "photo", there are multiple photo types. 

The simplest way to implement these is
```HTML
         {block:Photo}
            <img src="{PhotoURL-HighRes}" alt="{photoalt}" class="photos">
        {/block:Photo}

        {block:Photoset}
            {Photoset}
        {/block:Photoset}
            
        {block:Panorama}
            <img src="{photourl-panorama}" alt="{photoalt}">
        {/block:Panorama}
```
Keep in mind that all photo posts are for legacy post types. Going forward, any posts made with the beta editor or on mobile will actually be NPF posts, so classes/styling you apply to these photo post types will not apply to the NPF posts. 

If you want to support NPF styling, you should include the ```{NewPostStyles}``` variable, which will add a stylesheet to your theme that covers NPF font families, colors, and photo styling.

[Panorama Posts](https://www.tumblr.com/docs/en/custom_themes#panorama-posts) are a pretty rare post type (in my experience), but if you want your theme to be accepted in the theme garden, you will still need to support it. 

# Captions

We have original posts and reblog trails for text posts, but what about all the other post types? That's where the Caption block comes in. 

```HTML
   {block:Caption}
            <div class="caption {block:notreblog} original-post {/block:notreblog}">
            {block:notreblog}
            {Caption}
            {/block:notreblog}
            {block:Rebloggedfrom}
                <div class="reblog-list">
                {block:Reblogs}
                <div class="reblogs">
                    <div class="reblog-header">
                        <a href="{permalink}" {block:isdeactivated}class="inactive"{/block:isdeactivated}>
                                {username}
                            </a>
                    </div>
                    <div class="reblog-content">
                        {Body}
                    </div>
                </div>
                {/block:Reblogs}
            </div>
            {/block:RebloggedFrom}
        </div>
        {/block:Caption}
```

This functions very similarly to the text posts, but uses the Caption variable instead of only Body. So, instead of listing these all separately, we can combine all of these and use the Text and Caption post blocks to render the content as needed

``` HTML
   <div class="caption {block:notreblog} original-post {/block:notreblog}">
            {block:Text}
                {block:Title}<h2>{Title}</h2>{/block:Title}
            {/block:Text}
            {block:notreblog}
            {block:caption}{Caption}{/block:caption}
            {block:Text}{body}{/block:Text}
            {/block:notreblog}
            {block:Rebloggedfrom}
                {block:Reblogs}
                <div class="reblogs">
                    <div class="reblog-header">
                        <a href="{permalink}" {block:isdeactivated}class="inactive"{/block:isdeactivated}>
                                {username}
                            </a>
                    </div>
                    <div class="reblog-content">
                        {Body}
                    </div>
                </div>
                {/block:Reblogs}
            {/block:RebloggedFrom}
        </div>
``` 

# Post Info

After you have supported all of your post types and added your captions, users will usually expect to see how many notes as post has, the date it was posted on, tags, and like/reblog buttons. These can go anywhere, but for this base code they are all at the bottom of the post, similar to the dashboard. 

I wrapped everything except the tags with the `Date` block. 

```HTML
  {block:Date}
            <div class="info flex align-center">
                <div class="perma-info">
                    <a href="/day/{Year}/{MonthNumberWithZero}/{dayofmonthwithzero}">Posted on {ShortMonth} {DayofMonth}, {Year} </a>
                {block:NoteCount} with
	            <a href="{permalink}">{NoteCountWithLabel}</a>
	            {/block:NoteCount}
	            {block:permalinkpage}
                <br>
                {block:rebloggedfrom}
                    <a href="{reblogparenturl}">
                        from {reblogparentname}
                    </a> 
                    <a href="{reblogrooturl}">
                        posted by {reblogrootname} 
                    </a>
                {/block:rebloggedfrom}
                {/block:permalinkpage}
            </div>
            <div class="like-and-reblog flex align-center">    
                {ReblogButton} {LikeButton}
            </div>
            </div>
        {/block:Date}
```

This is because all custom pages are considered text posts and will follow the same blocks + variables as your regular theme's posts. Only blog posts will have dates, though, so this will prevent any post info styling from appearing on the ask, submit, or custom pages.

Day pages aren't used often, but I included a link to them here using `/day/{Year}/{MonthNumberWithZero}/{dayofmonthwithzero}`. An easier way to add this, though, is using one of the day page [localized strings](https://www.tumblr.com/docs/en/localizing_themes).

There are a ton of different options for wording, and whether or not you want to include a link or class to the text:

![image](https://user-images.githubusercontent.com/35387318/201447644-0622ceb4-1154-482b-9fe4-685b523b1cbf.png)

These are kind of lengthy, though, so you can keep the custom made link that I included in the base code if you would prefer your own phrasing/styling.

lastly we have tags and post notes

```HTML

 {block:Hastags}
            <div class="tags">
                {block:Tags}
                <a href="{TagURL}">#{Tag}</a>
                {/block:Tags}
            </div>
 {/block:Hastags}
 {PostNotes}
```

Most of the formatting for these are done in the theme's CSS! So there is not much to the HTML here. Instead of just `{TagURL}`, though, you can use `{TagURLChrono}` to reverse the order of the tagged posts. 
