## **Final Review and AI Usage**

I worked with AI to understand the codebase and fix bugs. 

First, I used AI to debug the search function when it returned duplicate songs. I asked why songs with multiple tags showed up multiple times. The AI explained that the outer join on the song tags table created extra rows in SQL. Since the model already loaded tags through a subquery relationship, the join was not needed. I checked models.py to verify that the relationship used subquery loading, which confirmed the AI was correct.

Second, I asked AI about the streak reset bug on Sundays. I showed it the update function in services/streak_service.py. The AI explained that weekday returns 6 on Sundays. This made the check today.weekday() != 6 evaluate to false, which reset the streak.

I had to correct the AI when fixing the playlist bug. The AI suggested modifying the database query. I checked the code and printed the database results, which showed that the query actually returned all five songs. I pointed out that the issue was actually the return statement slicing off the last item with [:-1]. The AI then agreed and helped me fix the slice.

</br>

## **Git Logs Screenshot**
![Screenshot 2026-07-05 at 9.06.27 PM](https://hackmd.io/_uploads/H1l7HGFdXMl.png)

</br>

## **Codebase Map**
Main files and what they do:
* [app.py](file:///Users/nataliechan/Desktop/codePath/ai210/ai201-project5-mixtape-starter/app.py): Sets up the Flask application, database, and registers routes.
* [models.py](file:///Users/nataliechan/Desktop/codePath/ai210/ai201-project5-mixtape-starter/models.py): Defines database models like User, Song, Playlist, and Notification.
* [routes/playlists.py](file:///Users/nataliechan/Desktop/codePath/ai210/ai201-project5-mixtape-starter/routes/playlists.py): Defines endpoints to create playlists, view them, and add songs.
* [routes/songs.py](file:///Users/nataliechan/Desktop/codePath/ai210/ai201-project5-mixtape-starter/routes/songs.py): Defines endpoints to search songs, rate them, and record listens.
* [routes/users.py](file:///Users/nataliechan/Desktop/codePath/ai210/ai201-project5-mixtape-starter/routes/users.py): Defines endpoints to register users and view profiles.
* [routes/feed.py](file:///Users/nataliechan/Desktop/codePath/ai210/ai201-project5-mixtape-starter/routes/feed.py): Defines endpoints to get activity feeds.
* [services/playlist_service.py](file:///Users/nataliechan/Desktop/codePath/ai210/ai201-project5-mixtape-starter/services/playlist_service.py): Manages playlist database actions and fetches song lists.
* [services/search_service.py](file:///Users/nataliechan/Desktop/codePath/ai210/ai201-project5-mixtape-starter/services/search_service.py): Queries songs in the database based on search text.
* [services/streak_service.py](file:///Users/nataliechan/Desktop/codePath/ai210/ai201-project5-mixtape-starter/services/streak_service.py): Tracks daily listens and updates consecutive day streaks.
* [services/notification_service.py](file:///Users/nataliechan/Desktop/codePath/ai210/ai201-project5-mixtape-starter/services/notification_service.py): Handles playlist additions and rates, and creates user notifications.

Data Flow for Playlist Additions and Notifications:
1. The user sends a POST request to add a song to a playlist.
2. Flask routes this to routes/playlists.py.
3. The route calls the notification service to add the song to the database and commit it.
4. The service checks if the user who added the song is different from the user who originally shared it.
5. If they are different, the service calls the notification service to create a notification record.
6. The notification service saves the notification message to the database.

</br>

## **Overarching Patterns**
1. Decoupled Blueprints: The route files are grouped and organized by functional domain (e.g., users, songs, playlists, feeds) and integrated into the Flask app factory.
2. Clear Error Boundaries: Services raise standard Python exceptions (like ValueError), which the route controllers catch and convert into structured JSON error responses.
3. Three-Tier Model/Service/Controller Design:
   * **Controllers (Routes)**: Exclusively handle the web boundary, parse requests, and format HTTP JSON responses.
   * **Services**: Handle core business logic, database transactions, and notification logic. They contain no web-related code.
   * **Models**: Define data structures, table schemas, and model relationships for the database.

</br>

## **Root Cause Analysis 1**
1. Issue number and title:
   * **Issue 1**: My listening streak keeps resetting

2. How you reproduced it: 
   * I ran the automated tests with pytest using the command `pytest tests/test_streaks.py` and saw that the test `test_streak_increments_on_sunday` failed. The test simulates a user listening on a Saturday and then listening again on Sunday. Instead of the streak incrementing to 2, the user's streak reset back to 1.

3. How you found the root cause:
   * I started by running the tests and saw the Sunday streak test fail. I opened tests/test_streaks.py to see how the streak update was called. I saw it used update_listening_streak from services/streak_service.py. I opened services/streak_service.py and found that function. I looked at how it calculated days since the last listen. I noticed the check combined the day difference check with a weekday check. I looked up how weekday works in Python and saw Sunday is 6. This meant Sundays would fail the check and reset the streak. I was sure this was the bug.

4. The root cause:
   * The code contained an extra condition `today.weekday() != 6` when checking if the user listened on the previous day. This checks if the current day is NOT Sunday. Because of this comparison, when a user listened on a Sunday after having listened on Saturday, the condition evaluated to False. This bypassed the increment logic, fell through to the `else` block, and reset the user's listening streak to 1.

5. Your fix and side-effect check:
   * **Fix**: I removed `and today.weekday() != 6` from the condition on line 73 of `services/streak_service.py`, leaving only `elif days_since_last == 1:`. This change allows the streak to increment on any day of the week as long as the user listened exactly one day prior.
   * **Side-Effect Check**: I checked that regular streak increments still work on other days. I also checked that the streak resets properly if a user skips a day, like from Monday to Wednesday. The test suite confirmed these cases still worked.

---

## **Root Cause Analysis 2**
1. Issue number and title:
   * **Issue 3**: The same song keeps showing up twice in search

2. How you reproduced it: 
   * I ran the search tests using `pytest tests/test_search.py` and noticed duplicate records being returned. Under relational databases and some ORM query executions, calling search on songs with multiple tags generates multiple rows for the same song because of the outer join on `song_tags`.

3. How you found the root cause:
   * I ran the search tests and saw duplicates in the results. I checked routes/songs.py to see what service was used for search. It called search_songs in services/search_service.py. I opened services/search_service.py and checked the query. It had an outer join on the song tags table. I wanted to see if tags were already loaded elsewhere, so I opened models.py. I found that the Song model loaded tags using a subquery relationship. The outer join in the search service was redundant and created duplicate rows in SQL. I was confident this was the cause.

4. The root cause:
   * The database query in `search_songs` joined the `Song` table with the `song_tags` association table using an outer join. Because a single song can be associated with multiple tags, this join creates a Cartesian product, causing the database to return one row for each tag associated with the song. When executing the query, this duplicate row generation leads to duplicate songs being loaded and returned in the search results.

5. Your fix and side-effect check:
   * **Fix**: I removed the redundant `.outerjoin(song_tags, Song.id == song_tags.c.song_id)` from the database query in `services/search_service.py`. This ensures the database query only selects from the `Song` table, returning each matching song exactly once.
   * **Side-Effect Check**: I verified that search results still return the correct tags. This confirmed that removing the outer join did not break tag loading, because the subquery relationship handled it. I also checked that search results were not empty.

---

## **Root Cause Analysis 3**
1. Issue number and title:
   * **Issue 5**: The last song in a playlist never shows up

2. How you reproduced it: 
   * I ran the automated tests with pytest using the command `pytest tests/test_playlists.py` and saw that `test_playlist_returns_all_songs` and `test_playlist_returns_songs_in_order` failed. Both tests were asserting on a list of 5 songs, but the service returned only 4 songs, missing the last song in the sequence ("Track 5").

3. How you found the root cause:
   * I ran the playlist tests and saw that playlists returned only four songs instead of five. I checked routes/playlists.py to find the endpoint. It called get_playlist_songs in services/playlist_service.py. I opened services/playlist_service.py and looked at the query. To see if the database returned the correct number of songs, I printed the list length right after the query. It printed five. I then looked at the return statement and saw it returned a slice excluding the last element. I was sure this slice was the root cause.

4. The root cause:
   * The database query correctly fetches all the songs associated with a playlist in ascending order by their position. However, the return statement in `get_playlist_songs` contains a list slice `songs[:-1]`. This python slice drops the last element of the list, preventing the last song of any playlist from being returned to the user.

5. Your fix and side-effect check:
   * **Fix**: I removed the `[:-1]` slice from the return statement on line 66 of `services/playlist_service.py` so that it returns the full list of queried songs `return [song.to_dict() for song in songs]`.
   * **Side-Effect Check**: I checked that requesting an empty playlist still returned an empty list without throwing errors. I also checked that songs were still returned in the correct order. These checks confirmed the playlist retrieval worked as expected.
