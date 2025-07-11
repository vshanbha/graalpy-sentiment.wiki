## Application Properties

The default application properties are included in the source file [application.properties](../blob/main/src/main/resources/application.properties)

This is a Spring Boot application, so most standard configurations associated with Spring Boot and relevant to this project should just work. 
External `application.properties` file may be specified as follows

1. For Jar deployment:

```
java -jar target/graalpy-sentiment-<version>.jar --spring.config.location=/path/to/directory/application.properties
```

2. For Executable deployment: 

```
./graalpy-sentiment -Dspring.config.location=/path/to/directory/application.properties
```

More details about application configuration may be found in [Spring Documentation](https://docs.spring.io/spring-boot/how-to/properties-and-configuration.html)

### Python Code

There is only one project-specific property:

```
python.script.path=sentiment_analysis.py
```

This property suggests the name of the Python file that is used by the project, and this file is included in the jar. So there is no need to change this property. The source may be found in the file [sentiment_analysis.py](../blob/main/src/main/resources/sentiment_analysis.py).

However, should it be of interest to make minor modifications to the Python code, it can be done by providing the location of the external Python file as a Java system property: 

```
-Dexternal.python.script=/path/to/directory/sentiment_analysis.py
```

Doing so, however, opens up some risks:

* The Python dependencies used by the code are baked into the Java code at compile time by specifying them in the pom.xml, and therefore, any usage of dependencies not previously specified in the pom.xml will cause the Python code to fail.

```
<configuration>
	<packages>
		<!-- Select Python packages to install via pip. -->
		<package>textblob==0.19.0</package>
	</packages>
</configuration>
```

* The Java code assumes that the Python method sticks to its contract. Any changes to the method signature of the `analyze_sentiment` could cause the Java code to break.

### Port Number

The Spring Boot project uses the default embedded Tomcat and is configured to run on port 8080. 
This port number can be modified by either specifying the port number in the external `application.properties` or as a Java system parameter. The appropriate parameter is as per the Spring Boot standard configuration - `server.port`. 

e.g. when using the native build executable `graalpy-sentiment` the port number may be modified by simply specifying the port number as a Java System property: 

```
graalpy-sentiment -Dserver.port=5000
```

### Logging 

The standard Spring Boot logging configuration should work as is. The recommended way is to specify relevant properties in a custom `application.properties` file. Command line arguments can also be used.

e.g. Specifying Java system properties `-Dlogging.level.org.springframework.web=debug -Dlogging.file.name=out.log` at startup with the executable causes the Logs to run at `DEBUG` level for all classes under the package `org.springframework.web` and the log output is directed to the log file `out.log`

```
./graalpy-sentiment -Dlogging.level.org.springframework.web=debug -Dlogging.file.name=out.log
```

More details about customisation of logging can be found on the [Spring Boot Logging page](https://docs.spring.io/spring-boot/how-to/logging.html)
