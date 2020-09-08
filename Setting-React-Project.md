* [Quick start creation React App](#quick-start-creation-react-app)
* [Deploy to production](#to-deploy-to-production)
* [React Router DOM](#react-router-dom)
* [Generate a unique ID with node.js](#generate-a-unique-id-with-nodejs)
---

## Quick start creation React App:

### To create React App:

:octocat: `npx create-react-app [my-app]`  

:octocat: `cd [my-app-folder]`

:octocat: `npm start`

### To see your app use:

http://localhost:3000/ 

### To deploy to production:

🚀 `npm run build`

### The basic app's structure is:

```
my-app/
  README.md
  node_modules
  package.json
  public/
    index.html
    favicon.ico
  src/
    App.css
    App.js
    App.test.js
    index.css
    index.js
    logo.svg
```
---

### React Router DOM

```
npm install --save react-router-dom
```

in a rendering page: 
```
import { BrowserRouter as Router, Route } from 'react-router-dom';
```
> 👀  _for GitHub Pages use HashRouter:_
```
import {HashRouter as Router, Route} from 'react-router-dom';
```
```
<Router>
      <Route exact path='/' render={props => (<React.Fragment>...</React.Fragment>)} />
      <Route path= '/about' component={ About } />
</Router>
```
inside  component:
```
import { Link } from 'react-router-dom';

<Link to= '/'>Home</Link>
<Link to= '/about'>About</Link> 
```
---
### Generate a unique ID with node.js:
```
npm install uuid
npm start
```
```
const newTodo = {
        id:uuid.v4(),
        title
      }
```
---