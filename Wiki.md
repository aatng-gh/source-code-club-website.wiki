### 🚀 Tech Stack
* Language: [JavaScript](https://www.javascript.com/)
* Front-end: [Next.js](https://nextjs.org/), [React.js](https://reactjs.org/), [MUI](https://mui.com/)
* Back-end: TBD

### ⛰ React Naming Conventions
* Component: PascalCase
`const Home = () => {...}`
* Method: camelCase
`const toggleCheckbox = () => {...}`
* Component file: PascalCase `Navbar.js`
* Page file: dash-case, preferably one word `index.js`
* Component directory: dash-case `project-list`
* Event handler function: add prefix **handle** `const handleCloseModal = () => {...}`
* Props when passing event handler function: add prefix **on** `<Project onCloseModal={...}/>`

### 🐟 GitHub Branching Conventions
* Feature branch: add prefix **feature-** `feature-add-event-border-color`
* Bug-fixing branch: add prefix **bug-** `bug-fix-event-list-overflowing`

WIP