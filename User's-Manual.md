#EpicEditor User Manual

##Table of Contents:

- The Basics
 - Editing
 - Previewing
 - Fullscreen Editing
- Writing Markdown
 - Paragraphs
 - Bolding
 - Italics
 - Headlines
 - Linking
 - Images
  - Linking Images
 - Lists
  - Unordered
  - Ordered
  - Nesting Lists
 - Quotes
 - Horizontal Rules
 - Code
  - The Standard Markdown Methods
  - Fenced Code
- Shortcuts Cheat Sheet
- Having Problems?

##The Basics

###Editing
If you know Markdown then you can just start writing like you usually would in any Markdown editor. If you're unfamiliar with Markdown there's a guide below for it. EpicEditor supports a few special syntaxes for Markdown including auto linking, code fencing, and GitHub specific features such as linking to shas, commits, and bugs.

By default EpicEditor should save your file you're working on every time you press a key, so there is no need to worry about saving. If your browser crashes you should be able to start right back where you were!

###Previewing
To preview your markdown document simply click the preview icon (the icon on the far left usually) and it'll flip to the preview. Alternatively you can press <kbd>alt+p</kbd>. To go back press <kbd>alt+o</kbd>. Right next to <kbd>alt+p</kbd> for convenience.

###Fullscreen Editing
If the editor is too small, or you want a distraction free editor you can go into fullscreen mode. Press the fullscreen button which is the 4 arrows pointing outwards to enter fullscreen, or you can press <kbd>alt+f</kbd>. Depending on your browser fullscreen will act differently. On some newer browsers you will go into native fullscreen where your entire screen will fill up with EpicEditor and it'll be dual panes. On older and unsupported browsers it'll fill up your browser window with dual panes.

Fullscreen is not supported on mobile devices.

##Writing Markdown
For a full overview of Markdown you should read John Gruber's, the creator of Markdown, page on Markdown at: http://daringfireball.net/projects/markdown/

If you want just a quick overview this guide is for you.

###Paragraphs
To make a new paragraph simply start typing. To create another paragraph press enter twice. If you want to add a line break, but not a new paragraph, add two spaces to the end of your line.

###Bolding
To bold text wrap text in two asterisks like `**bold**` or `__bold__`.

###Italics
To make text italic you can either do `_italic_` or `*italic*`.

###Headlines
Make a headline with `#Main Title` or `##Secondary Title` all the way to `######Sixth Headline`.

###Linking
In EpicEditor there's "auto-linking" support. Meaning, you can just type a URL and get a link like `http://google.com`, however, if you want your own text for the link you'd do `[Go to Google.com](http://google.com)`.

###Images
To make a simple image do `![EpicEditor Logo](epiceditor-logo.png)`. 

####Linking Images
To link an image you'll need use HTML because Markdown doesn't support linking of images. To make a linked image in HTML do:

```html
<a href="http://google.com">
  <img alt="The Google Logo" src="google-logo.png">
</a>
```

###Lists
There's two kinds of lists in HTML and Markdown: unordered and ordered. You can also have nested lists.

####Unordered
To make an unordered list put a `-` or a `*` in front of your list item. Like this:

```markdown
- Go to the store
- Buy cat food
- Drop off check
```
####Ordered
This will count each item, rather than just putting a dot.

```markdown
1. go to the store
2. Buy cat food
3. Drop off check
```

####Nesting lists
Sometimes you need to nest your lists. Like in the example above, you might want the first item to be a parent item of the two other items since you are getting those at the store. To do that just add some spaces at the beginning of the line.

```markdown
1. Go to the store
  - Buy cat food
  - Drop off check
```
That would come out like this:

1. Go to the store
  - Buy cat food
  - Drop off check

###Quotes
To do a quote add a `>` to the start of your line like:

```markdown
Oscar said:

> What say you, JS engineer?
> Have you come to make a feature request,
> or to do the wise and giveth a pull request?
```

###Horizontal Rules

You can produce a horizontal rule by placing three or more hyphens, asterisks, or underscores on a line by themselves.

The following are all acceptable:
```
---
***
- - -
```

###Code

####The Standard Markdown Methods
To put code in a sentence wrap your code in \`\` like:
```markdown
Some text about code, do `var foo = bar` to set `foo` to equal `bar`
```

The other way to do a block of code is to add four spaces to the start of the line like this:

```markdown
    var foo = bar
      , hello = function(){
        return 'world';
      }
```

####Fenced Code
In EpicEditor you can use code fencing instead to wrap code and not have to worry about the four spaces. Optionally, you can put the language the code is in after the first three ticks for code highlighting (if the developer has enabled it).

\`\`\`javascript  
if(x){  
  console.log(y);  
}  
\`\`\`

##Shortcuts Cheat Sheet
Toggle Preview: <kbd>alt+p</kbd>   
Fullscreen: <kbd>alt+f</kbd>  
Save: <kbd>cmd/ctrl+s</kbd>

##Having Problems?
If you're having problems you should contact the developer of the application you're using EpicEditor in. They can then in turn give us a bug report if it's indeed a bug.

Note that EpicEditor supports the latest version of Chrome, Firefox and IE7+. It also supports the iPhone (iOS 5+) and most flavors of Android WebKit and Firefox. IE6 and lower will not be supported and Opera should work, but is untested.