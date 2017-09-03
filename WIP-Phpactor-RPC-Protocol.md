Phpactor proposes to use a two-way RPC protocol in order to interact with the editor:

Requests are sent to Phpactor through `stdin`, and responses over `stdout`.

Example:

```
$ echo '{"handler": "hello.world", "parameters": {"name": "Daniel"}}' | phpactor rpc 
{
    "handler": "show_message",
    "parameters": {
        "message": "Hello Daniel!"
    }
}
```

## Request and Response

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

## Examples
 
### Action discovery

Discover what actions are available for a given context:

```
$ echo '{"handler": "offset.actions", "parameters": {"offset": 1234, "class": "/path/to/file.php"}}' | phpactor rpc 
```

The member at 1234 is a class reference:

Response:


```javascript
{
    "handler": "choice",
    "parameters": {
        "handler": {
            "type": "choice",
            "choices": {
                "offset.goto_definition": {},
                "offset.inflect": {},
            }
        },
        "handler_parameters": {
            "offset": { "type": "hidden", "value": 1234 },
            "class": { "type": "hidden", "value": "/path/to/file.php" }
        }
    }
}
```

### Goto definition

Request:

```
$ echo '{"handler": "offset.goto_definition", "parameters": {"offset": 1234, "class": "/path/to/file.php" }' | phpactor rpc
```

Response:

```javascript
{
    "handler": "goto_file",
    "parameters": {
        "path": "/path/to/file.php",
        "offset": 123
    }
}
```

### Inflect Class


```
$ echo '{"handler": "inflect.choices", "class": "Foobar" }' | phpactor rpc
```

```javascript
{
    "handler": "handler_choice",
    "parameters": {
        "fields": {
            "handler": {
                "type": "choice",
                "choices": {
                    "inflect.interface": {},
                    "inflect.phpunit_test_case": {},
                }
            },
            "handler_parameters": {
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
}
```

User chose `inflect_interface` and provided a class name:

```
$ echo '{"handler": "inflect.interface", "parameters": { "class": "Foobar", "target_class": "/path/to/Tests/FoobarTest"}}' | phpactor rpc
```

Response:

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
