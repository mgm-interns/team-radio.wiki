# Welcome to the team-radio wiki!

## Installation Guide

### Requirement

* NodeJS 8+

* NPM 5+

* PostgreSQL 9.6+

### Development

* Clone this project

* Install dependencies

```
npm install
```

* Generate enviroment variable

```
cp ./frontend/.env.development ./frontend/.env
```

_Note_: Feel free to change these variables if you want to.

* Start project

```
npm start
```

### Production

```
// TODO: Update this later!
```

### Document

* Development

```
npm run dev
```

* Production

```
npm start
```

## Editor & Code convention

We recommend using VS Code to enhance coding experience. You can download it from [here](https://code.visualstudio.com).

Recommend extensions for VS Code:
- Babel ES6/ES7
- Editor Config for VS Code
- ESLint
- Prettier - Code formatter
- jsx

Use these file for better code convention.

`.editorconfig`
```
# editorconfig.org
root = true

[*]
indent_style = space
indent_size = 2
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true

[*.md]
trim_trailing_whitespace = false
```

`.vscode/setting.json`
```
{
  "javascript.validate.enable": false,
  "prettier.semi": true,
  "prettier.singleQuote": true,
  "prettier.trailingComma": "all",
  "prettier.useTabs": false,
  "prettier.tabWidth": 2,
  "prettier.eslintIntegration": true,
  "editor.formatOnSave": true,
  "eslint.autoFixOnSave": true
}
```