##Advanced tasks

I only expose in the README the **main npm tasks that you'll need**, but as you'll see in the package.json, there are more of theme (that you can mix with environment variables).

**Don't get overwhelmed by the number of tasks**, most of them are only handy shortcuts or tasks used in test / CI environments, you don't have to use them nor understand them.

###Build tasks

* `npm run build`: Basic build task which will generate all the assets (js/css/html) via webpack & gulp, highly customizable via env vars in the `build` folder.
* `npm run clean`: Cleans up `build` folder (doesn't remove `.git` folder & `.gitignore` file)
* `npm run build-prod`: Same as `npm run build`, but optimized for production
* `npm run build-prod-all`: Same as `npm run build-prod`, including both production & devtool version
* `npm run build-prod-owner`: Same as `npm run build-prod` preconfigured for topheman
* `npm run build-prod-all-owner`: Same as `npm run build-prod-all` preconfigured for topheman

###Test tasks

* `npm test`: Basic test command, linting & unit-testing the source code
* `npm run unit-test`: Only launches unit tests
* `npm run unit-test-watch`: Runs linting & unit tests in continue (useful when writing unit tests)
* `npm run lint`: Lints the source code
* `npm run lint-watch`: Lints the source code in continue (useful when you're fixing lots of linting errors)
* `npm run test-e2e`: launches end to end tests via protractor (by default on your current webpack dev server launched in mock mode)
* `npm run test-build`: Will `npm run build`, taking care of leaving the `build` folder like it was (by stashing/unstashing/resetting)

###Development tasks

* `npm run webpack`: Launches a basic webpack dev server, this task can be overloaded with all the env vars bellow
* `npm run webpack-lazy`: Same as `npm run webpack` but without watching/reload and will only create bundle on request
* `npm run webpack-dev`: Same as `npm run webpack`, with redux-devtools & connection to a local proxy
* `npm run webpack-mock`: Same as `npm run webpack`, with all http requests mocked (no network needed, used for e2e tests)
* `npm run webpack-mock-devtools`: Same as `npm run webpack-mock`, with redux-devtools
* `npm run webpack-dev-simple`: Same as `npm run webpack`, with redux-devtools

###Configuration tasks

* `npm run generate-http-fixtures`: Will generate `./test/fixtures/http.json` files, via [nock](https://github.com/pgte/nock), which will be used in mock mode (you shouldn't use it, you will change the data on which the tests are based)
* `npm run webdriver-manager-update`: Shortcut to `./node_modules/.bin/webdriver-manager update` (triggered at `npm postinstall` to retrieve the latest webdriver for selenium)

###Environment variables

* `NODE_ENV`: by default to `dev`:
	* `dev`: You'll have sourcemaps, more infos via the console for debugging
	* `mock`: All http requests will be mocked (used for unit/e2e tests)
	* `production`: Minification, optimization, cache invalidation ...
* `DEVTOOLS`: Includes the redux-devtools if set to `true`
* `API_ROOT_URL`: Allows you to change the url of the github API (if you go through a proxy like [topheman-apis-proxy](https://github.com/topheman/topheman-apis-proxy))
* `DISABLE_LINTER`: Disables linter if set to `true`