# Part 3 · Track C — Backend (Data Access and Database)

**Slides 48–54 · week 11 · `src/part3-advanced/track-c-backend/`**

An API whose layers you can test, swap and reason about.

```bash
npm start
curl localhost:4000/health
curl "localhost:4000/api/students?level=200"
```

## The layers (slide 50)

| Layer          | Job                                                  | File                         |
| -------------- | ---------------------------------------------------- | ---------------------------- |
| **Route**      | URL, method, middleware. No logic.                   | `routes/students.js`         |
| **Controller** | Read the request, call a service, send the response. | `controllers/students.js`    |
| **Service**    | Business rules, orchestration.                       | `services/studentService.js` |
| **Repository** | The only code that knows the database.               | `repositories/`              |
| **Database**   | MongoDB collection with indexes.                     | `models/Student.js`          |

Each layer talks only to the one below it. **Proof, not slogan:** set `MONGODB_URI`
and the API switches from the in-memory store to Mongoose. One file changes; the
services, controllers, routes and every test stay exactly as they are.

## Endpoints

| Method | Path                 | Auth | Notes                                   |
| ------ | -------------------- | :--: | --------------------------------------- |
| GET    | `/health`            |  —   | Liveness                                |
| POST   | `/api/auth/register` |  —   | Rate limited                            |
| POST   | `/api/auth/login`    |  —   | Returns a 1-hour JWT                    |
| GET    | `/api/students`      |  —   | `?level=&page=&size=` , paginated       |
| GET    | `/api/students/:id`  |  —   | 404 if missing                          |
| POST   | `/api/students`      |  ✓   | 201, validated, 409 on duplicate matric |
| PATCH  | `/api/students/:id`  |  ✓   | Partial update                          |
| DELETE | `/api/students/:id`  |  ✓   | 404 on a second attempt                 |

Status codes: **200** ok · **201** created · **400** bad input · **401** unauthenticated
· **403** forbidden · **404** missing · **409** conflict · **429** rate limited · **500** server.

## Validation and errors (slide 52)

Joi schemas in `schemas.js` run at the edge with `abortEarly: false` and
`stripUnknown: true` — unknown fields are dropped, not stored. Every failure leaves
through one handler in one shape: `{ "error": "..." }`. 500s are logged; 400s are not,
because user mistakes are not incidents. Stack traces never reach the client.

## Security (slide 53)

- `bcrypt.hash(password, 12)` — never store plaintext (`bcryptjs` here; same API).
- JWT with `expiresIn: '1h'`, secret from `process.env.JWT_SECRET`.
- Login failures return one message: never reveal which half was wrong.
- `requireRole` — being logged in is not the same as being allowed.
- Rate limiting on `/register` and `/login`, disabled under `NODE_ENV=test`.
- `.env` gitignored; `x-powered-by` disabled.

## Testing

See [Testing](../testing.md). 15 Supertest cases, no database, no network.
