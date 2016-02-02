>A value for the image field is required.

<h2>Instructions:</h2>
Download your working Blogger template.<br/> 
Create a new copy for editing.<br/>
Open the new copy with a text editor and search for data:post.firstImageUrl

The existing code only appears within the post includable (in Blogger's "Simple" template) and does not appear in the mobile-post includable. 

***No testing has been done with this code included in the mobile-post includable section. However, a quick test of Blogger's "Simple" template without any modification reports "All Good" for the mobile version. http://myBlogSpotblog.blogspot.com/?m=1 

<b> Original code:</b>
~~~
    <b:if cond='data:post.firstImageUrl'>
      <meta expr:content='data:post.firstImageUrl' itemprop='image_url'/>
    </b:if>
~~~

<b>Finished code:</b>
~~~
<!-- Commented code
    <b:if cond='data:post.firstImageUrl'>
      <meta expr:content='data:post.firstImageUrl' itemprop='image_url'/>
    </b:if>
End Commented code -->

    <div itemprop='image' itemscope='itemscope' itemtype='https://schema.org/ImageObject'>
      <b:if cond='data:post.firstImageUrl'>
        <img style='display:none;' expr:src='data:post.firstImageUrl'/>
        <meta itemprop='url' expr:content='data:post.firstImageUrl'/>
      </b:if>
      <!-- <meta itemprop='url' content='http://www.pathToDomain.com/YourImage.png'/>-->
      <meta itemprop='width' content='800'/> <!--Images should be at least 696 pixels wide.-->
      <meta itemprop='height' content='800'/>
    </div>
~~~

<h5>Explanation:</h5>
This exception is thrown when an image is included in a blogPosting. In other words, firstImageUrl examines the blog-article for the first image on the page for use with [Rich Snippets](https://developers.google.com/structured-data/rich-snippets/?hl=en).

<b>Additionally, Google states:</b>
~~~
Enabling Rich Snippets for Articles 
(https://developers.google.com/structured-data/rich-snippets/articles)

image (required) 	ImageObject 	

The representative image of the article. Only a marked-up image that directly belongs to the article should be specified.

    Images should be at least 696 pixels wide.
    Images should be in .jpg, .png, or. gif format.
    Image URLs should be crawlable and indexable.

image.url (required) 	URL 	The URL of the image.
image.height (required) 	Number 	The height of the image, in pixels.
image.width (required) 	Number 	The width of the image, in pixels. Images should be at least 696 pixels wide.
~~~

***No testing has been done with this code included in the mobile-post includable section. However, a quick test of Blogger's "Simple" template without any modification reports "All good" for the mobile version.
~~~
   http://myBlogSpotblog.blogspot.com/?m=1 
~~~

Save and upload your new Template and test again with the [Structured Data Testing Tool](https://developers.google.com/structured-data/testing-tool/)
