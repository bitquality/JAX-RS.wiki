Welcome to the JAX-RS wiki!

javax.ws.rs is the package that contains the JAX-RS API Specification.

JAX-WS specification is already included in the JDK package.You don't need to add any package.

**JAX-RS**

JAX-RS is a Java API developed by Oracle. There are multiple reference implementations of this API including Jersey, Apache CXF, RESTeasy,RESTlet etc. Or you can directly use Jax-RS API.

When you use CXF or Jersey, you dont need to include a dependency explicitly for javax.ws.rs, as it's already included as a transitive dependency for those, meaning that it will be downloaded automatically.

**Jersey**

Jersey is a reference implementation of the JAX-RS 2.0 API. Jersey is extensible and provides additional functionality to the API.

**Apache Tomcat**

Apache Tomcat is a popular, open source implementation of the Java Servlet API. A servlet is “a Java class used to extend the capabilities of servers.”

**JavaEE IDE**

Tools to support enterprise frameworks, like JavaEE or Grails, are only available in paid version. If need a free JavaEE IDE, then use Netbeans,which is similar to IntelliJ but free, or Eclipse, which is also great, but more different.

**Adding Jersey with Maven**


`<dependency>`

    `<groupId>com.sun.jersey</groupId>`

    `<artifactId>jersey-bundle</artifactId>`

    `<version>1.18.3</version>`

`</dependency>`


**JPA Packages**

The Java Persistence API provides Java developers with an object/relational mapping facility for managing relational data in Java applications. Java Persistence consists of four areas:

1. The Java Persistence API

2. The query language

3. The Java Persistence Criteria API

4. Object/relational mapping metadata

javax.persistence             - Core API

javax.persistence.criteria    - Criteria API

javax.persistence.metamodel   - Metamodel API

javax.persistence.spi         - SPI for JPA providers

