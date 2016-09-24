Couldn't have website without CSS, so the choice is all about how to include that into the Universal App.

The problem with all solutions that involve components is what to do when the app is rendered on the server; how do we ensure that NodeJS knows what to do when it sees `import styles from './styles.css`.

The base app does include CSS, but not in a modular fashion, it is simply included as an asset within the html and has no connection to the code.

## Options?

There are currently 2 very popular options, plus a third option which seems to get overlooked:

  * CSS Imports
  * CSS Modules
  * CSS in JS

### CSS Imports


### CSS Modules


### CSS in JS


## Conclusion

