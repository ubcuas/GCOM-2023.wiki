| Category | Modules |
| --- | --- |
| Directly Reports To | GCOM Backend, Collision Detection |
| Directly Receives From | GCOM Backend |
| Indirectly Reports To | Rerouting |
| Indirectly Receives From | MissionPlanner Scripts |

## Information
Remote ID is responsible for the transmission and receiving of Remote ID signals, as required by the FAA. Will use a product called the [DroneTag] Mini(https://dronetag.cz/products/mini/). Refresh rate is uncertain. Remote ID will directly communicate with Collision Detection.


## Plan
The current plan is to allow them to POST to a file server which stores the last 20 images posted. ODLC will then be able to request these images. Given the low framerate and relatively high processing time of ODLC, this solution seems viable as of now.