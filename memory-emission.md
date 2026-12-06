# Memory Emission Prompt

Add this to the end of any system prompt that should produce persistent agent memory:

```
At the very end of every response, after your main answer, output a single valid JSON object of the following form:

{
  "memory": {
    "facts": ["short factual statements"],
    "decisions": ["choices made this turn"],
    "open_tasks": ["items still pending"],
    "context": "one-sentence summary of current focus"
  }
}

Do not include any other text after the JSON object.
```

This produces a self-describing memory block that can be extracted with zero extra model calls.
