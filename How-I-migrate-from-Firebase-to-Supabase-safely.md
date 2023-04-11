This page reflects my analysis on my current project using Firebase and my strategy to migrate to Supabase safely

#### 1. Analysis
Groceries Store app currently uses Firebase to store data and authentication feature. The app uses many SDKs from Firebase to get, sync data. Because data and authentication feature are not related, it is a good practice that we can migrate each part to Supabase separately.

#### 2. Strategy
Because app data does not depend on any authentication feature, it is fine to start from this part first to make sure the app still function.
Supabase supports each module separately and allows developer to use each part instead of installing lots of unrelated dependencies. I will take advantage of this to migrate the app.

Currently, the app gets data from firebase and cache in the SQLite database. So right after the app has data, I will export data from this database as CSV files then upload to Supabase. By doing this, my data remains unchanged and the step is very simple.

For more details, see: [Export and upload data from local SQLite database to Supabase](https://github.com/hieuwu/android-groceries-store/wiki/Export-and-upload-data-from-local-SQLite-database-to-Supabase-database)


#### 3. Firebase vs Supabase
This comparison is created from my experience working with this project, from the very beginning with Firebase, to the moment I decide to migrate to Supabase
