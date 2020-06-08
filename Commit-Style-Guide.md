This style guide is a work in progress. Suggestions are welcome.

1. **breaking api**

    - rename: change name of public functions
    - change parameters: change parameters of class constructors of functions
    - change functionality of existing function
    - change return type of existing functions
    - Removing existing properties of objects

2. **major-feat** - A large feature that's user facing
    - functional: Adding new functionality for the app

3. **minor-feat** a small enhancement
    - design: changes in how the page looks, UI, css, etc
    - functional: Small changes in functionality, new small utility functions

4. **prettier** 
    - Fix formatting for consistency, add missing semi colons, etc
    - Ass comments within functions (not module or function docstring)

5. **refactor** refactoring production code, must start with these verbs
    - Remove unused code
    - Rename private variables, private functions and methods
    - Move functions to own module
    - Rearrange relative positions of functions or blocks of code within the same file
    - Extract method move some code from a large function to a helper function
    - Reimplement the same thing, but function is now is more readable ( not necessarily faster) 
    - Remove duplication, be dry
    - See also: https://sourcemaking.com/refactoring/refactorings

6. **optimization** (small, medium, large)
    - Changing the app to remove redundancy or unnecessary calculations
    - Improves speed of the app

7. **fix** - a bug fix
    - Fix something that is not working as expected

8. **test** adding tests, refactoring test; no production code change

9. **docs** 
  - changes to documentation README
  - Writing docstrings or descriptions of modules, classes, functions, or methods

10. **chore** updating build tasks, package manager configs, etc; no production code change
