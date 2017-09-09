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

## Editor Commands

Editor commands are commands which need to be implemented in the editor (e.g. VIM, Emacs, Sublime, etc) plugin.

### choose_command

Receives a list of (configured) command definitions and asks the user which command to execute.

**Arguments**:

- **commands**: Array of command definitions:

Command definitions are defined follows:

```php
[
    'title' => 'Hello World',
    'name' => 'offset:goto_definition', # Phpactor command name
    'arguments' => [], # list of arguments to the command
    'options' => [], # list of options to the the command
]
```

**Options**:

- *None*

**Response**

Should return an RPC response in JSON based on the selected command:


```javascript
{
    "command": "offset:goto_definition",
    "arguments": {
        "path": "/path/to/new.php",
    }
}

**Request Example**:

```javascript
{
    "action": "choose_command",
    "arguments": {
        "commands": {
            {
                "name": "offset:definition",
                "title": "Goto definition",
                "arguments": {
                    "offset": { "type": "hidden", "value": 1234 },
                    "class": { "type": "hidden", "value": "/path/to/file.php" }
                }
            },
            {
                "name": "offset:inflect".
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

**Output Example**

User should select a class:

```
(1) Goto definition
(2) Goto class
```

