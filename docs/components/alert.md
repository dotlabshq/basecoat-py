---
title: Alert
description: Displays a callout for user attention.
---

# Alert

Displays a callout for user attention.

## Imports

You need to import the `Alert`, `AlertTitle`, and `AlertDescription` components.

```python
from basecoat import Alert, AlertTitle, AlertDescription
from lucide import Terminal
from tagflow import text
```

## Usage

The Alert component is built by combining `Alert`, `AlertTitle`, and `AlertDescription`.

```python
with Alert():
    with AlertTitle():
        text("Heads up!")
    with AlertDescription():
        text("You can add components to your app using the CLI.")
```

## Variants

### Destructive

Use the `destructive` variant for alerts that indicate a critical or error state.

```python
with Alert(variant="destructive"):
    with AlertTitle():
        text("Error")
    with AlertDescription():
        text("Your session has expired. Please log in again.")
```

## With Icon

You can add an icon to the alert by passing a `lucide-py` icon component to the `icon` parameter.

```python
with Alert(icon=Terminal):
    with AlertTitle():
        text("Heads up!")
    with AlertDescription():
        text("You can add components to your app using the CLI.")
```

## API Reference

### Alert

| Parameter | Type                         | Description                                                  |
| :-------- | :--------------------------- | :----------------------------------------------------------- |
| `variant` | `Literal["destructive"]` \| `None` | The visual style of the alert. Can be `destructive`.         |
| `icon`    | `Any` (lucide-py component)  | An icon to display at the start of the alert.                |
| `**props` | `AttrValue`                  | Standard HTML attributes that are passed to the root `div` element. |

### AlertTitle

Accepts standard HTML attributes (`**props`) that are passed to the `h2` element.

### AlertDescription

Accepts standard HTML attributes (`**props`) that are passed to the `section` element.
