# Schedule
The development plan, actual time required, and dates during which each step occurred are outlined below. It contains the following phases:
*   Design phase.
*   v0.2.0: Ember client with v0.1 functionality (search by matrix code)
*   v0.2.1: Ember client with v0.2 attribute search on a v0.1 database server, limited to those attributes that exist in the v0.1 database.
*   v0.2.2: Server with v0.2 database structures
*   v0.2.3: Server with re-seed v0.2 database with full Linotype dataset
*   v0.2.4: Ember client with full v0.2 attribute search activated
*   v0.2.5: Remaining UI/UX issues not addressed while implementing functionality of previous point releases.

Each point release concludes with a public deployment.

## Design & preparation
This phase includes:
*   Design documentation
*   Deploy the Ember client repo
*   Groom deferred issues from v0.1 to select issues which must be addressed in v0.2 (client & server)

#### Design documentation
- [ ]  UI-UX
  - [x]  User stories — **½ hr** _2017 Jul 14–15_
  - [ ]  UX flow — **2 hr** _2017 Jul 15-16_
  - [ ]  Wireframes — **3 hr** _2017 Jul 16_
- [ ]  v0.2 update to ERD
- [ ]  API v0.2 revisions
  - [ ]  auth
  - [ ]  matrix
- [x]  Decompose workload into point releases — **1 hour** _2017 Jul 16_
- [ ]  Prepare presentation materials

#### Repo preparation
- [x] Create client v0.2 Ember template repo - **¾ hr** _2017 Jul 14_
  - [ ] Update README and Wiki docs from v0.1, using planning output - **½ hr** _2017 Jul 14_
  - [x] Migrate issues from v0.1 - **½ hr** _2017 Jul 14_
  - [ ] Identify & sort open issues into point releases - **¼ hr** _2017 Jul 14_
- [ ] v0.2 server repo:
  - [ ] Update README and Wiki docs from v0.1, using planning output
  - [x] Identify & sort open issues into point releases — **½ hr** _2017 Jul 16 Sun_

### Client preparation
- [ ] Ember pre-work
  - [ ] Local auth working with v0.1 local server
  - [ ] Test deployment; get auth working with v0.1 Heroku server

2. Ember client with v0.1 functionality
- [ ] Select an Ember table add-on
- [ ] Decompose functional design down to the component/utility level
- [ ] Pseudo-code, refine decomposition

## Server preparation
- [ ] Database prep:
  - [x] Excel spreadsheet to cleanse raw data - **40 hours** _2017 Jul 08–13_
  - [ ] Export to CSV
- [ ] Migrate databases to new ERD
- [ ] Update seed program to ingest new CSV
- [ ] Ingest & inspect result
- [ ] Decompose functional design changes needed to support ERD & API v0.2
- [ ] Pseudo-code, refine decomposition

## Code, test, deploy

## Final presentation materials
