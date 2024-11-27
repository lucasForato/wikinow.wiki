# Specific syntax

## Variables
We all know that markdown does not have variables, and sometimes this makes our lives harder when we need to repeat specific words throughout our documentation. Wikinow makes this easier by enabling you to create variables in your markdown code by including them in the metadata of your markdown file, like so:

```markdown
---
hello: world
---
$var(hello) -- this will be interpreted as if you wrote  "world" there
```

You can use this to simplify your life by writing difficult things that will be necessary during your documentation.

