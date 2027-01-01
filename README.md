# Event Registration System

A Node.js API for organizing events and tracking attendance registrations. The system separates event management from participant sign-ups: HR users maintain event records, while participants register, cancel, and look up their own registrations.

## How registration works

A registration is a separate MongoDB document linking a user and an event. When a participant signs up for an event, the handler takes the user ID from the authenticated request, looks up the user and event, checks for an existing registration for that pair, then creates the link. Cancellation removes the matching registration without deleting either the user or the event.

- [Registration handlers](src/modules/Registration/controller/reg.controller.js)
- [Registration model](DB/models/Registration.model.js) · [Event model](DB/models/Event.model.js)
- [Event handlers](src/modules/event/controller/event.controller.js)

## Run locally

You need Node.js, npm, and a MongoDB instance you control. The application uses ES modules and has no build step.

```sh
git clone https://github.com/Mo7amed-Ali186/Event-Registration-System.git
cd Event-Registration-System
npm ci
```

Create `config/.env` in the repository root. Use a local development database and your own signing secret; do not commit the file.

```dotenv
PORT=3000
URI=mongodb://127.0.0.1:27017/event_registration_dev
TOKEN_SIGNATURE=replace-with-a-random-local-signing-secret
SALT_ROUND=12
BEARER_KEY="Bearer "
```

`SALT_ROUND` is the bcrypt cost used when hashing passwords. The space inside the quoted `BEARER_KEY` value is intentional: it separates the prefix from the access token in the HTTP header.

```sh
npm start
```

With the example configuration, the API listens at `http://localhost:3000`. The [entry point](server.js) loads the environment file and [bootstrap](src/bootstrap.js) mounts the routers and initializes the [database connection](DB/connection.js).

## Selected endpoints

Send JSON request bodies with `Content-Type: application/json`. For protected requests, pass the `token` from sign-in as `Authorization: Bearer <access-token>` when using the configuration above.

| Method and path | Purpose | Access |
| --- | --- | --- |
| `POST /auth/signUp` | Create an account | Public |
| `POST /auth/logIn` | Sign in with `emailOrMobileNumber` and `password` | Public |
| `POST /event/addEvent` | Create an event with a title, description, date, and location | HR |
| `GET /event/getAll` | List events | HR |
| `POST /register/registerEvent` | Register for the event identified by `eventId` in the body | User |
| `DELETE /register/cancel` | Cancel the current user's registration for the `eventId` in the body | User |
| `GET /register/getUR` | List registrations belonging to the signed-in user | User or HR |

**Example:** with an existing local event and a signed-in participant, set `EVENT_ID` to the event ID and `TOKEN` to that participant's access token in your shell:

```sh
curl -X POST http://localhost:3000/register/registerEvent \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d "{\"eventId\":\"${EVENT_ID}\"}"
```

The handler returns `201` when it creates the registration and `400` if the same user is already registered for that event.

## Implementation notes

- **API:** Express routers for [accounts](src/modules/auth/auth.routes.js), [profile management](src/modules/User/user.routes.js), [events](src/modules/event/event.routes.js), and [registrations](src/modules/Registration/reg.routes.js).
- **Persistence:** Mongoose models for users, events, and registrations. The registration schema stores references and a registration timestamp.
- **Request handling:** Joi schemas validate account and event inputs. Protected routes use JWT authentication and role checks.
- **Tests:** `npm test` is a placeholder in [package.json](package.json); no automated test suite is configured by that script.
