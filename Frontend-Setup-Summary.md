## Setup
1. Get [yarn](https://yarnpkg.com/en/).
2. Go to root directory of project.
3. Run `yarn`

## Run Locally
1. `yarn run dev-server`
2. open `localhost:8080` in browser

## Deploy to github pages
1. `yarn build:production`
2. `yarn deploy`

Note: to change the github pages deploy config, change githubpages.js.

## Frameworks
* Built using react and redux
* using d3 for visualizations

## Notes on directory structure
* actions & actionsRequest: redux actions to for dispatching
	* actionsRequest: actions with API request side-effects
* containers: top level components
* components: all react non-container components
	* BeanUILibrary: core UI components
	* d3: visualization components
	* device: device related components
* data: data layer for data manipulation and structure definition
* selectors: uses the data layer to select data from the redux store

## Deprecated code:
* most analytics related code are deprecated, not yet removed to keep for reference when the new version is built out.

## App Interface
* Press 'i' to toggle nav.
