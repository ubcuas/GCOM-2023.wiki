| Category | Modules |
| --- | --- |
| Directly Reports To | GCOM Backend |
| Directly Receives From | GCOM Backend |
| Indirectly Reports To | Rerouting |
| Indirectly Receives From | Camera Feed |

## Information
ODLC is responsible for detecting, locating and classifying objects picked up by the camera. As of now, we estimate the fastest processing time per image to be 0.5s / image


## Plan
The current plan is to allow them to GET images from a file server which stores the last 20 images posted. Given the low framerate and relatively high processing time of ODLC, this solution seems viable as of now.