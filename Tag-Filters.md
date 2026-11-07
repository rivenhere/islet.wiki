**English** · [简体中文](标签筛选)

# Tag Filters

Every official site has category tags, such as `dev`, `video` or `shopping`. Use `tags:` in the search box to list sites by category.

## One tag

`tags:music` lists sites tagged `music`. Press **Enter** to open the first one, or pick another with ↓.

## AND: comma `,`

A comma means **all** the tags must match.

![tags:dev,download](images/tags-and.png)

`tags:dev,download` lists sites that are both `dev` **and** `download`: Python, Node.js, VS Code, Docker…

Writing the filter twice works the same: `tags:dev tags:download`.

## OR: pipe `|`

A pipe means **any** of the tags can match.

![tags:music|video](images/tags-or.png)

`tags:music|video` lists sites tagged `music` **or** `video`.

## Combining AND and OR

Pipes group first, then commas join the groups:

| Filter | Means |
|---|---|
| `tags:music\|video` | music **or** video |
| `tags:dev,download` | dev **and** download |
| `tags:code\|tool,dev` | (code **or** tool) **and** dev |
| `tags:ai\|translate,tool` | (ai **or** translate) **and** tool |

## With a keyword

Any other text in the box is a keyword, and it must match too:

![tags:ai|translate google](images/tags-keyword.png)

`tags:ai|translate google` lists sites tagged `ai` or `translate` whose name or description matches "google": Google Translate and Gemini.

`tags:` can go anywhere: `google tags:ai|translate` is the same.

## All tags

| Tag | Sites |
|---|---|
| `download` | 60 |
| `dev` | 33 |
| `shopping` | 31 |
| `ai` | 24 |
| `video` | 22 |
| `game` | 19 |
| `tool`, `chat`, `social`, `hardware` | 15 each |
| `reference` | 14 |
| `office` | 12 |
| `community` | 11 |
| `travel`, `work` | 9 each |
| `design` | 8 |
| `code`, `music` | 7 each |
| `learning` | 6 |
| `mail` | 5 |
| `browser`, `reading` | 4 each |
| `map`, `news` | 3 each |
| `translate`, `finance` | 2 each |

Tags aren't case-sensitive. Counts are for the current release and change as sites are added.
