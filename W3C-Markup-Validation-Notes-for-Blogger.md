#Notes from testing blogger at https://validator.w3.org/

##XLMNS:
The HTML5 standard does not appear to support the XMLNS Dcoument type.  

    * Error: Attribute xmlns:b not allowed here. (Warning and error)
    * Error: Attribute xmlns:data not allowed here. (Warning and error)
    * Error: Attribute xmlns:expr not allowed here. (Warning and error)

Removing the definition that causes these errors is not an option, the Blogger service adds them back to the template automatically. [W3.org document types](https://www.w3.org/QA/2002/04/valid-dtd-list.html)

##Atom feed service
    * Error: Bad value service.post for attribute rel on element link: The string service.post is not a registered keyword.

If you are not using the Atom feed, it can be disabled.  Settings > Other > Site Feed > Allow Blog Feed = **None**

## < a name ='Label'>
The name attribute appears to be discontinued.  My observations so far are that the definition for class, id and name are usually identical. Replacing _name_ with the predefined _class_ seems to work and if the attribute is not defined elsewhere replacing _name_ with _id_ seems to work.

## Google PlusOne error
    * Warning: Element name g:plusone cannot be represented as XML 1.0.
    * Error: Element g:plusone not allowed as child of element div in this context. (Suppressing further errors from this subtree.)
    * Error: Self-closing syntax (/>) used on a non-void HTML element. Ignoring the slash and treating as a start tag.
    * Error: End tag div seen, but there were open elements.
    * Error: Unclosed element g:plusone

On the Simple Template, PlusOne can be disabled.
 
    **Before:**
    <b:if cond='data:top.showPlusOne'>
      <div class='goog-inline-block google-plus-share-container'><data:post.googlePlusShareTag/></div>
    </b:if>
    
    **After:**
    <!-- Don't show PlusOne button in blogposting footers
    <b:if cond='data:top.showPlusOne'>
      <div class='goog-inline-block google-plus-share-container'><data:post.googlePlusShareTag/></div>
    </b:if>
    -->

This problem appears to somewhere in the javascript code that is embedded in the template.

## Table formatting errors
    * Error: The cellpadding attribute on the table element is obsolete. Use CSS instead.
    * Error: The cellspacing attribute on the table element is obsolete. Use CSS instead.
    * Error: The border attribute on the table element is obsolete. Use CSS instead.

Instances of cellpadding, cellpadding, cellpadding from table definitions must be removed. Add the following code to the CSS area.

    /*table border*/
    .table { 
        border-collapse:collapse;
        border-spacing: 0; 
    }
    /*table cellpadding*/
    th, td {
        padding: 15px;
        text-align: left;
    }