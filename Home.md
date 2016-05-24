# Requirements

This is the initial stab at overall requirements / goals / objectives for this app.

## General
* As stand-alone as possible. 
  * We don't want to have to stand up a separate application server, a separate database, etc if at all possible. Passing around a single jar should be all that's needed to get this app up and running.
* All backend functionality should be exposed via a REST interface.
  * This allows us to make the GUI a secondary focus.
  * A solid REST interface should allow us to swap out or improve the GUI later.
    * A solid REST interface means the GUI doesn't even need to be finished...
* Pluggable authentication
  * User's web session should be passed to a function and the function should return a boolean.
  * This interface/class can be implemented/extended to enhance the functionality.
* Java
* SQLite
  * This is only acceptable if the implementation is 100% java. I don't believe this will be a problem.
* Maven

## The app shall
* Allow executables / packaged code to be uploaded to a remote system.
* Allow the uploaded packages to be executed with a configurable command line.
* Track the uploads
  * Who, what, when.
* Visualize
  * Display the who, what, when in a table.
* Use JSON as its format for communication with the front-end

## Additionals
* The GUI is a secondary focus, but nobody likes an ugly GUI. I recommend [bootstrap](http://getbootstrap.com/) for making simple but easy to look at web interfaces. However, the main focus is absolutely on the backend.
* Research and consider using the Typesafe Config library for all of your configuration needs
* Please feel free to make any suggestion about anything. If you think something would be cool, it probably will be, and we can add it the backlog/roadmap. Worst case is we don't get to it. 




