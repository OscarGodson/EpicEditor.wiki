# Using a Custom Parser

EpicEditor is set up to allow you to use _any_ parser that accepts and returns a string. This means you can use any flavor of Markdown, process Textile, Wiki, or even create a simple HTML editor/previewer (`parser: false`). The possibilities are endless. Just make the parser available and pass its parsing function to the EpicEditor setting and you should be all set.

For even more customization/optimization you can replace the default built-in processor on build. Running `jake build parser=path/to/parser.js` will override the default Marked build and replace it with your custom script.

## An example using Showdown

### Add `showdown.js` to your page:

```html
<script src="path/to/showdown.js"></script>
<script src="path/to/epiceditor.min.js"></script>
```

### Or build EpicEditor using Showdown:

```bash
$ jake build parser=path/to/showdown/src/showdown.js
```

### Pass the parser function to EpicEditor:

```javascript
  var opts =
      { container: 'my-custom-editor'
      , file: { defaultContent: "# Custom EpicEditor Goodness\n. " }
      , focusOnLoad: true
      , parser: new Showdown.converter().makeHtml
      }
```

**NOTE:** Custom builds of EpicEditor still default to Marked, so it is necessary to provide a pointer to the parser function unless the default parser is changed in EE `src`.