== Supported Features ==

* Auto generation of grails property types, including:
** [[http://grails.org/doc/1.1/guide/5.%20Object%20Relational%20Mapping%20(GORM).html| Domain objects]] using one-to-one, one-to-many, and many-to-many relationships.
** [[http://grails.org/doc/1.1/guide/5.%20Object%20Relational%20Mapping%20(GORM).html|Embedded Domain Objects]]
** String
** Date
** Boolean
** Number (Integer, Long, Float, Short, etc)
** Byte
** JodaTime classes
** Any other persistable class with a zero-argument constructor

* Most of the built-in grails constraints, including: 
** [[http://grails.org/doc/1.1/ref/Constraints/nullable.html|nullable]]
** [[http://grails.org/doc/1.1/ref/Constraints/blank.html|blank]]
** [[http://grails.org/doc/1.1/ref/Constraints/creditCard.html|creditCard]]
** [[http://grails.org/doc/1.1/ref/Constraints/email.html|email]]
** [[http://grails.org/doc/1.1/ref/Constraints/inList.html|inList]]
** [[http://grails.org/doc/1.1/ref/Constraints/max.html|max]]
** [[http://grails.org/doc/1.1/ref/Constraints/maxSize.html|maxSize]]
** [[http://grails.org/doc/1.1/ref/Constraints/min.html|min]]
** [[http://grails.org/doc/1.1/ref/Constraints/minSize.html|minSize]]
** [[http://grails.org/doc/1.1/ref/Constraints/range.html|range]]
** [[http://grails.org/doc/1.1/ref/Constraints/size.html|size]]
** [[http://grails.org/doc/1.1/ref/Constraints/url.html|url]]
** [[http://grails.org/doc/1.1/ref/Constraints/matches.html|matches]] - support added in BTD 2.0.3

* Constraints not directly supported 
** [[http://grails.org/doc/1.1/ref/Constraints/scale.html|scale]]
** [[http://grails.org/doc/1.1/ref/Constraints/validator.html|validator]] - custom validators can have all kinds of business logic in them and there isn't a programmatic way to interrogate this.  If the test value that's tried doesn't pass your logic, you'll need to provide a value, or mock out the calls that the validator makes so that it passes. 
** [[http://grails.org/doc/1.1/ref/Constraints/unique.html|unique]] - not directly supported but it's possible to specify your own unique value in a config file as demonstrated on the [[SampleCode]] page.
** [[http://grails.org/doc/1.1/ref/Constraints/notEqual.html|notEqual]]   - unlikely that our test data would match this, could be supported in the future

A sample value will be tried for these constraints, but is not guaranteed to work.  If the generated value doesn't work, default test data values can be given at the domain class level in a [[TestDataConfig]].groovy file or as a parameter to the build method.

* [[TestDataConfig]] file support, the config file can be used to provide default constructor values for properties if the plugin isn't giving you the values that you want