Pattern match with regular expressions against the request URL.
![](https://github.com/AllTheDucks/jshack-v1/blob/master/doc/img/urlrestriction1.png)

Some versions of Blackboard use the URL of the controller. This is essentially the user facing URL. Example:
![](https://github.com/AllTheDucks/jshack-v1/blob/master/doc/img/urlrestriction2.png)

Others use the translated URL of the JSP. Example:
![](https://github.com/AllTheDucks/jshack-v1/blob/master/doc/img/urlrestriction3.png)

In order to support all versions, it is recommended to use a Regular Expression 'OR' on both possible URL patterns. For example:

`(.*/webapps/blackboard/editGroup|.*.webapps/blackboard/groupspace/groupmgmt/edit_group\.jsp)`

When building the URL patterns, consider using the Display URL package as it will show you the URL of the current page.
 
## Example Package
An example of this restriction can be found in almost all packages.
 
# Using the URL Restriction

## Download and Install the Display URL package
This package helps you identify the URL of the page to which you wish to restrict the injection. Install it in a non-production environment. This package is necassary, because depending on which Blackboard service pack you are using, the URL will be different.
1. [[Download the Display URL package|Display-URL-Package]].
2. [[Upload the package|Uploading-a-Hack-Package]].
 
## Identify the URL of the page
_WARNING: If you wish to inject into a different injection point to the "Learning System Page", you'll first need to modify the Display URL package to inject into the same point you are._

1. Navigate to the page you want the injected content injected into. (I will use Discussion Board as an example.)
2. View the source of the frame. This varies from browser to browser. ![](https://github.com/AllTheDucks/jshack-v1/blob/master/doc/img/urlrestriction4.png)
3. Search the source code for "displayURL".![](https://github.com/AllTheDucks/jshack-v1/blob/master/doc/img/urlrestriction5.png)
4. You will see a HTML comment starting with "current Url of the page is:". This is the URL you need to use in your URL restriction.
     
## Formulate the restriction pattern
The URL restriction's value is a regular expression. This allows for quite complex and powerful restricting, but don't let it scare you if you are not familiar with them.

The URL pattern needs to match with the URL we found above including the http:// and the domain name, but we do not care about this part. We are trying to restrict based on the page the user is on, not the server. In a regular expression pattern .* (full stop, followed by an asterisk) means any character, any number of times. Therefore we can replace the parts we don't want with this:

`.*/webapps/discussionboard/do/conference`

That is pretty much it.

_Note: If there is a full stop in the URL technically you should put a \ (backslash) before it. In regular expressions a backslash means "the next character is nothing special'. That is to say \. (backslash followed by a full stop) would litterally mean a full stop, instead of any character. Your pattern will still work without it because a full stop is "any character"._

# Supporting all versions (optional but recommended)
In some environments the URL reported by Blackboard will not be the one displayed by the user. Instead it will be the path to the JSP used to render the page. To match this:

`.*/blahblah\.jsp`

We can now formulate a pattern which matches both. In a regular expression pattern | (pipe) means or. So we can combine the patterns by putting a | between them:

`.*/webapps/discussionboard/do/conference|.*/blahblah\.jsp`

You now have a pattern that supports all service packs.

## A note on URL and Request Parameter restrictions

In most places in Blackboard, there is one URL per area. For example, one for discussion boards, one for groups and one for announcements. Each area will normally have a number of pages and functions associated with it which are identified not through the URL, but through the request parameters. If you want to restrict your injection to a specific page within an area, then you will need to use a combination of the URL and [[Request Parameter|Request-Parameter-Restriction]] restrictions.