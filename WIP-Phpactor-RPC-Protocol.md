Phpactor proposes to use a two-way RPC protocol in order to interact with the editor:

## Request

The request **to** Phpactor looks like this:

```javascript
{
    "handler": "<handler name>",
    "parameters": {
        "param1": "<mixed parameter value"
        "param2": "..."
    },
}
```

The response **from** Phpactor is similar but has extra fields:

```javascript
{
    "handler": "<handler name>",
    "parameters": {
        "param1": "<mixed parameter value"
        "param2": "..."
    },
    "modified_files": [],
    "messages": [
        {
            "message": "Foobar",
            "type": "info"
        }
    ]
        
}
```

The fields are definied as follows:

- **handler**: Name of the entity which will process the request processor.
- **parameters**: Parameters for the handler.
- **modified_files**: List of files that were modified by Phpactor.
- **messages**: User messges with the following error levels `info`, `warning`, `error`

Requests are _sent_ to Phpactor over `stdin`, and responses over `stdout`.

## Examples
 
### Action discovery

Discover what actions are available for a given context.

```
$ echo '{"handler": "offset.actions", "parameters": {"offset": 1234, "class": "/path/to/file.php"}}' | phpactor rpc 
```

### Goto definition

```
$ echo '{"handler": "offset.actions", "parameters": {"offset": 1234, "class": "/path/to/file.php"}}' | phpactor rpc 
```

The member at 1234 is a class reference:

```javascript
{
    "handler": "choice",
    "parameters": {
        "action": {
            "type": "choice",
            "choices": {
                "goto_definition": {},
                "context_inflect": {},
            }
        }
        "offset": { "type": "hidden", "value": 1234 },
        "class": { "type": "hidden", "value": "/path/to/file.php" }
    }
}
```

```
$ echo '{"action": "offset.goto_definition"}' | phpactor rpc
```

```javascript
{
    "handler": "goto_file",
    "parameters": {
        "path": "/path/to/file.php",
        "offset": 123
    }
}
```

### Inflect


```
$ echo '{"action": "inflect.choices", "class": "Foobar" }' | phpactor rpc
```

```javascript
{
    "handler": "rpc_get_arguments",
    "parameters": {
        "fields": {
            "action": {
                "type": "choice",
                "choices": {
                    "inflect.interface": {},
                    "inflect.phpunit_test_case": {},
                }
            },
            "class": {
                "type": "hidden",
                "value": "Foobar"
            },
            "target_class": {
                "type": "class"
            }
        }
    }
}
```

```
$ echo '{"action": "inflect.interface", "class": "Foobar", "target_class": "/path/to/Tests/FoobarTest"}' | phpactor rpc
```

```javascript
{
    "handler": "goto_file",
    "parameters": {
        "path": "/path/to/new.php",
    },
    "modified_files": [
        "/path/to/new.php"
        "/path/to/original.php"
    ]
}
```
