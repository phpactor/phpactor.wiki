Phpactor proposes to use a two-way RPC protocol in order to interact with the editor:

## Communication Channel

Requests are sent to Phpactor through `stdin`, and responses over `stdout`.

Example:

```bash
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

```bash
$ echo '{"handler": "offset.actions", "parameters": {"offset": 1234, "class": "/path/to/file.php"}}' | phpactor rpc 
```

The member at 1234 is a class reference:

Response:


```javascript
{
    "handler": "handler_choice",
    "parameters": {
        "choices": {
            "offset.goto_definition": {
                "title": "Goto definition",
                "arguments": {
                    "offset": { "type": "hidden", "value": 1234 },
                    "class": { "type": "hidden", "value": "/path/to/file.php" }
                }
            },
            "offset.inflect": {
                "title": "Inflect class",
                "arguments": {
                    "offset": { "type": "hidden", "value": 1234 },
                    "class": { "type": "hidden", "value": "/path/to/file.php" }
                }
            }
        }
    }
}
```

Above the editor will invoke its `handler_choice` handler, which will ask the user to select a handler (e.g. `goto definition`). The editor will then see if any of the `arguments` require input from the user before sending an RPC request to Phpactor as seen in the next section.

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

Above we see a simpler response. The editor will call its `goto_file` handler with the given parameters and the job is done.

### Inflect Class


```bash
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
                    "inflect.interface": {
                        "name": "Inflect interface from class",
                        "arguments": {
                            "class": {
                                "type": "hidden",
                                "value": "Foobar"
                            },
                            "target_class": {
                                "type": "class",
                                "default": "Foobar"
                            }
                        }
                    }
                    "inflect.phpunit_test_case": {
                        "name": "Inflect PHPUnit Test Case from class",
                        "arguments": {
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
        }
    }
}
```

The `handler_choice` handler is now passed a slightly more complicated argument. If the user selects `Inflect interface from class` then they will be prompted for a `target_class`. As an example an imaginary `class` prompter from the editor.

```bash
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
        "/path/to/original.php"
    ]
}
```

The editor will use the `goto_file` handler to load the file (according to the `path` parameter) and reload the `original.php` file (which we can imagine was modified to have a new `implements` clause.
