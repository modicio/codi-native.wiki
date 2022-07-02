## Example Project Domain Model

```json
{
  "model": [
    {
      "name": "#:NamedElement",
      "template": true,
      "childOf": [],
      "associations": [],
      "attributes": [
        ":Title:String:false"
      ]
    },
    {
      "name": "#:ProjectItem",
      "template": true,
      "childOf": [
        ":#:NamedElement"
      ],
      "associations": [
        ":partOf:Project:1"
      ],
      "attributes": []
    },
    {
      "name": "#:Project",
      "template": false,
      "childOf": [
        ":#:NamedElement"
      ],
      "associations": [
        ":hasPart:ProjectItem:*"
      ],
      "attributes": [
        ":Responsible:STRING:true",
        ":Deadline:DATETIME:false"
      ]
    },
    {
      "name": "#:Todo",
      "template": false,
      "childOf": [
        ":#:ProjectItem"
      ],
      "associations": [],
      "attributes": [
        ":Content:STRING:false",
        ":State:BOOLEAN:false"
      ]
    }
  ]
}
```

## Example Project Domain Model (simplified)

```json
{
  "model": [
    {
      "name": "#:Project",
      "template": false,
      "childOf": [],
      "associations": [
        ":hasPart:Todo:*"
      ],
      "attributes": [
        ":Title:String:false"
        ":Responsible:STRING:true",
        ":Deadline:DATETIME:false"
      ]
    },
    {
      "name": "#:Todo",
      "template": false,
      "childOf": [],
      "associations": [
        ":partOf:Project:1"
      ],
      "attributes": [
        ":Title:String:false"
        ":Content:STRING:false",
        ":State:BOOLEAN:false"
      ]
    }
  ]
}
```

## Example Project Domain Model + BaseModel

This model can be loaded as an inital setup. It contains Todos which are child of ProjectItems. ProjectItems can be associated to Projects in an 1 to n relation. **Note that the model expects a prepared BaseModel called NamedElement**. This is the inital model used by the codi-insights starter project.

```json
{
  "model": [
    {
      "name": "#:ProjectItem",
      "template": true,
      "childOf": [
        ":#:NamedElement"
      ],
      "associations": [
        ":partOf:Project:1"
      ],
      "attributes": []
    },
    {
      "name": "#:Project",
      "template": false,
      "childOf": [
        ":#:NamedElement"
      ],
      "associations": [
        ":hasPart:ProjectItem:*"
      ],
      "attributes": [
        ":Responsible:STRING:true",
        ":Deadline:DATETIME:false"
      ]
    },
    {
      "name": "#:Todo",
      "template": false,
      "childOf": [
        ":#:ProjectItem"
      ],
      "associations": [],
      "attributes": [
        ":Content:STRING:false",
        ":State:BOOLEAN:false"
      ]
    }
  ]
}
```