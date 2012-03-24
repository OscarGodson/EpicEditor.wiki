##General Overview:
If you are fixing a bug you found or adding a feature, please report the bug or feature and take note of the ticket number. After fixing the bug use the following template for your commit messages:

```bash
$ git commit -a -m "Ticket #[ticket number] - Fixes foo"
```

This makes it easier to track stuff down later on.

After this is fixed a core developer will add a black label with a version number where this was pulled into. I.e. if the fix was included `0.1.1` then we will add a black label with `0.1.1` and close the ticket. **Closed tickets do not mean they are in the release!**
