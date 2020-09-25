# Notion

## Avantages

## Inconvénients

## Tips

### token_v2

Comment récupérer le string token_v2 ?
- se connecter à notion.so
- une fois connecté, regarder les cookies du site > www.notion.so > Cookies > token_v2 > Content

### Unofficial Python API

- [repo](https://github.com/jamalex/notion-py)
- needs the token_v2
- [api/utilities_notion.py](https://github.com/raphodn/know-your-planet/blob/master/api/utilities_notion.py)

#### Remove artefact tags

```
tag_to_delete = 'test'

notion_questions_table = utilities_notion.get_questions_table()
notion_questions_rows_filtered = notion_questions_table.collection.get_rows(search=tag_to_delete)
# optional : sort by id
notion_questions_list = sorted(notion_questions_list, key=lambda question: question.get_property("id") or 0)

for row in notion_questions_rows_filtered:
    if tag_to_delete in row.get_property("tags"):
        row.tags = row.tags.remove(tag_to_delete)
```
