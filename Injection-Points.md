Injection points determine where the injected content in put into the page. These are the points provided by the [Blackboard API](http://library.blackboard.com/ref/af83996d-1815-4682-8b01-7fe376e9547f/blackboard/servlet/renderinghook/RenderingHook.html). More information about the technical implementation can be found in the [[rendering hook example|Rendering-Hook-Example]].

There are four injection points available. All of these are probably too broad and [[restrictions|Restrictions]] will be required to limit the the injection to the correct page or user.

![](https://github.com/AllTheDucks/jshack-v1/blob/master/doc/img/injectionpoints.png)

# Top Frame (jsp.topFrame.start)
Injects the content into the top frame in the frame set.

# Edit Mode Toggle (tag.editModeViewToggle.start)
Content is injected beside the edit mode switch in the top right hand corner of course and organisation pages. Only users with right to edit mode will have the content injected.

# Learning System Page (tag.learningSystemPage.start)
Content is injected just before the begining of content on the learning system pages. This is mostly course and organisation pages, but sometimes will exist out of this context.

# Frameset (jsp.frameset.start)
Injects the content into the outer frameset page.