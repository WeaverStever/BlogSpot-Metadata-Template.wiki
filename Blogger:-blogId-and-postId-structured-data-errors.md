>The property <b>blogId</b> is not recognized by Google for an object of type BlogPosting.<br/>The property <b>postId</b> is not recognized by Google for an object of type BlogPosting.

<h2>Instructions:</h2>

Download your working Blogger template.<br/> 
Create a new copy for editing.<br/>
Open the new copy in a text editor and search for all instances of itemprop='blogId' (and or) itemprop='postId'<br/>

<i>A quick search at [Schema.org](https://schema.org/) reveals that these properties are not supported and the itemType:[BlogPosting](https://schema.org/BlogPosting) has no suitable replacement.</i>

<b> Original code:</b>
~~~
     <meta expr:content='data:blog.blogId' itemprop='blogId'/>
     <meta expr:content='data:post.id' itemprop='postId'/>
~~~
<b>Updated code:</b>
~~~
   <!-- Commented section
     <meta expr:content='data:blog.blogId' itemprop='blogId'/>
     <meta expr:content='data:post.id' itemprop='postId'/>
    End Commented section -->
           
    <meta expr:content='data:blog.blogId'/>
    <meta expr:content='data:post.id'/>
~~~

Save and upload your new Template and test again with the [Structured Data Testing Tool](https://developers.google.com/structured-data/testing-tool/)


