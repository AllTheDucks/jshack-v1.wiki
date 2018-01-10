This is the content that is injected into the page using the [[rendering hook|Rendering-Hook-Example]] into the [[injection points|Injection-Points]].
 
# Velocity Templates
The injected content is parsed by [Apache Velocity Templates](https://velocity.apache.org/) prior to injection to the page. this means that you can use all velocity templating syntax (such as #if, #foreach, etc) will work.

In addition, JSHack makes the other parameters available to velocity:

## Blackboard Context
The [Blackboard context](http://library.blackboard.com/ref/af83996d-1815-4682-8b01-7fe376e9547f/blackboard/platform/context/Context.html) is available through the "context" variable. Example:
![](https://github.com/AllTheDucks/jshack-v1/blob/master/doc/img/injectedcontent1.png)
![](https://github.com/AllTheDucks/jshack-v1/blob/master/doc/img/injectedcontent2.png)
 
## Resource Path
Reference [[resources|Resources]] using the "resourcepath" variable. Example:
![](https://github.com/AllTheDucks/jshack-v1/blob/master/doc/img/injectedcontent3.png)
![](https://github.com/AllTheDucks/jshack-v1/blob/master/doc/img/injectedcontent4.png)
