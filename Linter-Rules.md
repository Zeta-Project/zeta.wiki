In the Zeta API project we use the Linter [Scalastyle](https://github.com/scalastyle) for the scala language.

## Linter rules documentation

The documentation for the used linter rules are found on the official page:
[www.scalastyle.org](http://www.scalastyle.org/)

All implemented rules and their usage could be found here:
[Available rules and documentation (V.1.0.0)](http://www.scalastyle.org/rules-1.0.0.html)

## Linter rules configuration

All linter rules for this project are configured in 
[/api/scalastyle-config.xml](https://github.com/Zeta-Project/zeta/blob/master/api/scalastyle-config.xml).

### Turn rules on and off

You could configure all rules globally and locally.

#### Global linter rules in the project. 

Update attribute "enabled" in linter rule xml object:
`enabled=false`

#### For a single code line

Add a comment to your code line:
`// scalastyle:ignore <linter-rule-name>`

#### For a whole file (f.e. in tests)

Add the following comment on top of the page:
`// scalastyle:off`

## Change process

Linter-rules change requests are placed in the slack channel and are changed after approval.