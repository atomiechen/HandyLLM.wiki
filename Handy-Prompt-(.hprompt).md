## Overview

**Handy prompt** files, or `.hprompt` files, are self-containing LLM request files in mark-up format.

Here is a minimal example:
```hprompt
---
# frontmatter data
model: gpt-3.5-turbo
temperature: 0.5
meta:
  credential_path: .env
  var_map_path: substitute.txt
  output_path: out/%Y-%m-%d/result.%H-%M-%S.hprompt
---

$system$
You are a helpful assistant.

$user$
Your current context: 
%context%

Please follow my instructions:
%instructions%
```

Key features:

- Frontmatter:
  - Specify request arguments
  - Specify output path and other runtime configurations
- Body:
  - Construct chat messages with `$system$`, `$user$` and `$assistant$`


## Conventions

All relative paths in `meta` field are resolved relative to the hprompt file directory.