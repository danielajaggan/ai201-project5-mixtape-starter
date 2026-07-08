# Codebase Map: Mixtape
## AI Usage
 - I used Gemini to assist with the inital setup as well as summarizing the the instructions given in each milestone making the concept simpler and allowing it to wxplain to me the steps that i needed to take. When given 'seed_data.py' and it failed i asked the ai tool to explain what exactly was causing it to have an error and it responded with the fact that my environment was not active. I shared the services file with gemini. It pointed out the problems that was wrong witgh the code, and stated that the last song in the playlist was getting cut off. Additionally, the ai explained that 'distinct()'was causing double search results and the missing notifiction line for song ratings.

## 1. Architectural Layers & Responsibilities

The Mixtape codebase is structured using a strict **Separation of Concerns (SoC)** architectural pattern divided into three core layers:

### Presentation Layer (`routes/`)
* **Responsibility**: Manages HTTP entry points, parses incoming request bodies/parameters, validates basic route variables, and serializes output dictionaries into standard JSON responses.
* **Key Components**:
  * `routes/songs.py`: Directs endpoints for sharing songs, rating songs, and querying music search engines.
  * `routes/playlists.py`: Controls routes for creating playlists, adding collaborative components, and fetching playlist entries.
  * `routes/users.py`: Manages endpoints for user profiles, listening streaks, and custom in-app notifications.
  * `routes/feed.py`: Coordinates real-time active social updates and temporal context ("Listening Now") feeds.

### Business Logic Layer (`services/`)
* **Responsibility**: Houses all functional logic, domain calculations, sorting matrices, state tracking conditions, and context filters. It receives primitives from the routes layer and updates database state via the data layer.
* **Key Components**:
  * `streak_service.py`: Computes rolling listening records, timezone boundaries, and streak resets.
  * `feed_service.py`: Manages state and calculations to aggregate friend activities.
  * `search_service.py`: Queries database song tables using matching terms and criteria filters.
  * `notification_service.py`: Orchestrates automated lifecycle events and context-driven notifications.
  * `playlist_service.py`: Implements order management and data formatting for user playlist objects.

### Data Access Layer (`models.py` & `app.py`)
* **Responsibility**: Maps object relationships to relational storage schemas using SQLAlchemy models, initializes database contexts, tracks indexes, and enforces relational integrity.
* **Key Components**:
  * `User`: Stores identifiers, profile details, rolling streak integers, and handles implicit user relationship tracking.
  * `Song`: Stores media metadata and contains primary foreign keys linking to the original platform sharer.
  * `Playlist`: Groups collections of items and tracks collaborative access flags.
  * `playlist_entries` (Association Table): A explicit intermediate join table tracking `position` and attribution data (`added_by`, `added_at`) to ensure playlists respect ordering constraints.
  * `Rating`, `ListeningEvent`, `Notification`, `Tag`: Maintain analytical events, distinct social notifications, uniqueness constraints, and metadata categories.

---

## 2. Feature Data Flow Traces


### Trace A: Rating a Shared Song
When a client application submits an HTTP POST request to the `/songs/<song_id>/rate` endpoint, the execution flow starts in the presentation layer within `routes/songs.py`. The route handler intercepts the incoming connection, parses the URL parameters to isolate the target song ID, and extracts the payload containing the user ID and rating score from the JSON request body. Once these parameters are captured, the route hands control off to the business logic layer by calling the song rating function located in `services/notification_service.py`. This service method queries the database via the SQLAlchemy ORM layer to retrieve the specific song record. It checks the song metadata to discover who originally shared it (`song.shared_by`), generates a new database record inside the `Rating` model containing the scoring parameters, and instantiates a new tracking record inside the `Notification` table addressed directly to the song's original creator. Finally, the data layer enforces uniqueness constraints on the database transaction before committing the changes, returning a successful confirmation back up to the route layer to be sent back as an API response.

### Trace B: Fetching Playlist Songs

When a user views a playlist, the client application issues an HTTP GET request to the `/playlists/<id>/songs` endpoint, which is captured by the route handler in `routes/playlists.py`. The controller inspects the request context, extracts the unique playlist ID string from the URL path, and instantly forwards it to the business logic engine by calling `playlist_service.get_playlist_songs()`. Inside `services/playlist_service.py`, the system initiates a relational query to locate the corresponding parent record in the `Playlist` database table. Instead of using a basic array dump, the service references the explicit intermediate association table (`playlist_entries`) to pull down all associated track references. It iterates through these relational links, sorting each track record sequentially based on its assigned `position` metadata. After organizing the music records into their proper order, the service serializes the objects into standard Python dictionaries and returns the collection to the presentation layer, where the route packages the final data array into a JSON payload and returns an HTTP 200 Success response to the caller.

## 3. Structural Design Patterns

* **Controller-Service Delegation**: Routes avoid writing complex logic or running direct database queries. Every route acts as an explicit controller that parses input parameters and instantly hands execution down to a dedicated service file.
* **Explicit Join Tables with Metadata Fields**: Instead of a generic `db.relationship` many-to-many shorthand mapping, components like playlists use an explicit association table (`playlist_entries`). This layout allows the database to attach custom attributes (like track `position`) directly to the relational link.
* **Centralized Application Factory**: `app.py` isolates context creation inside `create_app()`. This prevents circular dependency paths, allows isolated configuration injection during automated text fixtures, and avoids multiple definitions of the global `db` controller.

## Screenshot 
![Step 1](Screenshot (272).png)
![Step 2](Screenshot (273).png)
![Step 3](Screenshot (274).png)
![Step 4](Screenshot (275).png)
