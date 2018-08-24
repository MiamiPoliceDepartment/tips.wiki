The web app is designed to be simple and lightweight, with minimal dependencies. It is built on the following stack:

* HTML/CSS
* JavaScript (vanilla ES6 + Babel)
* Python 3.6 on Flask
* SQLite

### Overview

The UI asks simple, non-legalistic questions to determine the nature of the crime (robbery, burglary, etc.). It then asks questions about each suspect (up to five). Most questions prompt the user to choose from a set of answer choices; a few ask the user to enter a short description.

Once the app is done asking questions, it `POST`s the tip to the backend, where the tip is temporarily stored in a SQLite database for later retrieval via a RESTful API.

Every hour, an automated Sharepoint workflow pings the API. If there are any recently submitted tips, the API returns them as a JSON. The workflow parses the JSON, adds each tip to a List, and notifies the appropriate personnel. The workflow then tells the app to erase its database contents. No tip data is permanently stored online.

### Frontend

The frontend consists of a single HTML page, stylesheet, and minified JS file.

#### HTML

The HTML contains several dozen fieldsets, each of which poses a question (inside `<legend>` tag) and a series of answer choices (inside `<button>` tags), e.g.:

```
    <fieldset id='tip' class='hidden'>
        <legend>OK. What's this tip about?</legend>
        <button value='drugs'>Drug activity</button>
        <button value='crime'>Some other crime</button>
        <button value='fugitive'>A fugitive (someone hiding from the police)</button>
    </fieldset>
```

When the page loads, the only question visible is `id='intro'`. All the others are hidden (`class='hidden'`) by default. Only one question should be visible at any time.

References to "the suspect" are inside `<span>` tags. Each of these spans has a class of `"pronoun-subject"`, `"pronoun-possessive"`, or `"pronoun-object"` according to its grammatical role. If the user identifies the suspect's gender, then the inner text of each tag will be replaced with the appropriate pronoun (e.g. "he", "his", "him"). *See* `setGenderPronouns()`.

#### JavaScript

The JS was written in vanilla ES6, then converted to es2015 via Babel and minified. How it works:
 
* The app listens for the user to click on an answer choice (see `addButtonListener`) or enter information in a `<textarea>` (see `addSubmitListener` and `addTextareaListener`).
* When the user clicks a button or submits an answer, its `value` and parent (fieldset) `id` are passed into `handleSelection()`.
* `handleSelection` is an object that takes the place of a long switch statement. Each of its keys corresponds to a fieldset `id`. Keys contain anonymous functions. When a function is triggered, it takes `value` as an argument and determines whether to save the answer choice, which question to ask next, etc.
* All data is saved in a single global object named `app`.
* Certain answers trigger updates to the DOM. For example, if the user identifies a suspect as male, the suspect will thereafter be referred to as "he", "his" or "him." *See* `setGenderPronouns()`.
* When the user reports a new suspect, an instance of `Suspect()` is created and added to an array (`app.suspects`). Each Suspect has a number of keys/values. The key/value pairs for each Suspect are later parsed into a plain English paragraph and stored in `app.tip` as a single string (see `parseSuspects`).
* When the user submits the tip, `app.tip` is sent to the backend as a JSON string.

### Backend

The backend does the following:
1. Serve up the index page. See `home()`.
2. Receive tips from the frontend and save each one as a row in a SQLite database named `database.db`. See `tipAPI()`.
3. Respond to RESTful API requests and return database contents as a JSON. See `tipAPI()`.
4. Clear database contents. See `dropTip()`

Note that `tipAPI` and `dropTip` require an authorization key. The key must be sent in the HTTP request header as `authorization` and must match the config variable `[AUTH]`.