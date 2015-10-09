react-es6
=========

#Upgrade to react v0.14

On october 7th, 2015, [Facebook released the v0.14 of react](https://facebook.github.io/react/blog/2015/10/07/react-v0.14.html). I decided to follow up and upgrade the version of react on this project.

I had to upgrade [react-router](https://github.com/rackt/react-router) since the peerDependency didn't match anymore with the new react version. In fact, this was the main part of the migration work.

You should checkout this [commit containing the whole migration part](https://github.com/topheman/react-es6/commit/54f4913f29838938c7dad07d3f5b6859c1536cef) - also see [release v0.8.0](https://github.com/topheman/react-es6/releases/tag/v0.8.0)