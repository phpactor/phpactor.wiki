Phpactor proposes to use a two-way RPC protocol in order to interact with the editor.

## Communication Channel

Requests are sent to Phpactor through `stdin`, and responses over `stdout`.

Example:

```bash
$ echo '[{"command": "hello:world", "arguments": {"name": "Daniel"}}]' | phpactor rpc 
{
    "invoke": "show_message",
    "arguments": {
        "message": "Hello Daniel!"
    }
}
```

Above we pass a JSON string to the Phpactor `rpc` command, which will redirect to the named command and return a JSON resonse.

The JSON response tells the editor to invoke (the imaginary) `show_message` procedure with the given parameters.

## Request and Response

The request **to** Phpactor looks like this:

```javascript
[
    {
        "command": "command:name",
        "arguments": {
            "param1": "<mixed parameter value"
            "param2": "..."
        },
        "options": {
        }
    }
]
```

Note that it is an _array_ of commands.

The response **from** phpactor looks like this:

```javascript
{
    "actions": [{
        "action": "<handler name>",
        "parameters": {
            "param1": "<mixed parameter value"
            "param2": "..."
        }
    }],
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

- **actions**: List of actions to perform in the editor.
    - **action**: Name of action to perform
    - **parameters**: Parameters for the handler.
- **modified_files**: List of files that were modified by Phpactor.
- **messages**: User messges with the following error levels `info`, `warning`, `error`

## Examples
 
### Action discovery

Discover what actions are available for a given context:

```bash
$ echo '[{"command": "offset:actions", "arguments": {"offset": 1234, "class": "/path/to/file.php"}}]' | phpactor rpc 
```

The member at 1234 is a class reference:

Response:


```javascript
{
    "action": "choose_command",
    "parameters": {
        "commands": {
            "offset:goto_definition": {
                "title": "Goto definition",
                "arguments": {
                    "offset": { "type": "hidden", "value": 1234 },
                    "class": { "type": "hidden", "value": "/path/to/file.php" }
                }
            },
            "offset:inflect": {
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

Above the editor will invoke its `choose_command` action, which will ask the user to select a command (e.g. `offset:goto definition`). The editor will then see if any of the `arguments` require input from the user before sending an RPC request to Phpactor as seen in the next section.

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
