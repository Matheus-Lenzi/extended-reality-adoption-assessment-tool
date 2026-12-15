# Items and rules per layer and role

Each assessment shows 85 items. The catalogue defines 87, because the ecosystem layer holds two leader/follower pairs (ECO8L/ECO8F, ECO9L/ECO9F) of which the integrator answers one side, depending on whether the organisation leads or follows the deployment.

| Layer | Adopter | Integrator | Developer | Items per assessment | Rules |
|---|---|---|---|---|---|
| 1 Task–technology fit | 16 | 9 | 19 | 44 | 18 |
| 2 Organizational readiness | 0 | 11 | 0 | 11 | 10 |
| 3 Human acceptance | 8 | 7 | 0 | 15 | 13 |
| 4 Ecosystem coordination | 0 | 14 (2 alternatives) | 3 | 15 | 12 |
| **Total** | 24 | 41 | 22 | **85** (87 defined) | **53** |

Rules by the role they address (from `rules.md`): layer 1: developer 10, integrator 6, adopter → integrator 1, adopter 1; layer 2: integrator 8, integrator → developer 2; layer 3: integrator 13; layer 4: integrator 12.

**Rules that never run.** Five of the 53 are defined but blocked in every configuration: RB-D1, RB3-11, RB3-12, RB4-11, RB4-12. Each carries the reason it is blocked, and the report lists them under the checks that could not be run.

**Configuration gate.** The gate records whether developer, integrator and adopters belong to one, two or three organisations and hides ecosystem items that do not apply. Only the one-organisation configuration hides anything (`source/pages.js`). Two and three organisations ask every item, because every relationship still crosses a boundary.

Sixteen items are hidden when one organisation holds all three roles: ECO1a, ECO1b, ECO1c, ECO2, ECO4, ECO5a, ECO5b, ECO5c, ECO6, ECO7a, ECO7b, ECO7c, ECO8L, ECO8F, ECO9L, ECO9F. ECO3 stays, because market movement does not depend on how the roles are held.

The eleven rules that read those items are **reported as not run, not removed from the count**. Each returns the reason "Not applicable. One organisation holds all three roles" (`source/evaluation.js`), and the report's own totals always add to 53 raised, cleared or skipped.
