 Welcome to the CHRONELLE-Pomodoro-Timer wiki!


 About Chronelle

"Chronelle" is a customizable Pomodoro timer designed to make focus sessions feel calm and personal. It combines a countdown timer with planning tools, seasonal themes, and music options in one browser-based app.

  Features

- **Focus timer:** Set a session duration in minutes and seconds, then start, pause, or reset the countdown.
- **Seven visual themes:** Choose Ocean, Winter, Summer, Autumn, Sakura, Spring, or Lavender. Your theme preference is saved in the browser.
- **Calendar and events:** View the current month, select a date, and add or remove events.
- **To-do list:** Add tasks and check them off as you complete them.
- **Music:** Play an audio file from your device during a focus session.
- **Spotify controls:** The app includes an optional Spotify connection and playback controls. Spotify setup is required first.
- **Demo sign-in screen:** Enter a name to open the timer. This is a welcome screen, not a real account system.

  Getting started

1. Open `Chronelle` in a modern browser.
2. Enter your name on the welcome screen.
3. Choose a theme from the timer’s theme menu.
4. Set the focus duration, then select **Start**.
5. Use the calendar, events, and to-do list to organize your work session.

  Using the timer

- Change "Minutes" and "Seconds" to set the duration.
- Select "Start" to begin or "Pause" to stop the countdown temporarily.
- Select "Reset" to restore the timer to the values in the duration fields.
- When the timer reaches zero, Chronelle displays a completion message.

  Using music

Select "Add Song" to choose an audio file from your device. Use **Music: On/Off** to control it. The browser may require you to interact with the page before allowing audio playback.

   Connecting Spotify

Spotify integration requires configuration by the app owner:

1. Create an app in the Spotify Developer Dashboard and copy its "Client ID".
2. Serve Chronelle over **HTTPS** or from **localhost**; opening it as a `file://` page won’t support the sign-in redirect.
3. Replace `YOUR_SPOTIFY_CLIENT_ID` in the HTML with the app’s Client ID.
4. Add the exact address of the hosted Chronelle page as a redirect URI in the Spotify app settings.
5. Publish the updated page, then select **Connect Spotify** in Chronelle.

Chronelle uses Spotify’s authorization flow and does not need a client secret or your Spotify password. Playback control requires an active Spotify device and a Spotify Premium account. The "Open Spotify Web Player" link can be used to start Spotify on a device.

  Data and privacy

- The welcome-screen name is used for that visit; it does not create an account or send email.
- The selected theme and calendar events are stored in the browser.
- Tasks are kept in the current page session and may not remain after the page is closed.
- Spotify authorization data is kept in the browser session for Spotify features.

  Publishing

Chronelle can be hosted as a static website, for example with GitHub Pages. For a site homepage, rename the HTML file to `index.html`, publish it from the repository’s Pages settings, and configure the deployed HTTPS URL as the Spotify redirect URI if Spotify is enabled.