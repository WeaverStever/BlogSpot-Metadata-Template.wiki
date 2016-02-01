<h2>Insructions:</h2>

Download your working Blogger template.<br/> 
Create a new copy for editing.<br/>
Open the new copy and search for all instances of itemprop='blogId (and or) itemprop='postId<br/>

<i>A quick search at [Schema.org](https://schema.org/) reveals that these properties are not supported and the itemType:[BlogPosting](https://schema.org/BlogPosting) has no suitable replacement.</i>

<b> Original code:</b>
~~~
     <meta expr:content='data:blog.blogId' itemprop='blogId'/>
     <meta expr:content='data:post.id' itemprop='postId'/>
~~~
<b>Can be commented (or deleted), so that the lines of code are not executed:</b>
~~~
   <!-- Commented section
     <meta expr:content='data:blog.blogId' itemprop='blogId'/>
     <meta expr:content='data:post.id' itemprop='postId'/>
    End Commented section -->
~~~

Save and upload your new Template and test again with the [Structured Data Testing Tool](https://developers.google.com/structured-data/testing-tool/)