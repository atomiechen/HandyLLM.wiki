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

## Frontmatter

### Request arguments

The root keywords of the frontmatter are request arguments that will be passed to `chat` api or `completions` api.

### `meta` field

`meta` field of the frontmatter is parsed into the following python dataclass instance:

```python
class RunConfig:
    # record request arguments
    record_request: Optional[RecordRequestMode] = None  # default: RecordRequestMode.BLACKLIST
    record_blacklist: Optional[list[str]] = None  # default: DEFAULT_BLACKLIST
    record_whitelist: Optional[list[str]] = None
    # variable map
    var_map: Optional[dict[str, str]] = None
    # variable map file path
    var_map_path: Optional[PathType] = None
    # output the result to a file or a file descriptor
    output_path: Optional[PathType] = None
    output_fd: Optional[io.IOBase] = None
    # output the evaluated prompt to a file or a file descriptor
    output_evaled_prompt_path: Optional[PathType] = None
    output_evaled_prompt_fd: Optional[io.IOBase] = None
    # credential file path
    credential_path: Optional[PathType] = None
    # credential type: env, json, yaml
    # if env, load environment variables from the credential file
    # if json or yaml, load the content of the file as request arguments
    credential_type: Optional[str] = None  # default: guess from the file extension
    
    # verbose output to stderr
    verbose: Optional[bool] = None  # default: False
```

All relative paths in `meta` field are resolved relative to the hprompt file directory.