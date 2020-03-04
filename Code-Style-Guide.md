# Table of Contents
* [Linting and Formatting](#linting-and-formatting)
* [Programming Languages](#programming-languages)
* [Styling](#styling)
  * [Style Naming](#style-naming)
  * [Importing styles](#importing-styles)
* [Spacing](#spacing)
* [Semicolons](#semicolons)
* [Console.logs](#consolelogs)
* [Module imports](#module-imports)
* [Strings](#strings)
* [Default Exports](#default-exports)
* [React Components](#react-components)
* [Props](#props)
* [index.ts](#indexts)
* [Functions vs Classes](#functions-vs-classes)
* [Types Alias vs Interface](#types-alias-vs-interface)
* [Arrays](#arrays)
* [Naming](#naming)
  * [Function Naming](#function-naming)
  * [Class Naming](#class-naming)
  * [Variable Naming](#variable-naming)
  * [Interface Naming](#interface-naming)
  * [Type Naming](#type-naming)
  * [Namespace Naming](#namespace-naming)
  * [Yarn or NPM scripts](#yarn-or-npm-naming)
  * [File Naming](#file-naming)
* [JSX](#jsx)
  * [Logical && vs Conditional Operator](#logical--vs-conditional-operator)
* [Git Workflow](#git-workflow)
* [Using Icons](#using-icons)

# Linting and Formatting

This project uses [ESLint](https://eslint.org/) and [Prettier](https://prettier.io/) to define, inspect and automatically correct (when possible) the style and format of source code in the repository.

Before submitting a pull request the linter should be ran and issues fixed.

The linter can be executed with: `yarn lint`. Some errors can be automatically corrected with `yarn lint-fix`

Some aspects of the style guide may not be automatically processed by these tools.

# Programming Languages
All source files should use TypeScript.  JavaScript files will not be accepted into the repository.

That being said, outside contributions using JavaScript are still desired and we will help convert any functionality to TypeScript!

# Styling
This project uses [Sass](https://sass-lang.com/).
All style sheets should use the `.scss` file extension and the SCSS syntax.

## Style Naming
Local class names should use camelCase.

This allows styles to be accessed with dot notation cleanly and consistently.

e.g.

```typescript
// Good
styles.className

// Bad
styles['class-name']
```

See the [CSS Modules README](https://github.com/css-modules/css-modules#naming)

## Importing styles
CSS Module styles should be imported as `styles`

e.g. from [Create React App docs](https://create-react-app.dev/docs/adding-a-css-modules-stylesheet#buttonjs)
```typescript
import React, { Component } from 'react';
import styles from './Button.module.css'; // Import css modules stylesheet as styles
import './another-stylesheet.css'; // Import regular stylesheet
class Button extends Component {
  render() {
    return <button className={styles.error}>Error Button</button>;
  }
}
```

# Spacing
Default spacing is 2 spaces.

# Semicolons
Use semicolons to terminate statements.

# Console.logs
`console.error` and `console.warn` are ok.

Debugging `console.logs` are not ok.

# Module imports

Use a relative import if the module is located in the current or a child directory.
Tests should use a relative import for the module they are testing when located in the `__tests__` directory in the module.
Otherwise use an absolute import.

e.g.

```typescript
// Good
import Patient from './Patient'

// Bad
import Patient from 'components/Patient'
```

```typescript
// Good
import Practitioner from './doctors/Practitioner'

// Bad
import Practitioner from 'components/hospital/doctors/Practitioner'
```

```typescript
// Good
import Combustion from 'engine/Combustion'

// Bad
import Engine from '../engine/Combustion'
```

```typescript

// __tests__/App.tsx
// Good
import App from '../App'

// Bad
import App from 'components/App'
```

# Strings

[Template Literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals) are preferred.

e.g. use

```tsx
const name = 'John'

console.log(`Hi ${name}`)
```

not

```tsx
const name = 'John'

console.log('Hi ' + name)
```

Prefer single quotes to double quotes.

Do not break long strings over multiple lines
```tsx
// Bad
const sentence = `A very long string that should not\
be broken up over multiple lines`;

// Good
const sentence = 'A very long string that should not be broken up over multiple lines';
```

# Default Exports

If a file exports only a single class or function, that export should be marked as `default`.

# React Components

Individual React Components should live in their own directory.

For example a `Header` component:
```
src/
|-- components
    |-- Header
        |-- Header.module.scss
        |-- Header.tsx
        |-- index.ts
        |-- __tests__
            |-- Header.test.tsx
```

*  `Header.tsx` provides the React component.
*  `index.ts` default exports the component so that other components may include it with `import components/Header`
*  `Header.module.scss` provides the React component SASS styling

Tests for the component should be included in a `__tests__` directory.

Components shall be styled using SASS.

# Props

A single file may have multiple React components which need styling.  Type and interface declaration names should be prefixed with the name of the ReactComponent they are associated with.

e.g. 

```tsx
interface HeaderProps {
  title: string;
  logo: string;
}
```

# `index.ts`

Do not define functions or classes in any `index.ts` files.  The `index.ts` files are should solely be used to pull together and export functions and classes defined in other files.  Example see some of the React components in this project or this [example of an `index.js` from Material-UI](https://github.com/mui-org/material-ui/blob/master/packages/material-ui/src/index.js)

# Functions vs Classes
Prefer functions over classes if the instances of the class would be ephemeral.

Always use React function components, not class components.

# Types Alias vs Interface

For consistency prefer type aliases over interfaces.

# Arrays
Prefer `[]` over `Array<elemType>
```typescript
// Good
let list: number[] = [1, 2, 3];

// Bad
let list: Array<number> = [1, 2, 3];
```

# Naming

## Function Naming
Function names should use lower camelCase (camelCase).
e.g.
```typescript
function fooBar() {}
```

## Class Naming
Class names should use PascalCase (PascalCase).
e.g.
```typescript
class Foo {
  bar: number;
  bazQux() { }
}
```

## Variable Naming
Variables should use lower camelCase (camelCase).
e.g.
```typescript
const fooBar = 'baz';
```

## Interface Naming
Use PascalCase for the name.
Use camelCase for the members.
e.g.
```typescript
interface Foo {
  barBaz: string;
}
```

## Type Naming

Use PascalCase for the name.
Use camelCase for the members.
e.g.
```typescript
type Foo = {
  barBaz: string;
}
```

## Namespace Naming
Use PascalCase for the name.
e.g.
```typescript
namespace Foo {}
```

## Yarn or NPM scripts
Use kebab-case.  (e.g. `lint-fix`)

## File Naming

A file which exports a single class should have the same name as the class it exports.

A file which exports a single function should have the same name as the function it exports.

A file which exports multiple functions, objects or primitive values shall have an all lowercase name that may include dashes (-).  e.g. `react-dom`

# JSX

## Logical && vs Conditional Operator
Prefer logical && when else is not needed

e.g.

```jsx
/** Good **/
<div>
  {showTitle && <h1>Good!<h2/> }
</div>

/** Good **/
<div>
  { showTitle ? <h1>Good!<h2/> : <strong>Nice Job!<strong/> }
</div>

/** Bad **/
<div>
  { showTitle ? <h1>Bad!<h2/> : null }
</div>
```

# Git Workflow
Before submitting a pull request to merge a feature branch into `master`, it should first be rebased with `master`.  This ensures that there are no conflicts when the feature gets merged and this approach also keeps the commits linear so that it is easier to follow when reading the log.

Here's the workflow:

1. Checkout master and pull the latest:
```bash 
git checkout master 
git pull
```
2. Checkout feature branch and rebase with master:
```bash
git checkout feature-branch
git rebase master
```
3. Push changes
```bash
git push -f
```
# Using Icons
This project uses [Font Awesome Icons](https://github.com/FortAwesome/react-fontawesome).

Icons should be [explicitly imported](https://github.com/FortAwesome/react-fontawesome#explicit-import).

```typescript
// Good
import { faCheck } from '@fortawesome/free-solid-svg-icons'
const element = <FontAwesomeIcon icon={faCheck} />

// Bad
const element = <FontAwesomeIcon icon="check" />
```