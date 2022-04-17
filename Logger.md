Logger is a small set of functions to trace any information on the terminal in development environment. All traces were deleted if you changed to a production environment.

---
# Functions defintion

## `logger.debug(message, ...supportingDetails)`

Write a debug information in terminal.

**Arguments:**
- `message`: *string* Message that you want write.
- `...supportingDetails`: *any[]* Array of what you want to write.

**Return:** *Void*

---
## `logger.info(message, ...supportingDetails)`

Write a "info" information in terminal.

**Arguments:**
- `message`: *string* Message that you want to write.
- `...supportingDetails`: *any[]* Array of what you want to write.

**Return:** *Void*

---
## `logger.warn(message, ...supportingDetails)`

Write a warn information in terminal.

**Arguments:**
- `message`: *string* Message that you want to write.
- `...supportingDetails`: *any[]* Array of what you want to write.

**Return:** *Void*

---
## `logger.error(message, ...supportingDetails)`

Write a error information in terminal.

**Arguments:**
- `message`: *string* Message that you want write.
- `...supportingDetails`: *any[]* Array of what you want to write.

**Return:** *Void*