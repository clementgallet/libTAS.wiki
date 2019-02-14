### Near future

* RAM Search/Watch:
  * Add string and array types
* Intercept accesses to /dev/urandom as a source of randomness
* Add tooltips to help the user
* Log random calls, display and sort them by calling addresses, keep a call count and last returned value

### Not so near future

* Playing with the thread scheduler might add more determinism to multithreaded games
* Add the option to make certain threads to run synchronously, i.e. don't start the thread but call the function instead.
* Add to the state loading code the ability to stop and recover threads. It would need to build a correspondence table between game pthread ids and real pthread ids, and wrap every pthread functions that use the pthread id.
