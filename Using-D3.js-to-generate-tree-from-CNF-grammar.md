CNF syntax: 
```
S(NP(nam) VP(VB(học) NP(bài)))
```

D3.js syntax:
```
[
  {
    "name": "Top Level",
    "parent": "null",
    "children": [
      {
        "name": "Level 2: A",
        "parent": "Top Level",
        "children": [
          {
            "name": "Son of A",
            "parent": "Level 2: A"
          },
          {
            "name": "Daughter of A",
            "parent": "Level 2: A"
          }
        ]
      },
      {
        "name": "Level 2: B",
        "parent": "Top Level"
      }
    ]
  }
]
```

```
[{
	"name": "S",
	"children": [{
			"name": "NP",
			"children": [{
				"name": "nam"
			}]
		},
		{
			"name": "VP",
			"children": [{
				"name": "VB",
				"children": [{"name": "học"}]
			}, {
				"name": "NP",
				"children": [{"name": "bài"}]
			}]
		}
	]
}]
```
http://bl.ocks.org/d3noob/8323795