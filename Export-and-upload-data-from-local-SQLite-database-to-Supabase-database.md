If you already have some data in your SQLite database and want to move them to Supabase database, you can export them in the format of CSV file and upload them to Supabase database

#### 1. Export database to CSV file with Android Studio.
In Android Studio, open App Inspection tab, select the process your app is running on.
<img width="720" alt="Database preview" src="https://user-images.githubusercontent.com/43868345/230641800-e29397ea-2f5f-454e-9f57-69c6004c49d7.png">

Select a table or entire database to export each table in CSV format

<img width="720" alt="Screen Shot 2023-04-06 at 23 04 26" src="https://user-images.githubusercontent.com/43868345/230641851-67f735ee-b408-4e2e-9a94-4c65b0c6a2ac.png">

#### 2. Upload CSV file to Supabase database

Drop the Inser button, select Import from CSV

<img width="720" alt="Screen Shot 2023-04-07 at 20 55 37" src="https://user-images.githubusercontent.com/43868345/230642235-56f5ada8-60b9-4764-8073-b1766dec1a2c.png">

Select your CSV file and see how the data is imported
> **Note**: If there is something wrong with the CSV regarding file format, columns are not matched, these information will be display below as error message or a warning

<img width="720" alt="Screen Shot 2023-04-07 at 20 55 55" src="https://user-images.githubusercontent.com/43868345/230642492-4e6b0cb3-ec8a-4e6c-a8f2-f06739eebe7f.png">


> **Note**: Instead of uploading anh CSV, you can also paste data from Google Sheet, Excel to import data
In case the CSV is in wrong format, you can open this CSV in Excel or Google Sheent, then copy data from the sheet and paste to Supabase dashboard