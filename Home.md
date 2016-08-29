
# Liferay Proof of Concept

This project is a proof of concept of Liferay integration with Spring

# Overview

Liferay is a web portal and it seems to be heavy, difficult to use and cumbersome in comparison with Magnolia or Hippo CMS. I’ve heard several negative opinions about Liferay, is there any particular reason to use it over Magnolia CMS?

There is no Pluralsight material available on Liferay (nor Magnolia for that matter)

Article on differences between portal and CMS:

 http://www.cmswire.com/cms/web-cms/portals-vs-web-cms-whats-the-difference-013713.php

Business overview: 

https://www.youtube.com/watch?v=WP6MdpCW3sU

# Technicalities

## OSGI

Liferay uses OSGI modular architecture, so in theory it should be extendable in a standard way, info:

https://www.osgi.org/developer/

https://dev.liferay.com/develop/tutorials/-/knowledge_base/7-0/osgi-and-modularity

## Portlets

To deliver the content, portlet standard is used, info:

https://en.wikipedia.org/wiki/Java_Portlet_Specification

http://download.oracle.com/otndocs/jcp/portlet-2.0-fr-oth-JSpec/

http://docs.spring.io/spring-framework/docs/current/spring-framework-reference/html/portlet.html

https://dev.liferay.com/develop/tutorials/-/knowledge_base/7-0/liferay-mvc-portlet

http://www.opensource-techblog.com/2012/07/create-liferay-portlet.html

Apparently, portlet have unfavorable opinion in the community, to quote:
* portlets require you to write special code that can only be hosted and run in a special server;
* every portlet server vendor has custom extensions/configurations/additional abilities so it's not trivial to change server vendors;
* portlets seem to be overly complex to cover functionality that 90% of people wanting to use it don't need

Portlets feel as if they were designed for the state of web development as it was in the mid to late 90s (pre-AJAX). But they are ill-suited for today's web development environments (AJAX, single-page rich web apps, etc.) that assume you have complete control of the request/response cycle.

Portlet are described as parallel to Servlet technology. No one uses bare Servlets nowadays.

There is no guide on portlets spring.io, despite portlet mvc being a separate chapter in spring framework reference

Also, there is no material on portlets on pluralsight, which is also a sign that it’s an irrelevant technology

Portlet strength is dual phase (action / render) request, but basically the same advantage is granted by using client side rich single page application architecture (e.g. AngularJS)

Content might be rendered using JSF which is server side framework. Well-grounded yet obsolete nowadays – not recommended. There is also supposedly good integration with Vaadin which is also server side web framework based on Java compiled to Java Script – good for larger projects with complex front end, but not so popular as JSF or AngularJS.

## Some additional materials
There are official developer materials (with lots of broken links…):

https://dev.liferay.com/

## Blogs:

http://liferayiseasy.blogspot.com/

http://www.liferaysavvy.com/

## GitHub

Spring portlet mvc without Liferay

https://github.com/exo-addons/sample-springmvc-portlet

# Spring Integration

Liferay has its own mvc framework, but can be used with Spring instead. 

## YouTube materials

An example hello world tutorial regarding Liferays MVC with maven: 

https://www.youtube.com/watch?v=INZWuhOhzMw

Example tutorial on Spring MVC integration (low quality audio and burdensome accent though): 

https://www.youtube.com/watch?v=P8H4CvL4mzA

## Blogs

Spring MVC integration articles / tutorials / guides:

https://dev.liferay.com/develop/tutorials/-/knowledge_base/7-0/spring-mvc

Similar articles, mostly for older 6.2 version, published in 2015

http://blog.mimacom.com/how-to-develop-portlets-with-spring-mvc-portlet-in-liferay-2/

http://www.liferaysavvy.com/2015/08/liferay-spring-portlet-tutorial.html

http://liferayiseasy.blogspot.com/2015/02/spring-mvc-portlet-in-liferay.html

Even older (published in 2012), for Liferay 6.1 but looks quite exhaustive:

http://www.opensource-techblog.com/2012/09/spring-mvc-portlet-in-liferay.html

Reportedly, it’s difficult or impossible to integrate Liferay with Spring boot embedded server, therefore external server might be required.

Some maven artifacts:
 https://mvnrepository.com/artifact/com.liferay.portal/com.liferay.portal.kernel/2.0.0

## GitHub

There are some examples of integration on GitHub: 

https://github.com/search?utf8=%E2%9C%93&q=liferay+spring

Example with Spring Boot:

https://github.com/tmoreira2020/spring-boot-liferay-portlet

Example without Spring Boot:

https://github.com/vernaillen/liferay7-springmvc-portlet

This one looks decent, but it’s for 6.2 version: 

https://github.com/psvehla/liferay-spring-mvc-portlet

# Proof of Concept

I’ve created my own repo with Proof of Concept available at: 

https://github.com/Gvaireth/LiferayTest, 

Approximate steps I performed are as follows:

* Create a standard Spring web application (with a help of Spring Initializr online tool)
* Package as war
* Project facets in Eclipse: Java 8, Dynamic Web Module
* Tweak Application with suitable annotations and implement SpringBootServletInitializer
* Prepare a controller with a mapping to hello world jsp page
* Configure deployment on external Tomcat 8, set context and deployment assembly directories
* Run maven install, publish and check if spring context loads and if the page responds, the start page should be available under: http://localhost:8080/LiferayTest/start, assuming you have the same port and context configured
* If jsp is displayed unparsed, add tomcat-embed-jasper to pom
* Add com.liferay.portal.kernel dependency to pom
* Add spring-webmvc-portlet to pom
* Add context param specifying spring-portlet.xml location
* Create portlet.xml under WEB-INF
* Create spring-portlet.xml Under WEB-INF
* Add javax.portlet dependency to pom
* Create PortletController class (unused for now)
* Create ViewController class with render and action mappings via annotations 
* Create init.jsp, first.jsp and second.jsp under views directory
* Add jstl dependency to pom


## Todo
* Display something using actual portlet instead of Spring MVC
* Use LiferayPortlet on top of standard portlets
* Display something that uses some interesting Liferay specific features
* Integrate with database via Hibernate framework

##Problems
* com.liferay.portal.kernel.servlet.PluginContextListener is not annotated with @WebListener, so it can't be added programmatically as listener. Solutions: Extend the class and add annotation or back off from programmatic configuration which is a standard in Spring boot...
* Adding PluginContextListener to class apth causes npe on Tomcat startup at com.liferay.portal.kernel.util.ClassLoaderPool.register(ClassLoaderPool.java:87), there is a bug for that: https://issues.liferay.com/browse/LPS-62198, but it's not fixed in 2.0.0 release from march 2016, nor in 2.8.0 release from august
* Bare Spring portlet mvc doesn't work yet

# Tools

There is a Liferay plugin for Eclipse (Liferay IDE 3.0.0), adding some new project options, new perspectives and migration from 6 to 7 problems view (if their only view is for problems, it’s not a good sign…)

http://www.opensource-techblog.com/2012/07/configure-liferay-with-eclipse.html

There is also a preinstalled package, proudly called Liferay IDE

https://web.liferay.com/downloads/liferay-projects/liferay-ide

# Summary:

Liferay seems to be overly heavy, complex and based on several mostly obsolete technologies. After doing some research, I’ve encountered mostly negative opinions about it, while opinions on similar, but newer framework, Magnolia CMS were mostly positive. Also many people didn’t even hear of Liferay while having some knowledge of Magnolia.
 
My strong recommendation for this moment is to consider using Magnolia CMS instead of Liferay as portal / cms framework.

Paweł Zajączkowski



