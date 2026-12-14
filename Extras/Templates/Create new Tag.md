<%* let tag = await tp.system.prompt("Insert Tag:");%>
<%* let index = await tp.system.prompt("Index for this Tag:");%>
Tag: #<%tag%> 
Index: [[#<%index%>]]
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
        - '!file.hasProperty("kanban_order")'
    order:
      - file.name
      - tags
      - formula.Time Created
      - formula.Time Last Modified
    sort:
      - property: file.folder
        direction: ASC
      - property: file.name
        direction: ASC
    columnSize:
      file.name: 260
      note.tags: 380
      formula.Time Created: 220
      formula.Time Last Modified: 220

```
