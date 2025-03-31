### Docker and Container Architecture
* Make all or most of the setting- / feature-flags configurable via environment variables
  * this can be used to improve the docker image and make it more customizable to the users' needs.

### Architecture and Code
* Make a Single class to bundle up all global singletons and distribute them from there (get rid of undeclared global constants)
* Make a Route Service class and get rid of hardcoded path strings. Make one place to organize all paths in OSIRIS
