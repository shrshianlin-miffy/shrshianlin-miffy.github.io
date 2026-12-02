# How to add Classroom Observation Analytics to shrshianlin-miffy.github.io

1. Go to https://github.com/shrshianlin-miffy/shrshianlin-miffy.github.io
2. Click **Add file → Upload files**.
3. Drag in the whole **observation-analytics** folder (it contains one file: index.html).
   The folder name matters: it becomes part of the web address.
4. Write a short message such as "Add observation analytics page" and click **Commit changes**.
5. Wait 1–2 minutes, then open:
   https://shrshianlin-miffy.github.io/observation-analytics/

## Link it from your portfolio home page
Open your home page index.html on GitHub (pencil icon to edit) and add a link where your projects are listed, for example:

    <a href="observation-analytics/">Classroom Observation Analytics</a>

## Notes
- The page is completely self-contained (no login, no Claude). It only loads Google Fonts.
- Data are fixed in the file; visitors can view but not change scores.
- ETA names appear as initials only and school names are hidden.
- To update the data later, replace observation-analytics/index.html with a new version.
