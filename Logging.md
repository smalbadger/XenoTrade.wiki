# Logging
The purpose of this page is to voice some concerns about logging style as well as to introduce some conventions to follow when logging in XenoTrade. If you've looked at log files before, you may have noticed how difficult they can be to follow. They become more difficult to follow as the system becomes more complex and different logging levels are used.

## What is Logging
Logging is a method of writing what is happening in your program. In python, we specify the log file that we want to use, and all logging messages will be written to that file. we can assign a range of levels to a message (i.e. CRITICAL, ERROR, WARNING, INFO, DEBUG, ... etc.). This makes it easy to tell the developer how important messages are. Each of the levels are assigned a numerical value which allows for filtering. If we set the logging level to be INFO, only messages that have the severity of INFO and above will be displayed in the log file. If we set the logging level to INFO, DEBUG messages won't appear. The python logging module allows us to format we want our logging messages to be in.

## Why We Log
Logging can be helpful in many different ways. The most obvious way is that it can make the application easier to debug. Since XenoTrade is a multi-threaded application, it can be difficult to force all error messages to be shown. As a result, the application may stop unexpectedly, hang, or throw an exception in the background, but you never see it. By logging important events that happen in the application, we can trace where the bug may be much easier. If you're just probing for a bug, you can easily put debug messages in the log that would be filtered out at a higher level.

## Abuses of logging
Since logging is so great, why not just put logging messages on every line? This is what I though too, but I found that it just becomes to difficult to understand the log file. If you log in a loop, You'll get globs of repetitive messages. It's very easy to abuse your powers with logging, so we'll stick to some conventions:

## Conventions
### Logging levels
1. CRITICAL - Use this if something **will definitely** kill the program. Don't be stingy with these.
1. ERROR    - Use this if something **will definitely** cause problems, but the application will still run. Don't be stingy with these.
1. WARNING  - Use this if something **might** cause problems. If you use this message, try to include a reason for the message and/or a way to fix it.
1. INFO     - Use this if something important happens in the GUI. Do not use this for events that the user causes such as button clicks. This should be used sparingly. Do not use this for debugging purposes
  * good examples: 
    * "User successfully logged in: smalbadger"
    * "Dashboard mode switched to: Graph Viewer"
  * bad examples: 
    * "Submit login request button was pressed"
    * "Update function list set: []"
1. DEBUG   - Use this for bug-specific debugging. Once you've fixed the bug, delete all DEBUG messages to prevent message floods.



