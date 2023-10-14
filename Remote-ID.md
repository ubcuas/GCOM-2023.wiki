| Category | Modules |
| --- | --- |
| Directly Reports To | GCOM Backend, Collision Detection |
| Directly Receives From | GCOM Backend |
| Indirectly Reports To | Rerouting |
| Indirectly Receives From | MissionPlanner Scripts |

## Information
Remote ID is responsible for the transmission and receiving of Remote ID signals, as required by the FAA. Will use a product called the [DroneTag] Mini(https://dronetag.cz/products/mini/). Refresh rate is uncertain. 


## Plan
The current plan is to have remote ID receive data and send data to GCOM Backend, but also directly report to Collision Detection to avoid latency.