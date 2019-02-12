# Forms

## Format
A form (for a step) is a sequence of pages and of questions, shared to the frontend as a `json` file.

```
[
  {
    'pageLabel': 'First step',
    'questions': [ 
      {
        'questionLabel': 'Your email',
        'questionType': <enum ?>
      },
    ]
  },
  {

  }
]
```