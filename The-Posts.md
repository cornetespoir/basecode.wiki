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

# Post Types

Before NPF, there were only separate post types. The modern post editor is capable of supporting any kind of content you want to give it. You can have a video, audio, text, and photos in one post if you want to. But before that they were all separated. While tumblr is moving forward with NPF, legacy posts are still supported and therefore need to be included in themes too. All NPF posts are considered Text posts. 

A theme is able to render those separated posts with the post type blocks, which are all listed on the tumblr theme docs. 

(will finish later)


