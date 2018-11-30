# Design Tips
This page is meant for you to take notes about good or bad styles in XenoTrade. If you hit a roadblock that you suddenly find a solution to, write about it here. If you have really good advice for designing widgets, write it here. This page is meant to be open for discussion and to increase productivity.

## No Multiple Inheritance With PyQt
This is something that took me weeks to figure out. I was getting some segmentation faults at really strange times in the update manager.

### The Problem
The Dashboard and StockList widgets inherited from QGroupBox and Updatable (now removed). Updatable inherited from QObject so that it could emit signals. When I tried to connect the signals, a segmentation fault came up. The User class inherited from XenoObject (which has no super classes) and Updatable. I could successfully connect the signal for the User class, but the exact same signal in the Dashboard and StockList classes didn't have the 'connect' method or something.

### The Solution
2 options:
* remove all Qt related stuff from all but 1 base classes. In the header comment of the base class, give the user instructions on how to incorporate the missing parts into the subclass.

OR

* Instead of inheriting from multiple Qt classes, consider making/using a template in the src/templates folder. The template should have all of the intended functionality built in already and instructions for how to use it in the comment at the top of the file. These templates should not be inherited from or instantiated, but copied and pasted into another module and expanded upon.