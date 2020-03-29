###Linter Rules
Most coding conventions for CONPASS are enforced using the ESLint extension for VS code. The .eslintrc.json file contains the coding conventions that are enforced (these settings change what is normally enforced. For the typical behavior, refer to the resources below). 
The following reference explains what each rule in the linter file does: https://eslint.org/docs/rules/.
The following reference explains what react specific rules in the linter file does: https://github.com/yannickcr/eslint-plugin-react

The table below is the rationale for why the rules in the linter file were excluded out of the recommended ones for CONPASS development:

| Rule                   | Rationale                                      |
|:----------------------:| ---------------------------------------------- |
| `no-use-before-define` | Reduce errors related to variable access. |
| `max-classes-per-file` | Allow functional solutions to be demonstrated before optimizing solutions. |
| `class-methods-use-this` | Use of class functions should be clear after other rules are applied. |
| `no-console` | Allow logging of errors, provide cues for features that are a proof of concept.
| `comma-dangle` | Better to indicate end of list by absence of comma. |
| `global-require` | import, let, and const act as the data handling convention standards. |
| `no-underscore-dangle` | Account for potential JSON mocks that use underscore dangles. |

React Specific Rules:
| Rule                   | Rationale                                      |
|:----------------------:| ---------------------------------------------- |
| `jsx-props-no-spreading` | Cleaner to use prop spreading for inheritance chains of react components. |
| `destructuring-assignment` | Better to leave destructuring to indicate which variables belong to props and class variables. |
| `prop-types` | Avoids large amount of null definitions for large data structures. |


The table below is the rationale for why the rules in the linter file throw errors out of the recommended ones for CONPASS development:
| Rule                   | Rationale                                      |
|:----------------------:| ---------------------------------------------- |
| `curly` | Errors are easily escapable if one-line if's w/o braces are allowed. |
| `semi` | Semicolons should be used to indicate that a line of code is a statement. |
| `arrow-body-style` | Braces emphasize that what follows lambda notation (`=>`) is a function. |
| `arrow-parens` | To clearly differentiate parameters and function body for lambda's. |
| `arrow-spacing` | To clearly differentiate parameters and function body for lambda's.
| `prefer-const` | Reduce memory overhead for variables that are only used once. |
| `no-const-assign` | Reduce errors associated with reassigning a const variable. |
| `no-var` | `var` encourages reckless use of variable usage. |
| `no-mixed-spaces-and-tabs` | Mixing tabs and spaces can confuse the linter for indentation rules. |
| `spaced-comment` | Reduces clutter for comments. + and - are exceptions since they act as clear bullet point notation. |
| `quotes` | Single quotes are superior due to easier quoted content integration. |
| `switch-colon-spacing` | Spaces after colons reduce clutter for custom defined JS objects. |
| `no-multiple-empty-lines` | Multiple blank lines between code blocks reduces readability. |
| `no-trailing-spaces` | Slight incovenience for editing existing code when this isn't enforced. |

`react/jsx-filename-extension` accepts `.js` and `.jsx` as valid react file extensions in order to enforce the use of JavaScript at the programming language for CONPASS.

###Other Conventions
- *Separate each component into `index.js` and `styles.js`*: This allows separation of concern between styling code and functional front-end code.
- *Separate business logic and the `render()` function*: This provides a clear distinction between business logic and rendering logic. In certain cases, some business logic can be contained in auxiliary `.js` files that `index.js` for a particular component will import.
- *Variable Naming*: Should reflect the intent of what the variable does. Exception to this rule is well-known conventions (e.g. `i` for looping variables).
- *Constants*: Use them to avoid injection of random input. (e.g. `circumference = 2 * PI` is clearer than `2 * 3.1415926535`)
