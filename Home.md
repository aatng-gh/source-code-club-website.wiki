### SOURCE CODE CLUB WIKI


#### Naming Conventions
* Component: PascalCase
`const Home = () => {...}`
* Method: camelCase
`const toggleCheckbox = () => {...}`
* Component file: PascalCase `Navbar.js`
* Page file: dash-case, preferably one word `index.js`
* Component directory: dash-case `project-list`
* Event handler function: add prefix **handle** `const handleCloseModal = () => {...}`
* Props when passing event handler function: add prefix **on** `<Project onCloseModal={...}/>`