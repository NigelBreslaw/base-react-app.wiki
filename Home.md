Welcome to the base-react-app wiki!

## The base app was created with:

**Standard app template with Typescript support**  
`npx create-react-app base-react-app --template typescript`

## Add eslint  
`npm install eslint --save-dev`

**Configure eslint**  
`npm init @eslint/config`

**How would you like to use ESLint? …**  
❯ To check syntax, find problems, and enforce code style

**? What type of modules does your project use?**  
❯ JavaScript modules (import/export)

**? Which framework does your project use?**  
❯ React

**Does your project use TypeScript?**  
› Yes

**? Where does your code run?**  
✔ Browser

**? How would you like to define a style for your project?**  
❯ Use a popular style guide

**? Which style guide do you want to follow?**  
❯ Airbnb: https://github.com/airbnb/javascript

**? What format do you want your config file to be in?**  
❯ JSON

**? Which package manager do you want to use?**  
❯ npm

## Manual config for eslint  
Tips found at this [page](https://andrebnassis.medium.com/setting-eslint-on-a-react-typescript-project-2021-1190a43ffba).

`npm install eslint-import-resolver-typescript --save-dev`  
And add on ‘eslintrc.json’, Add a new property “settings” to the json, as follow:  
```
"settings": {
    "import/resolver": {
    "typescript": {}
    }
}
```