#Release Notes

## 0.2.1.1

### Hotfixes

- Fix for Â for every space at reload ([ticket #248](https://github.com/OscarGodson/EpicEditor/issues/248))

## 0.2.1

### New Features

- There is now an `autosave` event so you can tell the difference between manual `save()`s and autosaves. It'll also only fire when the content has been changed since the last save. ([ticket #233](https://github.com/OscarGodson/EpicEditor/issues/233)) thanks [@Gankro](http://github.com/Gankro)
- There's now a `focus()` method which you can use to easily focus on the editor. It handles cross browser differences as well as figuring out what to focus on (editor or previewer). ([ticket #223](https://github.com/OscarGodson/EpicEditor/issues/223))
- If you wanted to hide / disable the fullscreen and/or preview toggle buttons, now you can ([ticket #214](https://github.com/OscarGodson/EpicEditor/issues/214)) thanks [@dobozysaurus](http://github.com/dobozysaurus)
- There is now a `reflow` event you can hook into to know when `reflow()` has been called. ([ticket #210](https://github.com/OscarGodson/EpicEditor/issues/210))
- You can now customize the text of the tooltips that show up when hovering the icons like Preview, Edit, and Fullscreen. Useful for i18n ([ticket #156](https://github.com/OscarGodson/EpicEditor/issues/198)) thanks [@cmtt](http://github.com/cmtt)
- The default Markdown parser, Marked, was upgraded giving you support for GitHub flavored tables, strikethroughs and breaks. ([ticket #197](https://github.com/OscarGodson/EpicEditor/issues/197))
- Using the `textarea` option, you can now sync a textarea with the content of the editor. Useful for when you don't want to setup an AJAX form but want to use EE as a textarea replacement. ([ticket #107](https://github.com/OscarGodson/EpicEditor/issues/107)) ([ticket #140](https://github.com/OscarGodson/EpicEditor/issues/140)) ([ticket #212](https://github.com/OscarGodson/EpicEditor/issues/212))
- Firefox now uses native fullscreen, and EpicEditor also support W3C fullscreen standard ([ticket #22](https://github.com/OscarGodson/EpicEditor/issues/22)) thanks [@nkovacs](http://github.com/nkovacs)

### Updates and Major Bug Fixes

- Fix for Firefox returning `&nbsp;`s in exported file contents in `exportFile` and `getFiles`. ([ticket #204](https://github.com/OscarGodson/EpicEditor/issues/204)) thanks to [@lamplightdev](http://github.com/lamplightdev) for the quick patch and [@Gankro](http://github.com/Gankro) for the refactoring of `getFiles` and `exportFile`.
- Theme paths with `http` or `https` now will ignore the `basePath` option so you link some themes to external CSS. ([ticket #196](https://github.com/OscarGodson/EpicEditor/issues/196))
- Fixed preview content not being updated when `autoSave` is `false`. ([ticket #195](https://github.com/OscarGodson/EpicEditor/issues/195))
- Fixed scrolling the whole web page when you clicked a hash link inside of EpicEditor in IE9 ([ticket #165](https://github.com/OscarGodson/EpicEditor/issues/165))
- Cursor position is no longer lost when switching from preview to edit or vice versa in Firefox ([ticket #139](https://github.com/OscarGodson/EpicEditor/issues/139))
- Fixed bug where, after doing the preview toggle keyboard shortcut in IE9, you'd lose focus on the editor ([ticket #134](https://github.com/OscarGodson/EpicEditor/issues/134))
- Fixed IE9 fullscreen shortcut is triggering menu by changing the shortcut on windows to <kbd>ctrl+alt+f</kbd> ([ticket #82](https://github.com/OscarGodson/EpicEditor/issues/82))

### API Changes

The only API change for this release is that the `save` event will no longer fire for autosaves. If you want to catch both you will need to listen for the `autosave` event as well as the `save` event now. Also note that `save` will fire for implicit manual saves such as `open()` or `importFile()`.

### Behind-the-scenes Updates

- Added .editorconfig file to make it easy for developers to follow code style. ([ticket #220](https://github.com/OscarGodson/EpicEditor/issues/220)) thanks [@hongymagic](http://github.com/hongymagic)
- Added `jake watch` which will automatically rebuild all the editor files if you modify src/* or if you edit the `README.md`, it'll run `jake docs` for you. (326539a00224cdb0c3ef0fb5005f017abe29fe82)

## 0.2.0

### New Features

- Complete Fullscreen API set. `enterFullscreen()` and `exitFullscreen()` methods and `fullscreenenter` and `fullscreenexit` events have been added ([ticket #156](https://github.com/OscarGodson/EpicEditor/issues/156)) ([ticket #146](https://github.com/OscarGodson/EpicEditor/issues/146))
- Added boolean `useNativeFullscreen` option ([ticket #146](https://github.com/OscarGodson/EpicEditor/issues/146))
- Added `is()` method to get the state of the editor ([ticket #88](https://github.com/OscarGodson/EpicEditor/issues/88))
- Added `reflow(['width'|'height'])` method to automatically refit the editor in the parent ([ticket #160](https://github.com/OscarGodson/EpicEditor/issues/160))

### Updates and Major Bug Fixes

- Fixed character encoding bug causing strange characters over the wire in Chrome ([ticket #184](https://github.com/OscarGodson/EpicEditor/issues/184))
- Fixed Firefox losing space characters ([ticket #178](https://github.com/OscarGodson/EpicEditor/issues/178)) 
- Removed <kbd>alt+o</kbd> key command because it was causing problems on non-western keyboards and replaced with a toggling <kbd>alt+p</kbd>. ([ticket #144](https://github.com/OscarGodson/EpicEditor/issues/144)) thanks [@jeffhill](http://github.com/jeffhill)
- Preview state is now retained when loading after unloading ([ticket #161](https://github.com/OscarGodson/EpicEditor/issues/161))

## 0.1.1.1

### Hotfixes

- Fix for Firefox parsing HTML entities as literal HTML in the editor. ([ticket #183](https://github.com/OscarGodson/EpicEditor/issues/183))

## 0.1.1

### New Features

- `getFiles()` has been added allowing you to easily get all or one files in localStorage ([ticket #85](https://github.com/OscarGodson/EpicEditor/issues/85))
- A boolean `clientSideStorage` option has been added. Setting it to `false` will make EpicEditor not save to localStorage ([ticket #141](https://github.com/OscarGodson/EpicEditor/issues/141))
- EpicEditor now supports fluid width containers and will resize horizontally on the fly. ([ticket #129](https://github.com/OscarGodson/EpicEditor/issues/129))


### Updates and Major Bug Fixes

- Fix for EpicEditor not loading in IE9 when run on the local file system ([ticket #137](https://github.com/OscarGodson/EpicEditor/issues/137))
- Fix for `exportFile()` and `file.content` to export spaces as spaces and not `&nbsp;` characters ([ticket #136](https://github.com/OscarGodson/EpicEditor/issues/136))
- Fix for update event firing before content was actually updated thus showing old content ([ticket #135](https://github.com/OscarGodson/EpicEditor/issues/135))
- Fix for key shortcuts sometimes getting stuck and always firing and preventing you from typing certain characters ([ticket #133](https://github.com/OscarGodson/EpicEditor/issues/133)) ([ticket #127](https://github.com/OscarGodson/EpicEditor/issues/127))
- Fix for when clicking on the preview/edit buttons key shortcuts wouldn't work anymore until the editor was clicked again ([ticket #125](https://github.com/OscarGodson/EpicEditor/issues/125))
- Fix for not being able to do fullscreen, close, fullscreen back to back in Firefox ([ticket #121](https://github.com/OscarGodson/EpicEditor/issues/121))
- Fix for default file name becoming a stringified element object if there was no ID on the selected element ([ticket #102](https://github.com/OscarGodson/EpicEditor/issues/102))
- Fixed anchor links opening in new tabs ([ticket #96](https://github.com/OscarGodson/EpicEditor/issues/96))
- Fix for 2 `<link>` tags being loaded into the previewer iframe on load ([ticket #78](https://github.com/OscarGodson/EpicEditor/issues/78))
- Safari now uses faux fullscreen ([ticket #6](https://github.com/OscarGodson/EpicEditor/issues/6))

## 0.1.0
### API Changes

- `import` is now `importFile` and has more functionality.
- `exportHTML` is now `exportFile` and has more functionality.
- `get` is now `getElement` with more selectors and slightly modified existing ones.
- `options` is removed and moved as an object into the `EpicEdior` contructor.
- Added `version` to EpicEditor object to return the current EE version (i.e. `EpicEditor.version`)

### New Features

- Fullscreen in unsupported browsers (Firefox and IE9).
- Save via <kbd>ctrl</kbd>/<kbd>cmd</kbd>+<kbd>s</kbd>.
- Full CRUD event support (`create`, `read`, `update`, and `remove` events to hook into with `on()`).
- Use any parser with the new `parser` option. Just return HTML from a function.

### Updates and Major Bug Fixes

- EpicEditor gets a logo from [@sebnitu](http://github.com/sebnitu).
- Complete IE9 support.
- Theming has been completely redone. Instead of everything living in one document and conflicting with each other it will live in these multiple documents: base, editor, and preview.
- New and much better Markdown parser [Marked](https://github.com/chjj/marked) by [@chjj](http://github.com/chjj). (EpicEditor's own README actually works in EpicEditor finally).
- New icons with preview/edit specific icons (thanks [@sebnitu](http://github.com/sebnitu)).
- Better docs (thanks again [@sebnitu](http://github.com/sebnitu)).
- Updated GitHub theme to match their current theme.
- Better interval cleanup on `unload()`ing

### Behind-the-scenes Updates

- Full test coverage on every EpicEditor API method using [foounit](https://github.com/foobarfighter/foounit) by @foobarfighter
- Docs are generated from the README
- Real builds from the `/src` directory
- Marked (Markdown parser) has been pulled out from the source and is a git submodule