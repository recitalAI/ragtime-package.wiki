# Export results

> **NOTE**:
> Detailed information about variables in this document writed in environment style (uppercase + underscore) in [configuration](configuration.md)

Since JSON format is not the most convenient format to evaluate our result, `ragetime` provide a way to export it in html or spreadsheet

```python
from ragtime import expe
expe.export_to_html(...)
expe.export_to_spreadsheet(...)
```
All available export function have some parameters in common:
- The `json_path` is the generated result commonly found under the directory `FOLDER_ANSWER`.
- The `template_path` allows you to customize the output. Each function is set with a default template. Since each template is duplicated in each project folder, you can modify it or even create new ones and then provide the path to the new template
- You will find the exported files under the directory `QUESTIONS_FOLDER_NAME`.

## HTML
The default HTML export allow to see, per question, the answers per LLM, as well as the Facts and Chunks.

The HTML export is done with:
``` python
expe.export_to_html(
    json_path:Path,
    template_path:Path = DEFAULT_HTML_TEMPLATE
    render_params:dict[str,bool] = DEFAULT_HTML_RENDERING,
)
```

### Customization
- The templating system is based on [jinja](https://jinja.palletsprojects.com/en/3.1.x/).
- You can also select the parts to be exported in the HTML file, by changing `render_params` in the `export_to_html` call.
```python
DEFAULT_HTML_RENDERING = {
    "show_answers": True,
    "show_chunks": True, 
    "show_facts": True, 
    "show_evals": True
    }
```

## Spreadsheet
The spreadsheet export allows you to annotate the answers and also to have graphs on the performance of each LLM.

The spreadsheet export is done with:
```python
expe.export_to_spreadsheet(
    json_path:Path,
    template_path:Path=DEFAULT_SPREADSHEET_TEMPLATE,
    header_size:int=DEFAULT_HEADER_SIZE,
    sheet_name:str = DEFAULT_WORKSHEET
)
```
### Customization
If you want to add other fields in your export, you can go to `FOLDER_SST_TEMPLATES` and edit `MCS.xlsx`.
The format is pretty simple since you just have to mention the name of the field in Python to have it included in the spreadsheet export.
You can also look at the other template files to see how it works.

The export is made for each `QA` object in the `Expe`. You can then use the Python syntax to mention the field you are interested in within the `QA` object:
- a simple field, like `question.text`
- a list, like `answers[i].text` - always use `i` for the index - in this case every elements are added in line
- the question number, using the special token `#`

If you want to add a value in the header output, not dependant  on the current `QA`, you can specify it on the 4th row of the template file. For instance if you want the output the date of the first answer to be added in `B1`, go to `B4` in the template file and enter `answers[0].llm_answer.timestamp`

### Default template
- In the `Expe` tab, you can see the results for each LLM, for each question.
- The `Stats` tab shows a graph with the average duration and cost per LLM.
- The `Eval` tab give you the different answers per LLM.
- Finally `Params` contains the location of the different columns. Modify it only if you change the location of the columns.
> **NOTE**: You might encounter some `na` value. This is cause by the inability of the LLMs to comply correctly with the instruction in the prompt. You can have a look at each answer for each question in the `Expe` tab of the spreadsheet.
