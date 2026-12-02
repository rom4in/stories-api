# stories-api

Mock backend for the [Stories](https://github.com/rom4in/Stories) iOS app. The JSON in this repo is served as-is by GitHub and fetched by the app at launch.

## Endpoints

| Path | Description |
|---|---|
| `v1/stories.json` | Users and their stories |

Base URL:

```
https://raw.githubusercontent.com/rom4in/stories-api/main/
```

## Notes

- GitHub's CDN caches raw files for about 5 minutes (`Cache-Control: max-age=300`), so an edit can take up to 5 minutes to reach the app.
- The response `Content-Type` is `text/plain`; the app decodes the body regardless.
- Breaking schema changes go under a new version folder (`v2/`) so older app builds keep working.
