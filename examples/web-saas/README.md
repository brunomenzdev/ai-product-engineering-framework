# Illustrative web SaaS — Workshop Ledger

A small repair shop wants staff to track work without exposing other shops' orders. Standard fits a shared production service. The operator is the buyer in this scenario. Whether paper handoffs actually cause missed work remains a discovery question.

## Requirements and journey

| ID | Story | Acceptance example |
| --- | --- | --- |
| W1 | As a clerk I need to record a job while the customer waits. | Given active membership, saving a valid summary shows one open job. Retrying a timed-out save returns the same job. |
| W2 | As a technician I need to resume assigned work. | Selecting an assigned job opens its details. A closed job rejects an outdated edit and offers refresh. |
| W3 | As an owner I need access confined to my shop. | A member of another shop cannot read or change the job even with its ID. Revocation blocks the next operation. |

Journey — sign in, select shop, scan open jobs, create a job, correct missing information inline, save and return to the filtered list with the new job announced. Retain unsaved text on recoverable errors. Exclude billing and inventory.

## Design system

Original layout reference — a paper work queue with stable columns for job, assignee and status. Preserve alignment for comparison and drop secondary metadata on narrow screens. Use body and heading roles, a shared spacing unit, semantic surface and action colors, and status text independent of hue. Use one form field pattern with persistent labels, errors and visible focus. Check keyboard order, empty queue, long names, pending saves and stale edits on narrow and wide screens.

## Architecture and delivery

Use one modular application with identity, jobs and membership boundaries and a relational store. Compare hosted authentication with managing passwords locally. A hosted provider reduces credential handling but adds an outage dependency and requires approval of data handling. Verify identity and session validity, then resolve active shop membership server-side. Limit clerks to job intake, technicians to assigned updates and owners to membership administration and job access. Constrain every query by shop and action. Use a shop-scoped submission key and transaction for W1.

1. Establish membership and W3 denial tests with two synthetic shops. Verify revocation and restore a test backup.
2. Deliver W1 with validation, duplicate handling, accessible feedback and rendered checks. Measure accepted attempts and duplicate records without collecting customer text.
3. Add assignment and W2 with version checks. Pilot with one consenting shop, pause on any isolation failure and verify recovery before expansion.

Next decision — confirm the role matrix, provider terms and retention. No implementation or checks have run.
