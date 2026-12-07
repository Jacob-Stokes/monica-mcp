# Changelog

## Unreleased

- Pets: `monica_contact_info` kind `pet` lists, adds, updates and removes a contact's pets, by type (dog, cat, bird…) and name.
- Life events: `monica_contact_info` kind `life_event` (new job, moved, marriage, new child… 43 types), dated to the day, month or year. Monica 4's API can't list life event types, so they are matched to the ids Monica gives the first account on an install; on another account Monica refuses them (404).
- Food preferences: `food_preferences` on `monica_contacts` create and update.
- Emotions: `emotions` on `monica_activities` create and update, by name (joy, relief, nervousness…), and shown when reading an activity.
- `monica_contacts get` includes pets and life events by default.

## 2.1.1

- `monica_contacts list` sorted by name (the default) failed: Monica's API can't sort contacts by name. The server now sorts them itself.

## 2.1.0

- `MONICA_API_TOKEN_FILE`: read the Monica API token from a file instead of `MONICA_API_TOKEN`, for example one written by a setup container. The file is read again when it changes, so a token can be replaced without restarting the server.

## 2.0.0

A rewrite: fewer, clearer tools, and checked against a real Monica 4.1.2.

**Tools.** 21 tools become 14, each with an `action`. The [README](README.md#upgrading-from-1x) maps the old names to the new.
- Contacts, relationship types, activity types, contact field types, genders and countries are referred to by name or id. An ambiguous contact name is refused with the candidates and their ids.
- Invalid input is refused before reaching Monica, with what's allowed.
- Deleting anything needs `confirm: true`.
- Updates keep every field that isn't given: Monica's update API clears fields left out (a contact's birthdate, for one), so the server sends the current values with the change.
- Contact updates also cover `job`, `company` and how they met: the story, who introduced them, when they first met and an optional yearly reminder (`how_you_met`, `met_through`, `first_met`, `first_met_reminder`), building on [#5](https://github.com/Jacob-Stokes/monica-mcp/pull/5) by @Mihai-P.
- `monica_reminders` lists reminders by when they next come round, including repeating ones.
- New: `monica_journal`.
- Removed: groups, which Monica 4's API doesn't have, and the two resources, whose content `monica_contacts get` returns.

**Monica's quirks handled:**
- Rate limits: names already resolved are remembered, and on HTTP 429 the server waits for Monica's `Retry-After` and retries.
- Paginated reference lists, such as the 27 relationship types, are read in full.
- Lists Monica can only sort by creation (activities, calls, conversations) are ordered by date.
- Reminders and tasks of deleted contacts, which Monica keeps, are left out of lists, and deleting a contact removes its reminders and tasks first.

**Running it:**
- stdio, as before, or Streamable HTTP with a bearer token and optional OAuth 2.1 (`MCP_TRANSPORT=http`).
- A Docker image.
- `npx -y github:Jacob-Stokes/monica-mcp`.
- Configuration is unchanged (`MONICA_BASE_URL`, `MONICA_API_TOKEN`, `MONICA_TOKEN_TYPE`, `MONICA_USER_TOKEN`).

**Quality:**
- Unit tests and an HTTP transport test.
- An end-to-end test of every tool against a fresh Monica 4.1.2 in CI.
- An MIT LICENSE file.

## 0.1.0

The first version.
