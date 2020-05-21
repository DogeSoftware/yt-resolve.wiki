**If you're confused about the `config.yml` file, this page will help you understand it.**

Here are explainations for the settings:

- `outputFile`: Changes where the YouTube URLs should be saved. `./(filename).txt`

- `queriesFile`: Changes where are the search query lists (things to search youtube for). `./(filename).txt`

- `songMode`: Song mode tries to filter out things like 1 hour versions of songs and music videos. If a song is detected containing one of those things in its title, the app will see if the next search result doesn't have those. `true` or `false` in doublequotes. **Work in progress, doesn't work currently.**

Remember to create the new files if you're changing the output/query files in `config.json`!