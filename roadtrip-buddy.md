# Why the car on the iPad never drives backward

I built Roadtrip Buddy to give my kids a way to see how much of a drive is left. An iPhone handles GPS and routing. A paired iPad shows a little car moving toward a finish flag. The two devices exchange trip updates over a local connection.

The interesting design decision was what to do when the route gets longer. If we're halfway there and take a detour, the arrival time should move back. Should the car drive backward too?

I decided the car would show progress through the trip. The time and distance readouts would show the latest estimate for the route we're actually taking. Those numbers can change independently.

The phone projects each GPS reading onto the nearest segment of the route and measures the distance along the road. If the closest segment is at least 150 meters away, the app holds the previous estimate while it works out a new route.

A reroute starts from the car's current position on the display. If the car was at 50% and we drive halfway along the replacement route, it moves to 75%. The tradeoff is that the car can look farther along than the remaining mileage suggests, especially after a long detour.

The same idea applies to milestones. If traffic pushes the ETA from 28 minutes to 40 and it drops below 30 again, the iPad only celebrates once. The car stops at 99% until someone confirms arrival on the phone.

I used simulated routes to validate detours, changing arrival estimates, and milestone behavior during development. I’ve since used Roadtrip Buddy on a five-hour road trip, with the iPhone tracking the journey and the iPad displaying our progress from start to finish.