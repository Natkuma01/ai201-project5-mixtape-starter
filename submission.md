## **Final Review and AI Usage**

For this project, I used AI tools as a collaborative partner. I started by having the AI explain the overall project structure and data flow. As I worked through the codebase, when I hit a line of code or a specific function I didn't understand the purpose, I'd highlight it and ask the AI to break down exactly what it was doing and why. In this project, the AI never gave me flat-out wrong answers or sent me down a bad path. In most situations, I didn't just take its suggestions at face value. Whenever I asked it for debugging help, I made sure to ask follow-up questions to double-check that the fix wouldn't break other parts of the project, that it followed professional software engineering standards, and that it didn't introduce any security risks. Ultimately, I treated the AI like a coding partner to bounce ideas off of, making sure I stayed in control of the final code.

</br>

## **Git Logs Screebshot**
![Screenshot 2026-07-05 at 9.06.27 PM](https://hackmd.io/_uploads/H1l7HGFdXMl.png)

</br>

## **Codebase Map**
Main files: 
* Routing - Receive web requests from users, read the sent parameters, call services to do the work, and return JSON responses.
* Services - Execute the main logic rules of the app, separate from web requests.
* Models - Defines what information is stored in the database.

Data Flow:
1.  The client sends a `POST` request to `/playlists/<playlist_id>/songs` with JSON containing `song_id` and the adder's user ID 
1.  Flask forwards the request to `add_song` in 
`routes/playlists.py`
1. In the `add_to_playlist`, queries database records for the song, rater/adder, and playlist. If the song is not already in the playlist, it appends the song to the playlist and commits the transaction using `db.session.commit()`.
2. Checks if the song's original sharer is different from the user adding the song 
3. If they are different, it calls `create_notification` to notify the original sharer.
4. The `create_notification` in 
`services/notification_service.py` creates a new `Notification` model instance containing the target user ID (the sharer), the notification type and a message text, and then adds the record to the database session, commits the transaction.

</br>

## **Overarching Patterns**
1. Decoupled Blueprints: The route files are grouped and organized by functional domain (e.g., users, songs, playlists, feeds) and integrated into the Flask app factory.
1. Clear Error Boundaries: Services raise standard Python exceptions (like ValueError), which the route controllers catch and convert into structured JSON error responses
1. Three-Tier: Model/Service/Controller Design - Routes act as a controllers, Exclusively handle the web boundary. Services acts as the business logic, Handle logic rules, database saves, and notification logic. They contain no web-related code. Models acts as the data structure, model relationships and formats for the database tables.

</br>

## **Root Cause Analysis 1**
1. Issue number and title
Issue 1: My listening streak keeps resetting

2. How you reproduced it: 
I ran the automated tests with pytest using the command `pytest tests/test_streaks.py` and saw that 
the test `test_streak_increments_on_sunday` failed. The test simulates a user listening on a Saturday 
and then listening again on Sunday. Instead of the streak incrementing to 2, the user's streak reset 
back to 1.

3. How you found the root cause:
I opened the file `services/streak_service.py` to inspect the listening streak update logic. 
I navigated to the `update_listening_streak` function, which determines whether to increment, 
maintain, or reset the streak. I examined the `elif` branch at line 73, which had the check 
`elif days_since_last == 1 and today.weekday() != 6:`. Since `today.weekday()` returns 6 on Sundays, 
this condition evaluates to False on Sundays. This immediately confirmed the specific root cause because 
the condition explicitly excludes Sundays from streak increments.

4. The root cause:
The code contained an extra condition `today.weekday() != 6` when checking if the user listened on the 
previous day. This checks if the current day is NOT Sunday. Because of this comparison, when a user listened 
on a Sunday after having listened on Saturday, the condition evaluated to False. This bypassed the increment 
logic, fell through to the `else` block, and reset the user's listening streak to 1.

5. Your fix and side-effect check:
I removed `and today.weekday() != 6` from the condition on line 73 of `services/streak_service.py`, 
leaving only `elif days_since_last == 1:`. This change allows the streak to increment on any day of the 
week as long as the user listened exactly one day prior. I verified that this fixed the issue by running 
the streak tests again, and they all passed successfully. I also ran all other tests to ensure no unrelated 
functionality was broken.



---

## **Root Cause Analysis 2**
1. Issue number and title
Issue 3: The same song keeps showing up twice in search

2. How you reproduced it: 
I ran the search tests using `pytest tests/test_search.py` and examined the search results structure. 
I also inspected the SQL query generated when a user performs a search. Under relational databases 
and some ORM query executions, calling search on songs with multiple tags generates multiple rows 
for the same song because of the outer join on `song_tags`.

3. How you found the root cause:
I opened the file `services/search_service.py` and navigated to the `search_songs` function. 
I saw the database query at line 25. The query included `.outerjoin(song_tags, Song.id == song_tags.c.song_id)`. 
However, the filter condition only checks song titles and artist names, and the tags are already loaded using 
a separate subquery as specified by the relationship in `models.py`. This outer join was completely unused 
and redundant, which made me confident it was the specific cause of the SQL-level duplication.

4. The root cause:
The database query in `search_songs` joined the `Song` table with the `song_tags` association table using 
an outer join. Because a single song can be associated with multiple tags, this join creates a Cartesian
product, causing the database to return one row for each tag associated with the song. When executing the 
query, this duplicate row generation leads to duplicate songs being loaded and returned in the search results.

5. Your fix and side-effect check:
I removed the redundant `.outerjoin(song_tags, Song.id == song_tags.c.song_id)` from the database query 
in `services/search_service.py`. This ensures the database query only selects from the `Song` table, returning 
each matching song exactly once. I ran the search tests again, and they all passed. I also checked that the 
search results still successfully include the tags (which are loaded via the model's subquery relationship) 
and that no other search features were broken.



---

## **Root Cause Analysis 3**
1. Issue number and title
Issue 5: The last song in a playlist never shows up

2. How you reproduced it: 
I ran the automated tests with pytest using the command `pytest tests/test_playlists.py` and saw 
that `test_playlist_returns_all_songs` and `test_playlist_returns_songs_in_order` failed. Both tests 
were asserting on a list of 5 songs, but the service returned only 4 songs, missing the last 
song in the sequence ("Track 5").

3. How you found the root cause:
I opened the file `services/playlist_service.py` to examine the playlist retrieval logic. I navigated 
to the function `get_playlist_songs`. At line 66, I found the return statement `return [song.to_dict() 
for song in songs[:-1]]`. Slicing the list using `[:-1]` always excludes the last element in Python. 
This immediately made me confident I found the specific cause because it explicitly trims the last song 
from the playlist results.

4. The root cause:
The database query correctly fetches all the songs associated with a playlist in ascending order by their 
position. However, the return statement in `get_playlist_songs` contains a list slice `songs[:-1]`. This 
python slice drops the last element of the list, preventing the last song of any playlist from being 
returned to the user.

5. Your fix and side-effect check:
I removed the `[:-1]` slice from the return statement on line 66 of `services/playlist_service.py` so that 
it returns the full list of queried songs `return [song.to_dict() for song in songs]`. I verified this 
fix by running the playlist tests again, and they all passed. I also verified that other playlist functionalities 
in the codebase were not affected by this change.
