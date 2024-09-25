## Basic Structure

A schema is defined as a JSON (or XML/YAML) file containing properties. Two pre-defined properties are `fields` and `rules`. Each field has a name, a type, and many other options. Rules allow for dynamic adjustments to the fields.

An example of a few fields:

```json
{
    "fields": {
        "lesson_type": {
            "type": "enum",
            "default_value": "car-lesson",
            "required": true,
            "one_of": ["car-lesson", "motorcycle-lesson"]
        },
        "when": {
            "type": "datetime",
            "default_value": "2024-09-2025T15:00",
            "required": true,
            "min": "2024-09-2025T15:00",
            "max": "2025-09-2025T12:00"
            "step": "PT15M"
        },
        "booking_for_myself": {
            "type": "boolean",
            "default_value": true,
            "required": false
        },
        "transmission_type": {
            "type": "enum",
            "default_value": "automatic",
            "required": true,
            "one_of": ["manual", "automatic"]
        },
    }
}
```

An example of a rule:

```json
"rules": [
        {
            // if lesson_type is "motorcycle" lesson than the only allow transmission types of: "manual"
            "target": "#/fields/transmission_type",
            "action": {
                "type": "modify",
                "with": {
                    "one_of": ["manual"]
                }
            },
            "when": {
                "all": [
                    {
                        "target": "#/fields/lesson_type/value",
                        "condition": "equals",
                        "value": "motorcycle-lesson"
                    }
                ]
            }
        }
    ]
```