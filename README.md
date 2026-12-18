# After School Classes – Front-End (CST3144)

Vue.js (2.7, from CDN) app where students and parents browse after-school lessons, add spaces to a cart and check out.
All data comes from the Express.js back-end through `fetch` (promises).

- Lessons: `GET /lessons` on start-up, shown with `v-for` (subject, location, price, spaces, icon and image)
- Sort by subject, location, price or spaces, ascending or descending
- Add to cart / remove from cart (spaces update immediately)
- Checkout with name (letters only) and phone (numbers only) validated by regular expressions
- On checkout: `POST /orders`, then `PUT /lessons/:id` to set each lesson's new number of spaces
- Challenge: server-side search (`GET /search?q=`) as you type, and a teacher filter (`GET /teachers`, `GET /teachers/:id/lessons`)

The back-end address is set in `API_URL` at the bottom of `index.html` (opening the page locally uses `http://localhost:3000`).
