---
author: Antoine Rey
categories:
  - experience-report
date: "2015-12-04T07:27:57+00:00"
toc: true
thumbnail: editorconfig-stickers.png
usePageBundles: true
summary: |-
  When starting a project that several developers are going to work on, the question of the **formatting styles and rules** to apply
  to the code comes up very early. Indeed, to be able to compare the revision history of a file, it is good practice not to change
  the formatting rules along the way. Otherwise, the important changes would be drowned out by changes in indentation, line breaks and the like.
  The development standards of a company or an open source project generally include a chapter on formatting rules.
  This is the case, for example, of the Spring Framework project's
  [code style guide](https://github.com/spring-projects/spring-framework/blob/main/CONTRIBUTING.md#source-code-style).
  These rules can also be defined in a code quality tool such as
  [SonarQube](http://nemo.sonarqube.org/coding_rules#qprofile=java-sonar-way-45126|activation=true). Each rule violation then raises an issue.
  This **post offers 2 solutions** that let developers using [IntelliJ](https://www.jetbrains.com/idea/),
  [Spring Tool Suite](https://spring.io/tools) (STS) and [Eclipse](https://eclipse.org/home/index.php) work together.
tags:
  - eclipse
  - editorconfig
  - intellij
title: Format your code
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2015/12/format-your-code-with-editorconfig/

---
[![editorconfig-stickers:right](editorconfig-stickers.png)](editorconfig-stickers.png) When starting a project that several developers
are going to work on, the question of the **formatting styles and rules** to apply to the code comes up very early.
Indeed, to be able to compare the revision history of a file, it is good practice not to change the formatting rules along the way.
Otherwise, the important changes would be drowned out by changes in indentation, line breaks and the like.
The development standards of a company or an open source project generally include a chapter on formatting rules.
This is the case, for example, of the Spring Framework project's
[code style guide](https://github.com/spring-projects/spring-framework/blob/main/CONTRIBUTING.md#source-code-style).
These rules can also be defined in a code quality tool such as
[SonarQube](http://nemo.sonarqube.org/coding_rules#qprofile=java-sonar-way-45126|activation=true). Each rule violation then raises an issue.
This **post offers 2 solutions** that let developers using [IntelliJ](https://www.jetbrains.com/idea/),
[Spring Tool Suite](https://spring.io/tools) (STS) and [Eclipse](https://eclipse.org/home/index.php) work together.

## The Eclipse formatter

Out of the box, Eclipse ships with a Java source code formatter that developers know well. To let you share formatting rules, it offers
[import / export features](http://help.eclipse.org/mars/index.jsp?topic=%2Forg.eclipse.jdt.doc.user%2Freference%2Fpreferences%2Fjava%2Fcodestyle%2Fref-preferences-formatter.htm).
The XML file describing the formatting rules is very widespread.
For example, the [Spring AMQP](http://projects.spring.io/spring-amqp/) project provides the
[eclipse-code-formatter.xml](https://github.com/spring-projects/spring-amqp/blob/v1.5.2.RELEASE/eclipse-code-formatter.xml) file.
These rules can be imported into STS, but also into IntelliJ IDEA through the
[**Eclipse Code Formatter**](https://plugins.jetbrains.com/plugin/6546) plugin.
To make sure that no difference can be seen between code formatted in Eclipse and code formatted in IntelliJ,
this plugin directly embeds the code of the Eclipse formatter.
There is a [similar plugin for NetBeans](http://plugins.netbeans.org/plugin/50877/eclipse-code-formatter-for-java), but I have never tested it.

The main limitation of the Eclipse Code Formatter plugin is the number of supported languages: Java, GWT and JavaScript.
In other words, your XML files, JSP and HTML pages, and CSS style sheets will not be handled.
The plugin depends on the export features of Eclipse. For example, it is currently not possible to export the XML formatting rules.

## EditorConfig

I discovered the [**EditorConfig**](http://editorconfig.org/) tool thanks to a
[pull request](https://github.com/spring-projects/spring-petclinic/pull/93) submitted to the Spring Petclinic project.
This tool has proven its worth, since
[many open source projects have adopted it](https://github.com/editorconfig/editorconfig/wiki/Projects-Using-EditorConfig):
AngularJS, Jenkins, Bootstrap, WordPress...

EditorConfig's configuration is far more limited than that of the Eclipse formatter:
only [8 parameters](https://github.com/editorconfig/editorconfig/wiki/EditorConfig-Properties), including the indentation style (space or tab),
the indentation size, and the removal of superfluous whitespace at the end of lines.
Where it stands out is in its ability to set the file encoding and the type of line ending (Unix, Windows).
Its configuration is simple. Here is the **_.editorconfig_** file set up on Petclinic:

```properties
# Root configuration that can be refined for each subdirectory
root = true

# Configuration section that applies to all file types
[*]

# File encoding
charset = utf-8

# Linux-style line ending
end_of_line = lf

# Inserts a newline at the end of files
insert_final_newline = true

# Space character for indentation
indent_style = space

# Configuration section specific to Java classes and XML files
[*.{java,xml}]

# Number of indentation spaces
indent_size = 4

# Removal of trailing spaces
trim_trailing_whitespace = true
```

The main advantage of EditorConfig is the number of code editors supported. [No fewer than 27](http://editorconfig.org/#download).
Some support it natively, such as IntelliJ, WebStorm or [GitHub](https://github.com/editorconfig/editorconfig.github.com/pull/48).
For Eclipse, NetBeans or Notepad++, [installing a plugin](http://editorconfig.org/#download) will be necessary.

## Conclusion

This modest post has shown you 2 ways to share the configuration of your formatters, whatever your Java IDE.
For simple needs, on multi-technology projects, EditorConfig is a good candidate. It also suits developers who hate having their code formatted.
For an enterprise application centered on Java, using the Eclipse formatter remains, in my opinion, the best choice.
