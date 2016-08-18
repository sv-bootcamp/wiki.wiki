## General

* Language: [ES6](https://babeljs.io/docs/learn-es2015/)
* Backend Framework: [Express](https://expressjs.com/)
* Frontend Framework: [React](https://facebook.github.io/react/) + [Redux](https://github.com/reactjs/redux) + [Redux Thunk](https://github.com/gaearon/redux-thunk)
* Mobile Framework: [React Native](https://facebook.github.io/react-native/)

* General Unit Test: [Tape](https://github.com/substack/tape)
* React Unit Test: [Enzyme](https://github.com/airbnb/enzyme)
* Test Coverage: [Istanbul](https://github.com/gotwarlost/istanbul)
* Code Style: [ESLint](http://eslint.org/)
* Build: [Gulp](http://gulpjs.com/) [Webpack](https://webpack.github.io/)

## Style Guides
* ES6 (Javascript): <https://github.com/airbnb/javascript>
* React: <https://github.com/airbnb/javascript/tree/master/react>

## Directory Layout
* dist-client
 * javascripts
  * static
* dist-server
 * server
  * shared
* dist-test
 * client
 * server
   * shared
    * test
* src
 * client
 * server
 * shared
   * actions
    * components
    * containers
    * reducers
    * store.js
 * test
   * browser
    * node
* server.js
* config
* package.json
* translations
* gulpfile.js
* .babelrc
* .eslintrc

## Configuration
Configurations should be json files under /config directory. e.g. /config/common.json

## Getting Started
* npm init
* npm install --save babel-core express gulp react redux redux-thunk 
* npm install --save-dev babel-cli enzyme eslint nodemon tape 
...

## Deployment
Deploying Node.js Apps on Heroku: <https://devcenter.heroku.com/articles/deploying-nodejs>