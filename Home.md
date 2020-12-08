
Usage
=====

1) Update the gitbook

```
npm install

#Update the database incrementally. The MESSAGE_HTML is a HTML file created by TG export
./scripts/inc-update-database.js MESSAGE_HTML database 

# Update gitbook
./scripts/convert-to-markdown.js database gitbook 

# Update Gitbook summary page
 ./scripts/gen-summary.js gitbook

# Commit and push
```