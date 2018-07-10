    Work in progress!

Slim is the best web templating framework for Ruby (my opinion :) ), but it is also the best web templating framework for Java!

While maintaining a mature Java web project using the [Spring Framework](https://projects.spring.io/spring-framework), we had to switch out our JSP templates for something supported by Spring Boot.  Maybe we didn't **have** to, but we had been using Slim for a while in our Rails applications, so we wanted to see if using Slim with Spring Framework, especially Spring MVC, was possible and how well it would play.

Since our application has many templates, an important factor for success would be the ability to migrate one template at a time while keeping the application functional.  This would make including JSP into Slim templates and vice versa necessary.

Our JSPs use plenty of Spring MVC specific context like command beans, and these would have to be accessed by the Slim templates.

All in all the conversion has been very pleasant, and we have not met any show-stoppers.  We now use Slim templates happily in our Java Spring Framework application.

For the details on how we did the conversion, read on!

## Configuring Maven to include JRuby and Slim gems
Add to pom.xml:
```xml
<dependencies>
  <dependency>
    <groupId>org.jruby</groupId>
    <artifactId>jruby</artifactId>
    <version>9.1.8.0</version>
  </dependency>
  <dependency>
    <groupId>rubygems</groupId>
    <artifactId>slim</artifactId>
    <version>3.0.7</version>
    <type>gem</type>
  </dependency>
</dependencies>

<build>
  <plugins>
    <plugin>
      <groupId>de.saumya.mojo</groupId>
      <artifactId>gem-maven-plugin</artifactId>
      <version>1.1.5</version>
      <configuration>
        <includeRubygemsInResources>true</includeRubygemsInResources>
      </configuration>
      <executions>
        <execution>
          <goals>
            <goal>initialize</goal>
          </goals>
        </execution>
      </executions>
    </plugin>
  </plugins>

  <pluginManagement>
    <plugins>
      <!--This plugin's configuration is used to store Eclipse m2e settings
        only. It has no influence on the Maven build itself. -->
      <plugin>
        <groupId>org.eclipse.m2e</groupId>
        <artifactId>lifecycle-mapping</artifactId>
        <version>1.0.0</version>
        <configuration>
          <lifecycleMappingMetadata>
            <pluginExecutions>
              <pluginExecution>
                <pluginExecutionFilter>
                  <groupId>de.saumya.mojo</groupId>
                  <artifactId>gem-maven-plugin</artifactId>
                  <versionRange>[1.1.5,)</versionRange>
                  <goals>
                    <goal>initialize</goal>
                  </goals>
                </pluginExecutionFilter>
                <action>
                  <execute>
                    <runOnIncremental>false</runOnIncremental>
                  </execute>
                </action>
              </pluginExecution>
            </pluginExecutions>
          </lifecycleMappingMetadata>
        </configuration>
      </plugin>
    </plugins>
  </pluginManagement>
</build>

<repositories>
  <repository>
    <id>rubygems-release</id>
    <url>http://rubygems-proxy.torquebox.org/releases</url>
  </repository>
</repositories>
```

## Configuring Spring to utilize JRuby
Add to Spring config:
```java
@Bean
public ScriptTemplateConfigurer jrubyConfigurer() {
  ScriptTemplateConfigurer configurer = new ScriptTemplateConfigurer();
  configurer.setEngineName("jruby");
  configurer.setScripts("ruby/load_slim.rb");
  configurer.setRenderFunction("render_slim");
  return configurer;
}
```
Add a folder called `ruby` in `src/main/resources` and create a file called `load_slim.rb`:
```ruby
require 'ruby/render_slim'

# This file is loaded once for every view that is instantiated.
# It uses (requires) a separate file to avoid loading the same code multiple times.
```

## Hooking into the ViewResolver
Add to Spring config:
```java
@Bean
public ViewResolver scriptTemplateViewResolver() {
  ScriptTemplateViewResolver resolver = new ScriptTemplateViewResolver();
  resolver.setPrefix("/WEB-INF/views/");
  resolver.setSuffix(".slim");
  return resolver;
}
```



## Setting up Slim rendering

## Adding layout handling

## Handling context variables

## Handling includes from Slim templates

## Handling includes from JSP templates
