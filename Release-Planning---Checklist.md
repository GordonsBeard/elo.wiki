This page will be very much in flux as we define future features. Before "shipping" a hard version number, these features need to be in place.

## Version 1
**User Control**
* ✔ Log in / Log out 
* ✔ Steam login via OpenID
* ✔ User profile pages (open challenges/matches, match history, rank summaries)

**Ladder**
* ✔ Ladder creation
* Ladder modification (toggling singups on/off, editing name/game played)
* Public vs unlisted ladders
* ✔ Joining public ladder
* Joining an unlisted ladder
* Max players allowed on ladder
* ✔ Leaving the ladder (adjusting all ranks below this user, up by one)

**Game**
* Game creation (admins only?)
* Game modification (if admins only then don't need to bother)

**Challenges/Matches**
* ✔ Challenges can be issued
* ✔ Challenges can be accepted/denied
* Challenges can timeout if not accepted fast enough
* Challenges can be retracted before a timeout period for no penalty. **requires database change**
* Matches can timeout if not reported upon fast enough
* ✔ Users will be notified of open challenges
* ✔ Users will be notified of scheduled matches
* ✔ User cannot challenge with open challenges or matches (from the same ladder)
* Reporting winner of challenges (two-step, with Ladder Owner as the moderator)

**Rank Handling**
* ✔ Last place always gets up arrow
* ✔ First place cannot challenge (get an up arrow)
* ✔ User can only challenge those above them with an up arrow, and below them with a down arrow.
* ✔ Losers always get a down arrow
* ✔ Winners always get an up arrow


### Version 1 Possibles
* Twitter / Google / Facebook login
* Ladder challenge weekly resets (ex: Every Saturday all challenges are reset)
* Private ladders and signups (invite only or accepted by Ladder Owner)
* Postponing challenges (not a cancel but asking if they could hold off for longer than the timeout) ((is this needed?))
* Min players before ladder can start or challenges can be issued
* "Event log" that will tell the story of the ladder (or a user)
* Ladder "lockout" (cannot leave and re-join ladder without approval)