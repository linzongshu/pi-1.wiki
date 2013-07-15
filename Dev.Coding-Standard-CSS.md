# Top CSS/HTML Standards
* All Pi Engine specific CSS class/ID names must be prefixed with ```pi-```
* All module specific CSS class/ID names are highly suggested to be prefixed with module identifier, for instance ```article-```
* All CSS class/ID names for JavaScript are highly suggested to be prefixed with ```pi-js-``` or ```<module>-js-```

# Note
* Refer to [Google HTML/CSS Coding Standard](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml) for details. 
* Refer to [more strict practices](http://specialmoves.github.io/coding-standards-front-end/) suggested by [@krisxoofoo](https://github.com/krisxoofoo).


## Selected Rules
* Omit the protocol from embedded resources: `background: url(//www.google.com/images/example);` [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Protocol#Protocol)
* Remove trailing white spaces. [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Trailing_Whitespace#Trailing_Whitespace)
* Use functional or generic names, not presentational: `#login {}`, `.video{}`, not `.button-green {}`, not `clear {}`. [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=ID_and_Class_Naming#ID_and_Class_Naming) 
* Use ID/class names that are as short as possible but as long as necessary: `#nav {}`, `.author {}`, not `#navigation`, not `.atr {}`. [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=ID_and_Class_Name_Style#ID_and_Class_Name_Style)
* Avoid unnecessary ancestor selectors: `.error {}`, not `div.error {}` [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Type_Selectors#Type_Selectors)
* Omit unit specification after “0” values: `padding: 0;`. [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=0_and_Units#0_and_Units)
* Use namespace with Pi generic CSS and application-specific prefix: `pi-header {}`, `.article-body {}` [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Prefixes#Prefixes)
* Separate ID/class name words by a hyphen: `.demo-image {}` [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=ID_and_Class_Name_Delimiters#ID_and_Class_Name_Delimiters)
* Alphabetize declarations. [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Declaration_Order#Declaration_Order)
* Use a semicolon after every declaration. [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Declaration_Stops#Declaration_Stops)
* Separate selectors and declarations by new lines, use a space between the last selector and the declaration block. [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Property_Name_Stops#Property_Name_Stops) [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Declaration_Block_Separation#Declaration_Block_Separation)
```
h1,
h2,
h3 {
    font-weight: normal;
    line-height: 1.2;
}
```
* Always put a blank line (two line breaks) between rules. [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Rule_Separation#Rule_Separation)
* Use single ('') rather than double ("") quotation marks for attribute/property values. Do not use quotation marks in url(). [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=CSS_Quotation_Marks#CSS_Quotation_Marks)
* Group style sheet sections together by using comments. Separate sections with new lines. [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Section_Comments#Section_Comments)
* Always use a single space between property and value. [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Property_Name_Stops#Property_Name_Stops)
* Abandoned: _Indent by 2 spaces at a time._ [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Indentation#Indentation) -> [?](https://github.com/pi-engine/pi/wiki/Dev.Coding-Standard-CSS#amended-rules)

## Amended Rules
* Use tabs for indentation: length of **4 spaces.** [?](https://github.com/pi-engine/pi/wiki/Dev.Coding-Standard-PHP) | [?](http://specialmoves.github.io/coding-standards-front-end/)
* Non-ASCII characters are forbidden, use encoded characters: `font-family: '\5FAE\8F6F\96C5\9ED1', 'Microsoft Yahei';`, not `font-family: '微软雅黑', 'Microsoft Yahei';`


# Pi specific rules
* Framework
* Module
* ...
