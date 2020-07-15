The following lists the internal types that is pre-defined.

## Boolean Types

- bool

## Integer Types

- char
- uint8
- uint16
- uint32
- uint64
- int8
- int16
- int32
- int64

## Floating Point Types

- fp16
- fp32
- fp64

## String Types

- string

## Array Types

- Fixed length on stack: T[len]
- Variable length on heap: T[]

## Pointer Types

Currently not supported

## Class Types

All classes are stored in variables as references.
Keywords are currently unsupported (`private`, `static`, etc.)

## Enum Types

Enum types can be used for pattern matching with tagged unions grammar (`match` statement).
