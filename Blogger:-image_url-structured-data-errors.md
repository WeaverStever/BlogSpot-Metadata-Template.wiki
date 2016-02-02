

> <h5>The property image_url is not recognized by Google for an object of type BlogPosting.</h5>

<h2>Instructions:</h2>
Download your working Blogger template.<br/> 
Create a new copy for editing.<br/>
Open the new copy with a text editor and search for all instances of itemprop='image_url'<br/>

The property, image_url, is not found in the [Schema](https://schema.org)

In the case of [thumbnailUrl](https://schema.org/thumbnailUrl) property, change <b>image_url</b> to <b>url</b>

<b> Original code:</b>
~~~
          <b:if cond='data:post.thumbnailUrl'>
            <meta expr:content='data:post.thumbnailUrl' itemprop='image_url'/> 
          </b:if>
~~~
<b>Finished code:</b>
~~~
          <b:if cond='data:post.thumbnailUrl'>
            <meta expr:content='data:post.thumbnailUrl' itemprop='url'/>
          </b:if>
~~~

<i>However, if an image is fully described as an [ImageObject](https://schema.org/ImageObject) the property would likely be [image](https://schema.org/image) (itemprop='image') rather than [url](https://schema.org/url).</i>  


Save and upload your new Template and test again with the [Structured Data Testing Tool](https://developers.google.com/structured-data/testing-tool/)