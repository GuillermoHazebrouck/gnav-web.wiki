<img src="https://github.com/GuillermoHazebrouck/gnav-web/blob/main/docs/g-nav-logo-small.png" width="80">

G-NAV is an **experimental** tactical navigation and situational awareness system for gliding. The system is based on a web server <b>of your own or your club</b> that provides a precompiled [progressive web app](https://en.wikipedia.org/wiki/Progressive_web_app) with offline capability along with all of the necessary data through the internet.
G-NAV is designed to stay as simple as possible by skipping complex customizations and super advanced features and by focusing on the most basic functionality that can be provided around the GPS sensor and mobile communication data.
Version 6A of the system is now considered stable, with no crashes or malfunctions observed on the main web browsers tested (Chrome, Firefox and Safari).

The G-NAV app provides all basic functions that you would expect from an advanced navigation tool:

***

**Moving map with geographic references:**

Simplified representation of the path, topography, airfields, ATC sectors, cities, rivers, railroads and place-marks. Part of this information can be imported from OpenAir and Shape files.

<img src="https://github.com/GuillermoHazebrouck/gnav-web/blob/main/docs/V6A/screenshots/V6A_Map.png" width="400">

***

**Alerts**

The system provides several kinds of visual and audible alerts.
* _ATC sector incursion/excursion_: turn ATC sectors on/off and setup visual and audible alerts for when entering, leaving or in both cases. You can do this directly on the main screen by touching the screen.
* _Critical range_: a sound is played when the home waypoint goes under the safety altitude for the given position and configured conditions (sink, wind and glider performance).
* _Critical slope_: when diving straight, a sound is played if the measured average slope is steeper than the one expected for the configured conditions.
* _100m climb detection_: a sound is played when 100m AGL are reached.

<img src="https://github.com/GuillermoHazebrouck/gnav-web/blob/main/docs/V6A/screenshots/V6A_Sector_Alerts.png" width="400">

***

**Omnidirectional range plot**

Real time plot of the range ahead or within a local cone, taking into account the position, altitude, topography, wind, expected average sink and aircraft performance. The local cone can be easily set to either 10:1 or to the optimal for the expected sink (M/C value).

The program does not allow automatic M/C setup. Instead (since version 6A), the average slope measured during straight flight is represented as a fraction of the expected slope on a graphical bar. This gives an indication of how much bigger or smaller the range area and necessary descent would be under the measured conditions.

<img src="https://github.com/GuillermoHazebrouck/gnav-web/blob/main/docs/V6A/screenshots/V6A_Range.png" width="400">

***

**Glider performance setup**

The system uses a fourth degree polynomial to approach the clean polar curve, and a second degree polynomial for a rough polar curve. Intermediate states can be selected by moving a slider.

The slider combines the clean skin drag polar with a rough skin drag polar, while it keeps the induced drag unaffected. At the bottom of the green area, the drag is on 100% clean, and at the top of the red area it is 100% rough.

<img src="https://github.com/GuillermoHazebrouck/gnav-web/blob/main/docs/V6A/screenshots/V6A_Aircraft.png" width="400">

The project provides scripts to process the glider polars curves and to generate the glider data files.

***

**Navigation planning and follow-up**

Definition and follow-up of waypoint based routes, along with estimations of flight performance, required altitude and optimal speed.

<img src="https://github.com/GuillermoHazebrouck/gnav-web/blob/main/docs/V6A/screenshots/V6A_Route_Editor.png" width="400">

<img src="https://github.com/GuillermoHazebrouck/gnav-web/blob/main/docs/V6A/screenshots/V6A_Strips.png" width="400">


***

**Flight register**

The app provides a timeline plot showing the most recent average climb and sink speeds during circling and dives.

***

**Local aeronautical information**

The system provides radio frequencies, QNH, a quick lookup table for altitude/FL conversion and updated meteo based on regional METAR stations. The server maintains the stations data updated and indicates the clients via the data when the next update should be available (for a new polling).

<img src="https://github.com/GuillermoHazebrouck/gnav-web/blob/main/docs/V6A/screenshots/V6A_Info.png" width="400">

***

**Electronic conspicuity: independent tracking and integration with OGN**

Users can request real time traffic surrounding the home waypoint or the current position. When doing so, the system can be configured to record the messages from registered users at server side.

The traffic is mainly taken from OGN and it is enriched (fused) with G-NAV users data. Both sources work independently on a single track data stack, making of the system an independent/redundant layer on top of the glider's FLARM.

- Redundancy: if your FLARM fails, G-NAV can still get surrounding tracks independently via the 4/5G mobile (or satellite) network, provided that there are still a mobile data and OGN reception points within reach. 
- Independence: if the region where you are flying has no OGN reception points, with G-NAV you can still see other G-NAV users via the mobile network. This can be helpful in such places.

The answer to each traffic request is carefully manufactured by the server for each user. The server checks for data consistency of all received tracks (discarding inconsistent data) and it provides only the surrounding tracks. The data is packed in a compact binary format that the app is able to parse very quickly. This is also done to reduce transferring delays and to protect the client from parsing errors.

Finally, all users can define a custom signature (two alphanumeric characters) at any time to be recognized by the others. To protect privacy and to keep the screen as clean as possible with more relevant information, we don't publish pilot names.

<img src="https://github.com/GuillermoHazebrouck/gnav-web/blob/main/docs/V6A/screenshots/V6A_Traffic.png" width="400">

***

**Simplified user interface**

The graphical interface has a fixed portrait format and the data is always located at the same place. There is a very limited number of sub pages and there is always a button to go straight back to the main navigation page.

Because of the vector based graphic system, the application adapts to a wide range of aspect ratios without changing the position of the elements and without compromising the visibility of the data.

Colors are fixed with the idea of keeping consitency of meanings, but of course they can be adapted via the client source code and then recompiling the client WASM module.

***

**Simulation mode**

You can run a simulation mode to learn using the navigation and range functions of the app, as well as to gain some valuable insight in how the wind can affect your range. In this mode you can control the direction of the glider using the direction widget at the right side of the screen. Thermals are indicated by triangles in the map. You can turn under the thermals to find the best climb. Note that the APRS function is completely disabled in this mode.
