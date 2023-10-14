| Category | Modules |
| --- | --- |
| Directly Reports To | GCOM Backend |
| Directly Receives From | None |
| Indirectly Reports To | ODLC, GCOM Frontend |
| Indirectly Receives From | None |

## Information
CameraFeed uses [this camera](https://thinklucid.com/product/phoenix-20-mp-imx183/) which has a maximum resolution of 20MP and maximum FPS of 5.6. The scripts will be written in Python.


## Plan
The current plan is to allow them to POST to a file server which stores the last 20 images posted. ODLC will then be able to request these images. Given the low framerate and relatively high processing time of ODLC, this solution seems viable as of now.