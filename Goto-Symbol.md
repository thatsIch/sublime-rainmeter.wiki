Sublime Text has the ability to `Goto Symbol...` (default key: <kbd>ctrl</kbd> + <kbd>r</kbd>). Symbols are special constructs with a special meaning representing something. This could be variables in other languages or class names. The closest equivalent Rainmeter has are sections. 

Through the [inofficial documentation](http://docs.sublimetext.info/en/latest/reference/symbols.html) you can read up the special syntax required to add the sections as symbols. I added a new `Symbol List Sections.tmPreferences` file which handles that by using the language syntax scope of the sections.

![goto_symbol-shaded](https://cloud.githubusercontent.com/assets/2210496/21537848/947dc284-cd96-11e6-8b04-2e2a95ff687e.png)

Besides the useful display of the outline you can use that to quickly move around your document.

I intended to display more information like the type (like meter, measure) and kind (like cpu, string) but this is not possible with the current chosen syntax definition. This needs to be reworked to enable a deeper integration.