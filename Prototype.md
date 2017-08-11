So far I have built support for the three user roles (admin, parent, traveler) and the ability to retrieve routes. A route is owned by a parent, so a logged-in parent can see all of their routes. A traveler can see routes that have been shared with them by a parent. The admin can see all routes.

Log-In Information:
1. Admin - jack/jack
2. Parent - parent/parent
3. Traveler - traveler/traveler

There is one route that is viewable by the traveler (who is also connected to the creating parent), so the same route is shown to all users at this time. However, if more routes are added via the back-end, visibility options can be customized and more support for editing and creating will be built out in the future.

My work for this milestone targets retrieving appropriate routes for each user.

http://frysinger-jack-webdev.herokuapp.com/project/index.html#!/