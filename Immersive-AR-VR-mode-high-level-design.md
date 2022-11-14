# Content selection web app (external)

The content selection page should be a separate web app (not covered here), that includes the cinema-room as a hidden iframe, and communicates with it via "postMessage".

When the user decides to playback an asset, the regular web page modal UI should start, but the page's full screen mode button should instead post a message to the iframe to start an immersive webxr session.

# Cinema room web app

## Content selection

The app should have two modes of content selection, a built-in UI to select an asset from a list of publicly available demo assets, to used during development, and a different mode that listens to external play-out messages sent from a different window (e.g. parent window to child iframe).

## VR mode

The default mode where the user enters an immersive-vr webxr session, simulates a cinema room with a sofa with different seats and a cinematic screen where the video content is presented. User interaction is supported through hand tracking based UI, where a floating 2D canvas GUI tracks the user hand when the hand palm is facing him. The floating 2D GUI, contains a number of buttons, like pause, play & stop.

## AR mode

Additionally to the default VR mode, the user has access to a toggle button on the 2D hand tracked GUI that allows the transition between immersive-vr & immersive-ar mode for a mixed reality experience. In AR mode instead of being inside a virtual room, the user will see his real surroundings, and the system will detect some of the room's physical caracteristics like the room walls, where the user will then be able to attach a virtual screen.

User interaction diagram:
![cinema-room-ar](https://user-images.githubusercontent.com/2284171/201546924-9180b8f1-17ea-44f0-a90c-6585046f2ed6.png)
