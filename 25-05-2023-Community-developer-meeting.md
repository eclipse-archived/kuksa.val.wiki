# Link
[KUKSA developer meeting](https://eclipse.zoom.us/j/87644929505?pwd=cTRpYklVaS9xYjlhMXRtbS9IN0FCQT09)
# Agenda
* Presentation: array support in clients (Lukas Mittag)
* Discussion: (Better) feedback on actuation / set of actuators (Issue:https://github.com/eclipse/kuksa.val/issues/560) (Sebastian Schildt, John Argerus)
* Discussion about uProtocol (GM)

# Outcome
## Presentation part
-
## Report part
-
## Discussion part 
### uPrtocol: 
* How many bindings will be implemented (especially MQTT)
* small adapter to uProtocol on top of KUKSA ({serialize -> deserialize} often => ineffecient)
* Is it the next big thing or not? -> First figure out how it could be integrated.
* Amazon's working on something similar
=> potential is there but depends on community
### feedback actuation:
* on application level logic wise maybe not that different (just subscribe to the current value)
* aims to make sure a provider is there for something (could get complex)
* Is the adaption of the API worthwhile?
=> Use case is there but who would use it for real?

# Summary
## Links
https://github.com/eclipse-uprotocol
https://github.com/eclipse-uprotocol/uprotocol-spec

Participants: 7