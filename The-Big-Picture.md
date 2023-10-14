Currently, we have the following modules:
* GCOM Backend - This is us!
* GCOM Frontend - Handles all of the UI stuff for the ground control system
* MissionPlanner Scripts - Handles all of the stuff used to communicate with the drone and how
* [CameraFeed](https://github.com/ubcuas/GCOM-2023/wiki/CameraFeed) - Handles transmitting the camera feed
* [ODLC](https://github.com/ubcuas/GCOM-2023/wiki/ODLC) - Handles detection and classification of objects detected by the camera (only used for SUAS)
* [Remote ID](https://github.com/ubcuas/GCOM-2023/wiki/Remote-ID) - Handles the broadcast and receiving of all remote ID signals as required by the FAA
* Collision Detection - Handles detecting when we are going to crash
* Rerouting - As the name implies, handles rerouting, whether due to an object in the way, collision or localization on a ground object

Currently, this is how we expect everything to communicate. Arrows are uni-directional and represent data flows. If an arrow points from A to B, A is producing data and sending it to B, not vice versa.

```mermaid
flowchart LR
    A[GCOM Backend] <--> B(Rerouting)
    A <--> C[GCOM Frontend]
    A <--> D[Collision Detection]
    A <--> E[ODLC]
    A <--> F[MissionPlanner]
    A <--> G[Remote ID]
    A --> H[Camera Feed]
    G --> D
```
