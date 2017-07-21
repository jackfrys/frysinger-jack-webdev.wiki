# MBTA Safe Arrival

The children of Boston need to get where they're going - school, sports practices, and home again - and parents can't always be there. Traveling via the MBTA system can be daunting for a child - navigating transfers, calculating routes to unfamiliar places, and maneuvering around delays and incidents are not trivial tasks.

MBTA Safe Arrival presents travelers with pre-configured travel itineraries and prompts them to affirm their progress. All the rider does is follow the directions and indicate successful completion or note problems - like a missed stop or train. The rider's status will be reported back to the parents in real-time along with notes about system delays.

### Domain Objects
* Trip - A trip contains information about what route - lines, stops, and transfers - will be used to get from the origin to the destination via the MBTA system and the steps, or **tasks**, needed to complete it.
* Task - A task is a component of a **trip** that is specifically directed at the **traveler** and requires confirmation. Examples of tasks include boarding a train, exiting a train, and leaving a station.
* Response - A response accompanies a **task** and either confirms successful completion of the task or denotes a reason for delay. A response could mark, for example, a successful completed transfer or a missed stop. A response can also accompany an entire **trip**.
* Delay - A factor that inhibits completion of the **trip** as planned. They can be the fault of the traveler or the MBTA system. Traveler problems are sent via **responses**.

## Human Users

## Parent
* Uses the included tools to compose **trips** between origins and destinations. Common points of interests and associated MBTA stops can be saved for easy reuse by themselves or other users. The **admin** moderates public routes.
* Delegates **trips** for use by a **traveler**, perhaps in response to a travel request.
* Observes the **traveler**'s progress along the route, completion of each step, and any **delays** encountered.

## Traveler
* Receives **trips** from the **parent** and an associated list of **tasks**.
* **Responds** to each step to denote completion or delay. Responses are observed by the **parent**.
* Submits publicly available **trips** to the **parent** for permission to travel.
* Receives information about system **delays**.

## Admin
* Manages the set of **parents** and **travelers** to prevent misuse of the service.
* Moderates **trips** shared publicly by **parents** for correctness and proper use.
* Adds **delays** that are not automatically added by the MBTA system.