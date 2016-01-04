# Issues
Use common sense for naming. Titles should be short and precise. Your tickets may be renamed anytime.

Titles of Bug Issues should describe the problems, not the solutions. Possible solutions are may be listed in the body/comments.
## Labels
* `bug`
* `enhancement` _(improving functionality of the game)_
* `assets` _(sounds, graphics etc.)_
* `help wanted`
* `refactoring` _(improving code without functionality changes)_
* `skip` _(duplicate, wont fix, invalid etc., attached after closing issue)_
* `task` _(documentation, configuration, non-coding issues)_

# Branching
[Task Driven Development](https://www.plasticscm.com/branch-per-task-guide/intro/what-is-a-task.html)

Example branch name: `fix/33-github-practices`
## Categories
* `config`
* `fix`
* `refactor`
* `feature`

## Pull Requests
* Title: either `config/33-github-practices` or `Config/33 github practices`
* Body: `FIX #33`
* Wait for successful Travis build.

# Commit Messages
Example:
```
:herb: :droplet: #33 Issue Best Practices Wiki

- add example commit message
- add commit message icons

FIX #33
```

Use Imperative (*Fix* not *Fixed* or *Fixes*)!

## Icons
Use exactly two of these icons (if necessary double one icon). Use them in this order. Always use the topmost two icons applicable.

1. :construction: defect code base (under construction)
1. :wrench: configuration and changes to build process
1. :books: changes to use of libraries
1. :seedling: new features or files to app
1. :herb: improvements to app
1. :droplet: cleanup or refactoring
1. :bug: fix

TODO: an icon for documentation changes is missing. How about :memo: ?