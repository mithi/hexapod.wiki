This style guide is a work in progress. Suggestions are welcome.

1. **api-breaking**

    - Rename public functions
    - Change parameters of class constructors, methods functions
    - Change return type of existing functions
    - Change functionality of existing function
    - Remove existing properties of objects

2. **major-feat** - A large feature that's user facing
    - functional: Adding new functionality for the app

3. **minor-feat** a small enhancement
    - design: changes in how the page looks, UI, css, etc
    - functional: Small changes in functionality, new small utility functions

4. **prettier** 
    - Fix formatting for consistency, add missing semi colons, etc
    - Add comments within functions (not module or function docstring)

5. **refactor** refactoring production code, Recommended to use these verbs:
    - Remove unused code
    - Rename private variables, private functions and methods
    - Move functions to own module
    - Rearrange relative positions of functions or blocks of code within the same file
    - Extract method move some code from a large function to a helper function
    - Reimplement the same thing, but function is now is more readable ( not necessarily faster) 
    - Remove duplication, be dry
    - See also: https://sourcemaking.com/refactoring/refactorings

6. **optimization** (small, medium, large)
    - Remove redundancy or unnecessary calculations
    - Modifications that improves speed of the app

7. **fix** - a bug fix
    - Fix something that is not working as expected

8. **test** adding tests, refactoring test; no production code change

9. **docs** 
    - changes to documentation README
    - Writing docstrings or descriptions of modules, classes, functions, or methods

10. **chore** updating build tasks, package manager configs, etc; no production code change


# The Subject
Subjects should be no greater than 50 characters, should begin with a capital letter and do not end with a period.

Use an imperative tone to describe what a commit does, rather than what it did.
For example, use change; not changed or changes.

# The Body
Not all commits are complex enough to warrant a body, therefore it is optional and only used
when a commit requires a bit of explanation and context. 
Use the body to explain the what and why of a commit, not the how.

When writing a body, the blank line between the title and the body is required and you should limit the length of each line to no more than 72 characters.

# The Footer
The footer is optional and is used to reference issue tracker IDs.

# Example Commit Message

```
feat: Summarize changes in around 50 characters or less

More detailed explanatory text, if necessary. Wrap it to about 72
characters or so. In some contexts, the first line is treated as the
subject of the commit and the rest of the text as the body. The
blank line separating the summary from the body is critical (unless
you omit the body entirely); various tools like `log`, `shortlog`
and `rebase` can get confused if you run the two together.

Explain the problem that this commit is solving. Focus on why you
are making this change as opposed to how (the code explains that).
Are there side effects or other unintuitive consequenses of this
change? Here's the place to explain them.

Further paragraphs come after blank lines.

 - Bullet points are okay, too

 - Typically a hyphen or asterisk is used for the bullet, preceded
   by a single space, with blank lines in between, but conventions
   vary here

If you use an issue tracker, put references to them at the bottom,
like this:

Resolves: #123
See also: #456, #789
```