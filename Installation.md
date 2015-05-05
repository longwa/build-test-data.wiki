Easy!  Just run this grails task in the root of your project:

    grails install-plugin build-test-data

_Since Grails 2.3, it is no longer possible to install plugins using the install-plugin command._
_Plugins must be declared in the grails-app/conf/BuildConfig.groovy file._

Example:

    grails.project.dependency.resolution = {
       ...
       plugins {
           compile ":build-test-data:2.4.0"
       }
    }


Now all of your domain classes have a static build() method on them that automatically generates a valid instance and saves it to the database.  You can start using it in your tests like this without any additional configuration:
```groovy
    def author = Author.build()
```

Most domain objects should be able to be persisted without passing any parameters to build().  

For ones that can't be, or if you want to have finer control over the kind of data that they get injected with, there is a config file that gets installed at grails-app/conf/TestDataConfig.groovy.  See the [[TestDataConfig]] page for more information about the kind of control that you have over how data is automatically constructed.

See the [[BasicUsage]] page for additional quick start information.