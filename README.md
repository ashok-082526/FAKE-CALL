# Fake call (Android)

A small Android Studio project that simulates an outgoing call screen.

## Features
- Start a simulated call
- Dialing → ringing → connected states
- Connected-call timer
- End/reset button
- Uses a clearly fictional placeholder number
- No phone permissions, SIM access, network call, or real dialing

## Open and build
1. Install Android Studio.
2. Choose **Open** and select this `FakeCall` folder.
3. Allow Gradle sync to finish (internet is needed the first time to download Android Gradle Plugin dependencies).
4. Select an emulator or connect an Android phone with USB debugging enabled.
5. Press **Run**.

The app has no `CALL_PHONE` permission and cannot place real calls. The displayed number is a placeholder, not a dialable destination.
