The advanced restriction allows the construction of complex boolean expressions allowing great flexibility. The expression is parsed using [Apache Java Expression Language (JEXL)](https://commons.apache.org/proper/commons-jexl/) and must return a boolean. The [Blackboard Context object](http://library.blackboard.com/ref/af83996d-1815-4682-8b01-7fe376e9547f/blackboard/platform/context/Context.html) can be accessed via the variable 'context'. For example:

![](https://github.com/AllTheDucks/jshack-v1/blob/master/doc/img/advancedrestriction1.png)

![](https://github.com/AllTheDucks/jshack-v1/blob/master/doc/img/advancedrestriction2.png)
 
# Example
The [[Default Running Total Off package|Default-Running-Total-Off-Package]] uses an advanced restriction to check if a request parameter is 'null' or not set.