<%* let tag = await tp.system.prompt("Insert Index");%>
#<%tag%>
```base
formulas:
  Time Last Modified: 'file.mtime.format("YYYY-MM-DD : HH:mm:ss")'
  Time Created: 'file.ctime.format("YYYY-MM-DD : HH:mm:ss")'
properties:
  file.name:
    displayName: File Name
  note.tags:
    displayName: Tags
  formula.Time Created:
    displayName: Time Created
views:
  - type: table
    name: Table
    filters:
      and:
        - file.hasTag("<%tag%>")
    order:
      - file.name
      - tags
      - formula.Time Created
      - formula.Time Last Modified
    sort:
      - property: file.name
        direction: ASC
    columnSize:
      file.name: 260
      note.tags: 380
      formula.Time Created: 220
      formula.Time Last Modified: 220

```
