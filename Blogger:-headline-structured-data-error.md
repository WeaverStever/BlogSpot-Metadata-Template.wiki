>A value for the <b>headline</b> field is required.

<h2>Instructions:</h2>
Download your working Blogger template.<br/> 
Create a new copy for editing.<br/>
Open the new copy with a text editor and search for all instances of class='post-title entry-title'<br/>

The code ('post-title entry-title') should appear in two places, change itemprop='name' to itemprop='headline'

<b> Original code:</b>
~~~
    <h3 class='post-title entry-title' itemprop='name'>
~~~

<b>Finished code:</b>
~~~
<!-- Commented code:
    <h3 class='post-title entry-title' itemprop='name'>
End Commented code:-->

    <h3 class='post-title entry-title' itemprop='headline'>
~~~
<h5>Explanation:</h5>
See: Schema for [headline](https://schema.org/headline)

Save and upload your new Template and test again with the [Structured Data Testing Tool](https://developers.google.com/structured-data/testing-tool/)