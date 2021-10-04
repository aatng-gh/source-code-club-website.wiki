### 🚀 Tech Stack
* Language: [JavaScript](https://www.javascript.com/)
* Front-end: [Next.js](https://nextjs.org/), [React.js](https://reactjs.org/), [MUI](https://mui.com/)
* Back-end: TBD


### ⛰ React Naming Conventions
* Component: use PascalCase
`const Home = () => {...}`
* Method: use camelCase
`const toggleCheckbox = () => {...}`
* Component file: use PascalCase `Navbar.js`
* Page file: use dash-case, preferably one word `index.js`
* Component directory: use dash-case `project-list`
* Event handler function: add prefix **handle** `const handleCloseModal = () => {...}`
* Props when passing event handler function: add prefix **on** `<Project onCloseModal={...}/>`


### 🤖 GitHub Commits, Pull Requests, Branching Conventions
* Commit: use present-tense verb + detail `Reorganize data files`
* Pull requests: add prefix **Feature** / **Bug** + present-tense verb + detail
`Feature: Add event border color`
* Feature branch: add prefix **feature-** `feature-add-event-border-color`
* Bug-fixing branch: add prefix **bug-** `bug-fix-event-list-overflowing`

... Work-in-progress
