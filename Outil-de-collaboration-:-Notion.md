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
    print(row.get_property("id"), row.get_property("tags"))
    if tag_to_delete in row.get_property("tags"):
        row.tags = row.tags.remove(tag_to_delete)
```

#### Manage markdown links

Notion returns links in markdown format : 
- fields : `answer_explanation` and `answer_extra_info`
- example : `- Pour le Samalas, [http://www.ipgp.fr/fr/eruption-volcan-samalas-1257](http://www.ipgp.fr/fr/eruption-volcan-samalas-1257)`

##### Option 1 (old)

```
import markdown
from bs4 import BeautifulSoup

notion_questions_table = utilities_notion.get_questions_table()
notion_questions_rows_filtered = notion_questions_table.collection.get_rows(search="filter")

input = notion_questions_rows_filtered[0].get_property("answer_explanation")

if "http" in input:
    html = markdown.markdown(input)
    soup = BeautifulSoup(html, "html.parser")
    input_cleaned = soup.get_text()
```

But there are side effects, like removing list formatting

##### Option 2

- https://stackoverflow.com/a/32382747
- https://stackoverflow.com/a/53980235 (doesn't work when multiple links)

```
notion_questions_table = utilities_notion.get_questions_table()
notion_questions_rows_filtered = notion_questions_table.collection.get_rows(search="filter")

input = notion_questions_rows_filtered[0].get_property("answer_explanation")
input_cleaned = re.sub(r"\[(.+)\]\(.+\)", r"\1", input)
```
