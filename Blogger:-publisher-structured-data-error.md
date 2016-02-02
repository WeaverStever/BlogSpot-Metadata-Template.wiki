>A value for the <b>publisher</b> field is required.

<h2>Instructions:</h2>
Download your working Blogger template.<br/> 
Create a new copy for editing.<br/>
Open the new copy with a text editor 


1. <b>STOP!</b> Complete [Blogger: mainEntityOfPage structured data error](https://github.com/WeaverStever/BlogSpot-Metadata-Template/wiki/Blogger:-mainEntityOfPage-structured-data-error) before doing this step.
2. Host your organization's or blog's logo with the correct dimensions (see below) somewhere on the web.
3. Search your template for schema.org/WebPage.
4. Insert the New code within the schema.org/BlogPosting and schema.org/WebPage code blocks.
5. Change the path i.e., from http://www.myOrganization.com/OrgImage.png to your logo's URL.
6. Provide your logo's dimensions 

<b>New code:</b>
~~~
    <div itemprop='publisher' itemscope='itemscope' itemtype='https://schema.org/Organization'>
      <div itemprop='logo' itemscope='itemscope' itemtype='https://schema.org/ImageObject'>
        <!-- Schema Mods: THE FOLLOWING URL WILL FAIL -- CHANGE IT -->
        <meta itemprop='url' content='http://www.myOrganization.com/OrgImage.png'/> 
        <meta itemprop='width' content='600'/> <!-- Logos should be no wider than 600px. -->
        <meta itemprop='height' content='60'/> <!-- and no taller than 60px.-->
      </div>
      <meta itemprop='name' expr:content='data:blog.title'/>
    </div>
~~~

<i>This code can be repeated within the mobile-post includable section</i>
 
<h5>Explanation:</h5>
The Schema [Organization](https://schema.org/Organization) and [image](https://schema.org/image)  (sub-property) [logo](https://schema.org/logo) is required by [Rich Snippets](https://developers.google.com/structured-data/rich-snippets/?hl=en).

Schema hierarchy nesting (<b>this is not code</b>)
~~~
    <div ... schema.org/BlogPosting>
        <div ... schema.org/WebPage>
            <div ... schema.org/ImageObject>
            </div> 
            <div ... schema.org/Organization>
            </div>
        </div>
    </div>
~~~ 



<b>The dimensions of your logo is important..., Google states:</b>
~~~
Enabling Rich Snippets for Articles 
(https://developers.google.com/structured-data/rich-snippets/articles)

publisher (required) 	Organization 	The publisher of the article.
publisher.name (required) 	Text 	The name of the publisher.
publisher.logo (required) 	ImageObject 	The logo of the publisher.

    Logos should have a wide aspect ratio, not a square icon.
    Logos should be no wider than 600px, and no taller than 60px.
    Always retain the original aspect ratio of the logo when resizing. Ideally, logos are exactly 60px tall with width <= 600px. If maintaining a height of 60px would cause the width to exceed 600px, downscale the logo to exactly 600px wide and reduce the height accordingly below 60px to maintain the original aspect ratio.

publisher.logo.url (required) 	URL 	The URL of the logo.
publisher.logo.height (required) 	Number 	The height of the logo, in pixels.
publisher.logo.width (required) 	Number 	The width of the logo, in pixels.
~~~

Save and upload your new Template and test again with the [Structured Data Testing Tool](https://developers.google.com/structured-data/testing-tool/)
