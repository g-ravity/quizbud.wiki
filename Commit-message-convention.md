## Commit Message Guidelines

We have very precise rules over how our git commit messages can be formatted. This leads to more readable messages that are easy to follow when looking through the project history

## Commit Message Format

Each commit message consists of a header, a body and a footer. The header has a special format that includes a type and a subject:

```
<type>: <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```
The header is mandatory. The subject of the header should not be longer than 50 characters

Any line of the commit message cannot be longer 100 characters! This allows the message to be easier to read on GitHub as well as in various git tools.

The footer should contain a closing reference to an issue if any.

## Samples:
```
docs: Update changelog to beta.5
```
```
fix: Need to depend on latest rxjs and zone.js
```
## Type

Must be one of the following:

* **chore**: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)
* **docs**: Documentation only changes
* **feat**: A new feature
* **fix**: A bug fix
* **perf**: A code change that improves performance
* **refactor**: A code change that neither fixes a bug nor adds a feature
* **style**: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
* **test**: Adding missing tests or correcting existing tests

## Subject

The subject contains a succinct description of the change:

* use the imperative, present tense: "Change" not "Changed" nor "Changes"
* Capitalize the first letter
* no dot (.) at the end

## Body

Just as in the subject, use the imperative, present tense: "Change" not "Changed" nor "Changes". The body should include the motivation for the change and contrast this with previous behavior.

## Footer

The footer should contain any information about Breaking Changes and is also the place to reference GitHub issues that this commit Closes.