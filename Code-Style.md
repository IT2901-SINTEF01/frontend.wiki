## Code style

This page will give an introduction to our code styles, and how we inforce them.

### ESLint
We use ESLint to check our code for errors and avoid bugs. ESLints rules are defined in the __.eslintrc.js__ file.

### Prettier
Prettier is very helpful for us to keep our code in the same format globally in our project. It's rules are defined in the __.prettierrc.js__ file.

### Restyled commits
When pushing new code both ESLint and Prettier needs to verify it, to keep our code consistent. If they do not, the Restyled commits program will set up a pull request with the changes needed for the code to pass aforementioned programs.