Restricts injection to users in roles with which the id matches the specified regular expression.

The following example would restrict the injection to users whos role is System Administrator or User Administrator:

![](https://github.com/AllTheDucks/jshack-v1/blob/master/doc/img/rolerestriction1.png)

![](https://github.com/AllTheDucks/jshack-v1/blob/master/doc/img/rolerestriction2.png)
 
# Example
The [[Gradebook Column Protector package|Gradebook-Column-Name-Protector-Package]] prevents the name of a gradebook column being changed, but uses a restriction to prevent the injection when the user is a system administrator, allowing them to edit.