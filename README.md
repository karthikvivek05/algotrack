# AlgoTrack

[Open AlgoTrack](https://karthikvivek05.github.io/algotrack/) to track the 250 problems on the NeetCode roadmap across 18 topics.

- Filter problems by topic, difficulty, and status. Bookmark questions for later.
- Keep notes for individual problems and a separate searchable notebook for each topic.
- Mark a problem solved to schedule a review. The default gaps are 3, 7, 14, 30, and 60 days from the previous session. Adjust them in Settings.
- Download a calendar event for the next review to get a reminder outside the app.

## Moving your progress

Progress and notes are stored in browser local storage. Each device, browser profile, and origin has its own copy. To move from localhost, open **Backup and restore** on the old site, choose **Export backup**, then use **Restore backup** on the new site. Restoring replaces the destination's current data. Keep your backup private.

## Run locally

From the project directory, run the following command with Python 3 installed.

```sh
python3 -m http.server 8174 --bind 127.0.0.1 --directory docs
```

Open [localhost:8174](http://localhost:8174/). No build or server-side database is required. GitHub Pages publishes the `docs` folder on `main`.
