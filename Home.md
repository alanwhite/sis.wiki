Welcome to the sis wiki!

This project intends to provide a reference work for controlling Microsoft Window's habit of starting a new instance of an app when a file type that's been associated with that has been double clicked in the file manager.

One reason for needing this could be your app has a tabbed interface for dealing with multiple documents, and your app works best that way instead of lots of windows being open.

There are many ideas thrown out on Stackoverflow and the web as to how to deal wth this, usually either saying listen on a socket or use file locking but each was flawed somehow on it's own.

The socket examples always said "choose a port number" - what happens if someone else chose the same one? You'll get calls / bad press saying your app doesn't work. The system provides a way for a free port to be allocated when you start the app so we do that.

The problem that remains is how to communicate that port to other instances of your app that are started by Windows. We use a well known temporary file, in the users home directory, and place the port number in there.

In simple terms the logic of the app startup is if I can get an exclusive lock on the file then I'm the master instance and must allocate a port to listen on and write it in this file. If I can't get the exclusive lock I must be an additional instance so I read the port number and send that socket the filename I was passed by Windows.