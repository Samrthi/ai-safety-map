# AI safety map

https://samrthi.github.io/ai-safety-map/

`index.html` is the page. GitHub Pages builds it from the data.

One JSON file per record. The file name without `.json` is the record's ID.

| Folder | One record is | Format |
| --- | --- | --- |
| `data/entries` | One thing in the field | `schemas/entry.schema.json` |
| `data/questions` | Something you should be able to respond to | `schemas/question.schema.json` |
| `data/resources` | Something to read, watch or listen to | `schemas/resource.schema.json` |
| `data/lists` | A collection: a course, a textbook or a reading list | `schemas/list.schema.json` |
| `data/people-and-orgs` | A person or an organisation: name and type | `schemas/person-or-org.schema.json` |

## Private part

Personal data lives in a second, private repo. A private record has the same folder name and the same ID as the public record it belongs to. Its formats are here too:

| Folder | One record is | Format |
| --- | --- | --- |
| `data/entries` | Your ticks on an entry's To know items | `schemas/entry-private.schema.json` |
| `data/questions` | Your tick on a question | `schemas/question-private.schema.json` |
| `data/resources` | The day you read it | `schemas/resource-private.schema.json` |
| `data/people-and-orgs` | The rest of a person or organisation: picture, works on, about, sources | `schemas/person-or-org-private.schema.json` |
| `data/thoughts` | One of your rough thoughts (private only) | `schemas/thought.schema.json` |
