In order for editors to communicate with Phpactor there should be a standard protocol.

Phpaactor is _not_ a long running process and maintains no state.


## Discovery

Discover what actions are available for a given context.

### Goto definition

```
$ echo '{"action": "offset.actions", "offset": 1234, "class": "/path/to/file.php"}' | phpactor rpc 
```

The member at 1234 is a class reference:

```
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

```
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

```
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

```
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
