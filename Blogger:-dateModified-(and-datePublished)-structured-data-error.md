>The <b>dateModified</b> field is recommended. Please provide a value if available.<br/>

<h2>Instructions:</h2>
Download your working Blogger template.<br/> 
Create a new copy for editing.<br/>
Open the new copy with a text editor. 

New code should appear in two places (within the post includable and the mobile-post includable).

<b>Finished code:</b>
~~~
    <meta expr:content='data:post.timestamp' itemprop='datePublished'/>
    <meta expr:content='data:post.lastUpdatedISO8601' itemprop='dateModified'/>
~~~

<h5>Explanation:</h5>
The [dateModified](https://schema.org/dateModified) and [datePublished](https://schema.org/dateModified) are properties of [CreativeWork](https://schema.org/CreativeWork). However, if you have completed the [mainEntityOfPage] (https://github.com/WeaverStever/BlogSpot-Metadata-Template/wiki/Blogger:-mainEntityOfPage-structured-data-error) example, the finished code would have the the properties nested within [BlogPosting](https://schema.org/BlogPosting), which is a narrower Type of CreativeWork.

<b>Example code:</b>
~~~
              <b:includable id='post' var='post'>
    <div class='post hentry uncustomized-post-template' itemscope='itemscope' itemtype='http://schema.org/BlogPosting'>
      <meta itemscope='itemscope' itemprop='mainEntityOfPage'  itemType='https://schema.org/WebPage' expr:itemid='data:post.link ? data:post.link : data:post.url'/>
      <meta expr:content='data:post.timestamp' itemprop='datePublished'/>
      <meta expr:content='data:post.lastUpdatedISO8601' itemprop='dateModified'/>
~~~

~~~
              <b:includable id='mobile-post' var='post'>
    <div class='post hentry uncustomized-post-template' itemscope='itemscope' itemtype='http://schema.org/BlogPosting'>
      <meta itemscope='itemscope' itemprop='mainEntityOfPage'  itemType='https://schema.org/WebPage' expr:itemid='data:post.link ? data:post.link : data:post.url'/>
      <meta expr:content='data:post.timestamp' itemprop='datePublished'/>
      <meta expr:content='data:post.lastUpdatedISO8601' itemprop='dateModified'/>/>
~~~

Save and upload your new Template and test again with the [Structured Data Testing Tool](https://developers.google.com/structured-data/testing-tool/)