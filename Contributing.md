#Contributing to EpicEditor

Suggestions for contributing to EpicEditor. For feature and bug fix contributions we try to loosely follow [Vincent Driessen's git branching model](http://nvie.com/posts/a-successful-git-branching-model/). No fix or feature is too small. Thanks for contributing.

##Issues
Before submitting a bug report or feature request, please check to make sure it hasn't already been submitted. You can indicate support for an existing issue by commenting on that issue. When submitting a bug, please include any details necessary to reproduce it (e.g. browser, OS etc). And if you're feeling frisky, include a failing test!


## Pull requests

If you are fixing a bug you found or adding a feature, please report the bug or feature and take note of the ticket number. After fixing the bug use the following template for your commit messages:

```bash
$ git commit -a -m "Ticket #[ticket number] - Fixes foo"
```

This makes it easier to track stuff down later on and will also add the commits directly into the GitHub issue with the matching issue number like comments.

### Requirements

We rely on [Jake](https://github.com/mde/jake) to manage tasks, [foounit](http://foounit.com/) for tests and [JSHint](https://github.com/jshint/jshint/) for linting. All of these run on [NodeJS](https://github.com/joyent/node/) and can be installed via [npm](https://github.com/isaacs/npm) as follows:

```bash
$ sudo npm install -g jake foounit jshint uglify-js marked minimatch
```

You'll also need to pull in the Marked submodule. While in your EpicEditor directory:

```bash
$ git submodule init
$ git submodule update
```

### Flow

1. **Fork** the project.
2. **Create a topic branch** e.g. `$ git checkout -b myfeature develop` `$ git checkout -b hotfix-1.2.1 master`.
3. **Add tests** where applicable.
4. **Implement** your feature or bug fix. Changes should be made to the `src/` files. _Not the built files in `epiceditor/`._
5. **Run tests**: `$ jake test` then go to: http://localhost:5057/spec/runner.html
6. **Rebuild**: If everything is passing, `$ jake build`. This will run linting and if linting fails you'll need to fix your lint errors and run `$ jake build` again.
7. **Commit** and push your changes. Try to reference the associated ticket number in your commit message as noted above.
8. **Submit** your pull request  - ideally targeting the `develop` branch for anything other than hotfixes

### Updating Docs

The flow to update the docs is a little different. Do steps 1 and 2 then:

1. Make your changes to the `/docs` files or `README.md`. _Not the built `index.html`_. That file is generated from the `README.md` file and `/docs/*`.
2. If you modify the `README.md`, `header.html`, or `footer.html` files you'll need to run `$ jake docs` to build the docs.
3. Follow steps 7 and 8 above.

A core developer will add a black label with a version number where this was pulled in, i.e. if the fix was included `0.1.1` then we will add a black label with `0.1.1` and close the ticket. **Closed tickets do not mean they are in the release!**

### Development tips

- You can run `$ jake build[nolint]` so you can put `debugger;`s or other lint-failing code while you debug.