### 1. Branch Purpose

This branch is meant to demo a way to implement functionality to detect and log edits made to the codebase that iTrace is being used to monitor.

### 2. Current Functionality

Currently, this branch has functionality to intercept modify events and log them to a diff file.

### 3. Next Steps

The first thing that would be good to add will be to use the API provided by the stylized text object in order to figure out what characters were added during a modify event and then add this information to the log file. This can be accomplished using the position and length attributes stored in the modify event. After this, it might also make sense to store the events in an in memory queue rather than writing them directly to a file, and then create a separate thread that reads the events from the queue and then handles the file writing so that we do not perform a large amount of file writes on the main UI thread. Lastly, we will probably want to store the output file in a different file format than it is currently, as right now it is just stored as a text file.

### 4. Known Issues
The extended modify event does not detect changes that are made via the undo and redo shortcuts, and so we may need to check to see if there is a different event that provides this information: ([Widget event docs](https://help.eclipse.org/latest/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Fguide%2Fswt_widgets_events.htm)).