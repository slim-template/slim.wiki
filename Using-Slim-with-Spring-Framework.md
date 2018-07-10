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
