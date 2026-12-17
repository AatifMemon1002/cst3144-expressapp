# After School Lessons – Back-End (Express.js + MongoDB)

**Module:** CST3144 Full Stack Development
**Part:** Back-end REST API for the After School Lessons Vue.js app

## 1. What this project does

This is the server side of an app where parents can browse after-school lessons (Math, Coding, Swimming and so on), add them to a cart and place an order.

The Vue.js front-end is hosted on GitHub Pages. It does not hold any data itself. It calls this API with `fetch()` to:

- get the list of lessons
- search lessons as the user types
- save an order at checkout
- update the number of spaces left in a lesson after an order

All data is stored in MongoDB Atlas (a cloud database). I used the native MongoDB Node.js driver, not Mongoose.

## 2. Tech stack

| Part | Used |
|---|---|
| Runtime | Node.js 18+ |
| Web framework | Express 4 |
| Database | MongoDB Atlas |
| DB driver | `mongodb` (native driver, v6) |
| Config | `dotenv` (reads the connection string from a `.env` file) |

## 3. Project structure

```
server.js           Main file: middleware, routes, error handling, start-up
seed.js             Loads the starting lessons into the database
data/lessons.json   12 sample lessons (subject, price, spaces, image)
images/             One picture per lesson (math.png, art.png, ...)
package.json        Dependencies and the "start" and "seed" scripts
.env.example        The settings the server needs, without real values
.gitignore          Keeps node_modules and .env (which holds the DB password) out of Git
```

## 4. Data model

There are two collections in the `afterschool` database.

**`lesson`**

```json
{ "subject": "Math", "price": 100, "spaces": 5, "image": "math.png" }
```

**`order`**

```json
{
  "name": "Jane Doe",
  "phone": "0501234567",
  "lessons": [{ "lessonId": "<ObjectId>", "subject": "Math", "spaces": 2 }],
  "totalSpaces": 2,
  "createdAt": "<date>"
}
```

I store the subject name inside each order line as well as the id. This way the order still makes sense on its own, even if the lesson is renamed later.

## 5. How a request flows through the server

Every request passes through four middleware functions, in this order, before it reaches a route:

1. **Logger** – prints the method, URL, status code and time taken to the console. For POST and PUT it also prints the request body. This helped a lot while testing.
2. **CORS** – the front-end runs on GitHub Pages, which is a different origin, so the browser would block the calls without these headers. It also answers the browser's `OPTIONS` pre-flight request with `204`.
3. **JSON parser** – `express.json()` turns the request body into `req.body`.
4. **Image middleware** – serves files from `/images`. If the file does not exist it returns a JSON error with `404` instead of an HTML page. I use `path.basename()` on the file name so a request like `/images/../server.js` cannot read files outside the images folder.

After the routes, there are two more handlers:

- a **404 handler** for any route that does not exist
- an **error handler** that returns `400` if the body is not valid JSON, and `500` for anything unexpected (the real error is logged on the server, not sent to the user)

Because Express 4 does not catch errors from `async` functions, I wrote a small `asyncRoute()` wrapper that passes any error from a route to this error handler.

## 6. API routes

| Method | Route | What it does |
|---|---|---|
| GET | `/` | Health check. Lists the available endpoints |
| GET | `/lessons` | Returns all lessons, sorted by subject |
| GET | `/search?q=term` | Returns lessons whose subject, price or spaces contain the term |
| POST | `/orders` | Validates and saves a new order |
| PUT | `/lessons/:id` | Updates one or more fields of a lesson |
| GET | `/images/:file` | Returns a lesson image, or a JSON error |

### GET /search – search as you type

The front-end calls this as the user types. The search is done in the database, not in the browser.

- `price` and `spaces` are numbers, so I convert them to strings with `$toString` and then use `$regexMatch`. This means typing `10` matches a price of `100`.
- The match is case-insensitive.
- I escape special characters (`.`, `*`, `+`, `?` …) before building the regex, so a search for `c++` does not break the query.
- An empty search returns all lessons.

### POST /orders – checkout

Steps the route follows:

1. **Validate the input.** Name must be letters and spaces only, and phone must be digits only. These are the same rules as the checkout form on the front-end. I check them on the server too, because anyone can call the API directly. Each lesson line must have a valid MongoDB id and a whole number of spaces of at least 1. All errors are collected and returned together with `400`.
2. **Merge duplicates.** If the cart has the same lesson twice, the spaces are added together.
3. **Check the lessons.** All lessons are loaded in one query using `$in`. If a lesson does not exist, the route returns `404`. If there are not enough spaces left, it returns `409 Conflict` with a clear message, for example "Only 2 space(s) left for Math".
4. **Save the order** with the total spaces and a timestamp, and return `201` with the new order id.

### PUT /lessons/:id – update a lesson

After an order is saved, the front-end calls this route to reduce the spaces of each lesson it booked. The route is generic, so it can update any allowed field, not only spaces.

- Only `subject`, `image`, `price` and `spaces` can be changed. Each field has its own check (for example, `spaces` must be a whole number of 0 or more).
- Any other field, such as `_id`, is rejected with `400`.
- It uses `findOneAndUpdate` with `$set` and returns the updated lesson, or `404` if the id does not exist.

## 7. Start-up and seeding

- `npm start` runs `server.js`. It connects to MongoDB **first** and only then starts listening, so no request arrives before the database is ready. If `MONGODB_URI` is missing, it stops with a clear message.
- `npm run seed` runs `seed.js`. It clears the `lesson` collection and inserts the 12 lessons from `data/lessons.json`. With `--reset-orders` it also clears all orders. I used this to reset the data between tests.
- I set the DNS servers to Google and Cloudflare (`8.8.8.8`, `1.1.1.1`) at the top of `server.js`. On some home and college networks the lookup that Atlas needs timed out (`querySrv ETIMEOUT`), and this fixed it.

## 8. Running it locally

```bash
npm install
# copy .env.example to .env and fill in:
#   MONGODB_URI=<your Atlas connection string>
#   DB_NAME=afterschool        (optional)
#   PORT=3000                  (optional)
npm run seed
npm start
```

Then open `http://localhost:3000/lessons` in the browser.

## 9. Known limitations and what I would improve

- **Order and space update are two separate steps.** The order is saved by `POST /orders`, and spaces are reduced by a separate `PUT` from the front-end. If two people book the last space at the same moment, both could pass the check. A better design would reduce the spaces inside the POST route using a conditional update (`spaces >= n`) or a MongoDB transaction.
- **No authentication.** Anyone can call `PUT /lessons/:id`. For a real system, this route should be for admins only.
- **CORS allows every origin (`*`).** This should be limited to the GitHub Pages address.
- **No automated tests yet.** I export `app` and a `setDb()` function from `server.js` so the routes can be tested with a test database later.
