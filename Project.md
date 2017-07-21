# MBTA Safe Arrival

The children of Boston need to get where they're going - school, sports practices, and home again - and parents can't always be there. Traveling via the MBTA system can be daunting for a child - navigating transfers, calculating routes to unfamiliar places, and maneuvering around delays and incidents are not trivial tasks.

MBTA Safe Arrival presents travelers with pre-configured travel itineraries and prompts them to affirm their progress. All the rider does is follow the directions and indicate successful completion or note problems - like a missed stop or train. The rider's status will be reported back to the parents in real-time along with notes about system delays.

### Domain Objects
* Trip - A trip contains information about what lines, stops, and transfers will be used to get from the origin to the destination via the MBTA system.
* Task - A task is a component of a trip that is specifically directed at the traveler and requires confirmation. Examples of tasks include boarding a train, exiting a train, and leaving a station.
* Response - A response accompanies a task and either confirms successful completion of the task or denotes a reason for failure. A response could mark a successful completed transfer or 