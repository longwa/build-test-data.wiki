## Supported Features 

* Auto generation of grails property types, including:
** [Domain objects](http://grails.org/doc/1.1/guide/5.%20Object%20Relational%20Mapping%20(GORM).html) using one-to-one, one-to-many, and many-to-many relationships.
** [Embedded Domain Objects](http://grails.org/doc/1.1/guide/5.%20Object%20Relational%20Mapping%20(GORM).html)
** String
** Date
** Boolean
** Number (Integer, Long, Float, Short, etc)
** Byte
** JodaTime classes
** Any other persistable class with a zero-argument constructor

* Most of the built-in grails constraints, including: 
** [nullable](http://grails.org/doc/1.1/ref/Constraints/nullable.html)
** [blank](http://grails.org/doc/1.1/ref/Constraints/blank.html)
** [creditCard](http://grails.org/doc/1.1/ref/Constraints/creditCard.html)
** [email](http://grails.org/doc/1.1/ref/Constraints/email.html)
** [inList](http://grails.org/doc/1.1/ref/Constraints/inList.html)
** [max](http://grails.org/doc/1.1/ref/Constraints/max.html)
** [maxSize](http://grails.org/doc/1.1/ref/Constraints/maxSize.html)
** [min](http://grails.org/doc/1.1/ref/Constraints/min.html)
** [minSize](http://grails.org/doc/1.1/ref/Constraints/minSize.html)
** [range](http://grails.org/doc/1.1/ref/Constraints/range.html)
** [size](http://grails.org/doc/1.1/ref/Constraints/size.html)
** [url](http://grails.org/doc/1.1/ref/Constraints/url.html)
** [matches](http://grails.org/doc/1.1/ref/Constraints/matches.html) - support added in BTD 2.0.3

* Constraints not directly supported 
** [scale](http://grails.org/doc/1.1/ref/Constraints/matches.html)
** [validator](http://grails.org/doc/1.1/ref/Constraints/validator.html) - custom validators can have all kinds of business logic in them and there isn't a programmatic way to interrogate this.  If the test value that's tried doesn't pass your logic, you'll need to provide a value, or mock out the calls that the validator makes so that it passes. 
** [unique](http://grails.org/doc/1.1/ref/Constraints/unique.html) - not directly supported but it's possible to specify your own unique value in a config file as demonstrated on the [Sample Code](SampleCode) page.
** [notEqual](http://grails.org/doc/1.1/ref/Constraints/notEqual.html)   - unlikely that our test data would match this, could be supported in the future

A sample value will be tried for these constraints, but is not guaranteed to work.  If the generated value doesn't work, default test data values can be given at the domain class level in a [TestDataConfig](TestDataConfig).groovy file or as a parameter to the build method.

* [TestDataConfig](TestDataConfig) file support, the config file can be used to provide default constructor values for properties if the plugin isn't giving you the values that you want