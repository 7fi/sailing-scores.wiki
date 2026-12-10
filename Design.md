# Design

Sailing Scores scores college (ICSA) fleet-racing regattas and publishes the results. This page shows its data model as a UML class diagram: the users and their roles, the regattas and results they work with, and how the two connect.

![UML class diagram of Sailing Scores](images/design-class-diagram.png)

Each class is a MySQL table (`server/db/migrations/`), except **Place**, which comes from the Open-Meteo geocoding API. Attributes leave out ids, foreign keys and timestamps that only record changes.

## User types

Anyone can read the results without an account. Logging in adds features, and roles add permissions on top of that. Roles stack: one account can be a sailor, a team's coach and a site admin at once.

### Visitor (logged out)
- **Wants:** to check the standings at a regatta in progress, look up a team or sailor, or see the wind at a venue.
- **Can:** browse everything public: standings, full scores, who sailed (RP), sail rotations, teams and rosters, sailor profiles, venues, and the weather place search.
- **Can't:** follow anyone, save places or edit anything. Trying to sends them to log in. They have no account, so they aren't a class in the diagram.

### Sailor (logged in)
- **Wants:** their own results in one place, and to keep up with teammates and rivals.
- **Can:**
  - claim their sailor record, so their regattas show on their profile (a manager of their team approves the claim);
  - follow sailors and other accounts;
  - save places from the weather search;
  - see a "For you" column on the home page;
  - edit their name, class year and password.
- **Privacy:** their email, saved places and list of followers are visible only to them.
- **In the diagram:** User, with its Profile and a claimed Sailor.

### Team manager (coach, captain or manager)
- **Wants:** an accurate roster and record for their team, and an easy way to run the regattas their team hosts.
- **Can:** everything a sailor can, plus:
  - edit the team's season roster and its managers;
  - approve claims on the team's sailors;
  - enter RP (who sailed which race) for the team's boats at any regatta;
  - create regattas and score the ones the team hosts: details, teams, sail rotation, finishes by sail number, penalties and finalizing.
- **Scorers:** a regatta's scorers can add other accounts as scorers, who can then score that one regatta without managing a team.
- **In the diagram:** TeamManager and RegattaScorer.

### Site admin
- **Wants:** correct data across the site, and the right people in the right roles.
- **Can:** everything above, for every team and regatta, plus:
  - grant or remove site admin and team roles at `/admin/users`;
  - add seasons;
  - decide any sailor claim;
  - reopen a finalized regatta;
  - set venue locations.
- **In the diagram:** SiteAdmin.

## How it maps to the reference diagram

| Reference diagram | In Sailing Scores |
|---|---|
| User | **User**: an account (name, email, password through Better Auth). Anyone can register. |
| User specializations | **SiteAdmin**, **TeamManager** (coach, captain or manager of a team) and **RegattaScorer**. They're roles held in their own tables, so one user can have several. Each role gets its own pages: admins get `/admin`, managers get their team's roster and manager editor, scorers get a regatta's Manage tab. |
| User to user association | **Follow**: a user follows another account, or a sailor's record. A profile lists who that person follows. Everyone else sees only how many followers they have. |
| User to domain model composition | **Profile** belongs to exactly one user and is deleted with it. |
| User to domain model associations | **SavedPlace**: a user saves a Place from the weather search, like a bookmark. **SailorClaim**: a user asks to link a Sailor record to their account, and a team manager approves it. Scorers and managers are also linked to the regattas they score and the teams they manage. |
| Domain models | **Regatta**, **Team**, **Sailor**, **Season**, **Venue**, **Conference**, **BoatClass**, and the scoring classes **Entry**, **Race**, **Finish**, **TeamPenalty**, **RpEntry**, **Rotation** and **RotationSail**. |
| Domain model compositions | A Regatta owns its Entries, its Races and its sail Rotation. A Rotation owns a RotationSail for each Entry in each division (the boat the Entry starts in), which also goes when the Entry is deleted. A Race owns its Finishes. An Entry owns its TeamPenalties and its computed EntryResult. A Team owns its Burgee. Deleting the owner deletes them. |
| Domain model aggregations | A Season, Venue and BoatClass each group regattas, and a Conference groups teams. The regattas and teams don't depend on them. |
| Domain model associations | **RosterEntry**: Sailor, Team and Season (who sailed for a team each season). **RpEntry**: Sailor, Entry and Race (who sailed which race in which boat). A regatta is hosted by one or more teams. |

## Relationships

**One to many**
- Regatta → Entry, Race
- Regatta → Rotation (at most one; without one the default is used)
- Rotation → RotationSail
- Entry → RotationSail (one per division)
- Race → Finish
- Entry → TeamPenalty
- Season → Regatta
- Team → Sailor (current team)
- User → SavedPlace, Follow, SailorClaim

**Many to many**
- Regatta ↔ Team, as hosts, and through Entry
- Sailor ↔ Team ↔ Season, through RosterEntry
- Sailor ↔ Race, through RpEntry
- User ↔ User and User ↔ Sailor, through Follow
- User ↔ Team, as TeamManager
- User ↔ Regatta, as RegattaScorer

**Computed sails.** Only each entry's first sail is stored. `Rotation.sailFor(entry, race)` works out the boat for any later race from the style (standard: up one sail; direct swap: even sails up, odd sails down; or none) and how many races go between moves.

**Derived data.** EntryResult (and the per-division results it summarizes) is written only by the scoring engine, in the same transaction as the change that triggered it. Pages read it instead of rescoring.

## Editing the diagram

The diagram is drawn in [draw.io](https://www.diagrams.net). The source is [`images/design-class-diagram.drawio`](images/design-class-diagram.drawio), and the PNG above also contains a copy of the diagram, so either file can be opened in draw.io: in the browser at app.diagrams.net, in the desktop app, or in VS Code with the Draw.io Integration extension.

After editing, export with File → Export as → PNG at 200% zoom, with "Include a copy of my diagram" checked. Save it over `images/design-class-diagram.png`, save the `.drawio` file too, and push both to the wiki.
