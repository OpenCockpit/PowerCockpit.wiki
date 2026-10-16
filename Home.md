# PowerCockpit

PowerCockpit makes Enigma2 finish its work before the receiver switches off. When you shut the box down while a recording is running or about to start, a download or a file operation is going on, or someone is streaming from the box, it does not switch off and does not cut these off. It goes to standby instead and shuts down by itself when everything is done.

It has no screens and no setup screen: install it and it takes over the standby and shutdown of Enigma2. It works together with JobCockpit, which is installed with it.

## Pages

| Page | Content |
|---|---|
| [User Guide](User-Guide) | What happens when you shut down, what the box waits for, the messages you see, the interplay with the other Cockpit plugins, and troubleshooting |

## At a glance

- Recordings that run, and timers that start within 6 minutes, delay the shutdown.
- Background jobs of all plugins delay it too: downloads, file operations, timeshift recordings.
- A client that streams from the box delays it.
- After the work is done the box shuts down on its own. If you switch the box on again before that, the shutdown is cancelled.
- With MovieCockpit it also empties the trashcan and archives recordings when the box is shut down.
- Replaces the *SafePowerOff* plugin.
