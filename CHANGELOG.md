# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); releases are named by the date they reached production,
and each entry says why the change was made.

## [Unreleased]

## [2026-12-15]

### Added

- `README.md` explains local setup (prerequisites, env vars, seeding and running) and the directory layout, so how the 2016 app works is written down before the rebuild in #16 changes it (#10)
- `CONTRIBUTING.md` describes the branch workflow (issues, `feature/` and `fix/` branches from `develop`, pull requests into `develop`, QA on `beta`, production deploys to `master`) and `CHANGELOG.md` records each release, so every change reaches production through a reviewed pull request with release notes (#10)
- Claude Code project setup: `CLAUDE.md`, project skills, review agents and a git guard hook, so Claude Code follows this project's workflow and conventions (#10)

### Changed

- **Breaking:** Dependencies move to current versions (Express 5, Mongoose 9, connect-mongo 6, Passport 0.7, Twilio 6) and `package-lock.json` is regenerated, which takes `npm audit` from 69 findings (20 critical, 29 high) to 1 moderate and lets `npm ci` install on Node 24; the 2016 code doesn't run on them yet, so `npm start` fails until the rebuild in #16 (#17, #2, #3, #4, #6, #7, #8, #38)
- **Breaking:** Node 20.19 or newer is required, because Mongoose 9 and its MongoDB driver 7 need it (#17)
- `npm start` runs `node --watch` instead of nodemon, because nodemon was the only package pulling in minimatch, which had two OSV findings (#17)

### Removed

- `schedule.js` and the `request` package: the script only requested `/listCheck` on the 2016 Heroku app, which no longer exists, and `request` is deprecated and caused both remaining critical audit findings (#17)

### Security

- Dependabot and a Security workflow (gitleaks, OSV-Scanner, zizmor, Trivy) check every pull request into `develop`, and `SECURITY.md` says how to report a vulnerability, because the 2019 dependency tree had dozens of known vulnerabilities and nothing was watching it (#10, #23)
- OSV-Scanner ignores GHSA-7f5c-rpf4-86p8 in hbs 4.4.0 until 2027-03-31, because hbs has no fixed release and the advisory needs user-controlled keys in `res.render`'s options, which no call here passes (#17)

## [2019-03-05]

### Changed

- Dependencies are locked in `package-lock.json`, and `twilio` moves from 2.x to 3.x (8c17145)

## [2016-11-17]

### Changed

- Every page is restyled, and `public/stylesheets/style.css` is cleaned up (472eac4)

### Fixed

- The `Models/` folder is renamed to `models/`, so `require('./models/models')` resolves on Heroku's case-sensitive file system (d09f935, 952e188)

## [2016-11-10]

### Added

- Groups for friends deciding where to go out: create one with a name and description, add members by username, and delete it (d063e6c)
- Votes over a date range: pick event types, and the group's candidates come from an event catalog that `seed.js` loads from `events.json` (d063e6c)
- Yes-or-no voting on each event, one at a time, with results ranked by yes votes and a page of the winners (d063e6c)
- Accounts with a username, password and phone number, confirmed by a 4-digit code sent by text message (d063e6c)
- Text messages to the group when a vote closes, because everyone voted or its time limit passed, and when a member confirms the winning event (d063e6c)

### Security

- The MongoDB URI, Twilio credentials and sending number are read from `MONGODB_URI`, `ACCOUNT_SID`, `AUTH_TOKEN` and `FROM_PHONE` instead of the code (f0390be)
