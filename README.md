# Practice Challenge: Toy Tales

You've got a friend in need! Again!  
Andy has misplaced his toys (again) and needs your help to organize them.

## Setup

All the information about Andy's toys can be found in the `db.json` file. We'll be using `json-server` to create a RESTful API for our database.

1. Run `npm install` to install dependencies.
2. Run `npm run server` to start up `json-server` at `http://localhost:3001`.
3. In another tab, run `npm run dev` to start the React app at `http://localhost:3000`.
4. In another tab, run `npm run test` to run the test suite.

## Component Hierarchy

- **App.jsx** → Root component, toggles form visibility, renders `ToyContainer`.
- **ToyContainer.jsx** → Holds toy state, fetches toys, and passes handlers down.
- **ToyForm.jsx** → Controlled form, sends POST request, calls `onAddToy`.
- **ToyCard.jsx** → Displays toy info, calls `onDelete` and `onLike`.

## Deliverables

- **GET /toys**  
  When the application loads, fetch the toy array and render `ToyCard` components.

- **POST /toys**  
  When the `ToyForm` is submitted, save a new toy to the server and render a new `ToyCard`.

- **DELETE /toys/:id**  
  When the `Donate to GoodWill` button is clicked, delete the toy from the server and remove it from the DOM.

- **PATCH /toys/:id**  
  When the like button is clicked, update the toy’s likes on the server and increment likes in the DOM.

## Notes

- Use controlled forms for `ToyForm`.
- Pass data down via props (`toy`, `onAddToy`, `onDelete`, `onLike`).
- Keep state in `ToyContainer` for the toy list.
 