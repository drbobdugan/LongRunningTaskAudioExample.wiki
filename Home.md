## LongRunningTaskAudioExample

A minimized project that demonstrates how create a long running iOS background task using audio.  The bulk of the project is a minimally modified version of **The Backgrounder** application by Gustavo Ambrozio [link](https://github.com/gpambrozio/TheBackgrounder.git).  Comments were added, code to detect when app was in the background was added, and deprecated code was updated.

The project can be run from xcode (lots of good debugging feedback) or standalone. After downloading, building, and running the project you will see a simple UI:

<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskAudioExample/Screenshot.png" height=500/>

- `Music Title`: the title of the audio file being played
- `00:00`: the number of seconds played so far in the current audio file
- `Play`: press to play/pause playing the audio file

Once the `Play` button is pressed the first audio file will be played.  The number of seconds played so far in the current audio file will be updated every 100ms.  Pressing the `Play` button again will pause playing of the audio file.  When the audio file is finished, the next audio file will be loaded and played.

While application is in background and suspended (e.g. press the home button and swipe to another application) AND audio file is playing, iOS treat the application as a long-running background task with INFINITE time.  Console output from the time observer method verifies this:

    2015-11-05 10:01:36.280 LongRunningTaskAudioExample[1432:374243] -[AppDelegate application:didFinishLaunchingWithOptions:]
    2015-11-05 10:01:36.407 LongRunningTaskAudioExample[1432:374243] -[AppDelegate applicationDidBecomeActive:]
    2015-11-05 10:01:44.317 LongRunningTaskAudioExample[1432:374243] -[AppDelegate applicationWillResignActive:]
    2015-11-05 10:01:44.321 LongRunningTaskAudioExample[1432:374243] App is backgrounded, music time is: 4.94
    2015-11-05 10:01:44.324 LongRunningTaskAudioExample[1432:374243] State: Inactive, BackgroundTimeRemaining: Infinite
    2015-11-05 10:01:44.331 LongRunningTaskAudioExample[1432:374243] App is backgrounded, music time is: 4.95
    2015-11-05 10:01:44.332 LongRunningTaskAudioExample[1432:374243] State: Inactive, BackgroundTimeRemaining: Infinite
    2015-11-05 10:01:44.341 LongRunningTaskAudioExample[1432:374243] App is backgrounded, music time is: 4.96
    2015-11-05 10:01:44.343 LongRunningTaskAudioExample[1432:374243] State: Inactive, BackgroundTimeRemaining: Infinite
    2015-11-05 10:01:44.351 LongRunningTaskAudioExample[1432:374243] App is backgrounded, music time is: 4.97
    2015-11-05 10:01:44.352 LongRunningTaskAudioExample[1432:374243] State: Inactive, BackgroundTimeRemaining: Infinite
    2015-11-05 10:01:44.361 LongRunningTaskAudioExample[1432:374243] App is backgrounded, music time is: 4.98
    ...