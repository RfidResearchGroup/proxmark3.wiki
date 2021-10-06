# Proxmark3 Wishlist

_for all of you who has an wish of a feature but you are lacking the will and interest to commit to contribute but the idea is a good one and we don't want to loose track of it.  Then this list is for you._

You can edit and enter a line below.  For discussions about your idea, we urge you to use the [Proxmark3 forum](http://www.proxmark.org/forum/index.php). Start a thread and see if you can spark some interest!


## Further ideas
* MITM / Relay attacks using two Proxmark3
* Emulate a smart card with sim module 
* Project Walrus support
* Adding ISO 15693 - dual sub carrier support 
* Speed up brute force attacks by comparing differences in response waves rather than strictly decoding (Iceman's idea - I think I recalled this one correctly, but feel free to correct)
* Destructive brute force attacks (attempt to change data, then go back every X attempts and see if it changed)
  * May be useful in cases where multiple tags are suspected to have the same password and the data on one can be sacrificed
* Verbosity levels in the client that can be set from the command-line
  * Example: -vvvv debug-level feedback
  * default -vvv provides new user feedback and significant guidance
  * -vv lots of feedback, but without new user suggestions
  * -v extra feedback for power users
  * brief mode - minimal extra words, maybe delimited feedback
* Extremely user-friendly scripts to handle build environment dependency checks and installs
* Emulate a Mifare Card with customizable Tag/Reader nonces.