

## Scala Guidelines
In the Zeta API project we use the Linter [Scalastyle](https://github.com/scalastyle) for the scala language.
The following is a fairly simple set of Scala and JavaScript guidelines.
The Scalastlye is based on the Linter rules.  
The documentation can be found on the official page:
[www.scalastyle.org](http://www.scalastyle.org/)  
All implemented rules and their usage could be found here: [Available rules and documentation (V.1.0.0)](http://www.scalastyle.org/rules-1.0.0.html)  
All Linter rules for this project are configured in 
[/api/scalastyle-config.xml](https://github.com/Zeta-Project/zeta/blob/master/api/scalastyle-config.xml).

### Usage

You could configure all rules globally and locally. To enable and disable the global linter rules in the project update attribute "enabled" in linter rule xml object:
`enabled=false` or `enabled=true`

**For a single code line.** Add a comment to your code line:
`// scalastyle:ignore <linter-rule-name>`

**For a whole file (e.g. in tests).** Add the following comment on top of the page:
`// scalastyle:off`

### Change process

Linter-rules change requests are placed in the slack channel and are changed after approval.
## JavaScript Guidelines
Here you can find coding standards for source code in the JavaScript programming language. Like other programming style guides, the issues covered span not only aesthetic issues of formatting, but other types of conventions or coding standards as well. However, this document focuses primarily on the hard-and-fast rules that we follow universally
## Codestyle

In the Zeta API project we use IntelliJ as favoured IDE.<br>
Therefore we use our own CodeStyle to format the written code.

### Load CodeStyle in Intellij
Go to: File -> Settings -> Editor -> Code Sytle -> Scheme

Now click on the gear symbol to import the [codeStyle.xml](https://github.com/Zeta-Project/zeta/blob/dev/api/codeStyle.xml) to import the Scheme.

_Detailed instructions can be found here:_<br>
https://www.jetbrains.com/help/idea/copying-code-style-settings.html

_Note:_<br>
It is possible to configure the CodeStyle only for the project.<br>
Click on the gear symbol and copy to project.