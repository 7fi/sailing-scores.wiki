# Design

Sailing Scores scores college (ICSA) fleet-racing regattas and publishes the results. This page shows its data model as a UML class diagram: the users and their roles, the regattas and results they work with, and how the two connect.

![UML class diagram of Sailing Scores](images/design-class-diagram.png)

Each class is a MySQL table (`server/db/migrations/`), except **Place**, which comes from the Open-Meteo geocoding API. Attributes leave out ids, foreign keys and timestamps that only record changes.

## How it maps to the reference diagram

| Reference diagram | In Sailing Scores |
|---|---|
| User | **User**: an account (name, email, password through Better Auth). Anyone can register. |
| User specializations | **SiteAdmin**, **TeamManager** (coach, captain or manager of a team) and **RegattaScorer**. They're roles held in their own tables, so one user can have several. Each role gets its own pages: admins get `/admin`, managers get their team's roster and manager editor, scorers get a regatta's Manage tab. |
| User to user association | **Follow**: a user follows another account, or a sailor's record. A profile lists who that person follows. Everyone else sees only how many followers they have. |
| User to domain model composition | **Profile** belongs to exactly one user and is deleted with it. |
| User to domain model associations | **SavedPlace**: a user saves a Place from the weather search, like a bookmark. **SailorClaim**: a user asks to link a Sailor record to their account, and a team manager approves it. Scorers and managers are also linked to the regattas they score and the teams they manage. |
| Domain models | **Regatta**, **Team**, **Sailor**, **Season**, **Venue**, **Conference**, **BoatClass**, and the scoring classes **Entry**, **Race**, **Finish**, **TeamPenalty**, **RpEntry**. |
| Domain model compositions | A Regatta owns its Entries and Races. A Race owns its Finishes. An Entry owns its TeamPenalties and its computed EntryResult. A Team owns its Burgee. Deleting the owner deletes them. |
| Domain model aggregations | A Season, Venue and BoatClass each group regattas, and a Conference groups teams. The regattas and teams don't depend on them. |
| Domain model associations | **RosterEntry**: Sailor, Team and Season (who sailed for a team each season). **RpEntry**: Sailor, Entry and Race (who sailed which race in which boat). A regatta is hosted by one or more teams. |

## Relationships

**One to many**
- Regatta → Entry, Race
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

**Derived data.** EntryResult (and the per-division results it summarizes) is written only by the scoring engine, in the same transaction as the change that triggered it. Pages read it instead of rescoring.

## Editing the diagram

The source is [`images/design-class-diagram.mmd`](images/design-class-diagram.mmd), a Mermaid class diagram that uses the ELK layout. To regenerate the image:

```sh
npx -p @mermaid-js/mermaid-cli mmdc -i images/design-class-diagram.mmd -o images/design-class-diagram.png -b white -s 3
```
