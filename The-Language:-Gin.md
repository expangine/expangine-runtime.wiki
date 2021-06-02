## Intro

Gin is composed of 3 core objects: Types, Expressions, and Data.

- **Types**: A data type. Ex: number, text, date, object, list, etc.
- **Expressions**: Code. Can also have data embedded in it (ex: constants).
- **Data**: User data for a known type. May also contain function expressions.

More complex objects in Gin are defined by the 3 core objects:

- **Operation**: A function type that can be implemented for any supported type.
- **Operation Implementation**: An expression that implements an operation for a given type.
- **Function**: A function type and implementation expression. Can be invoked from anywhere and can be unit tested.
- **Reference Data**: A type & data pair that is accessible in any function/program.
- **Program**: A type defines one or more input datasets with an expression that can be ran.

## Storage

All three are stored as a JSON tuple in the following format: `['id', ...payload]`.

- **Types**: `[id: string, options?: object, comment?: string]`. There are system defined ids, but the user can create new types.
- **Expressions**: `[id: string, options: object, comment?: string]`. All ids are system defined, no custom expressions.
- **Data**: `[typeId: string, value: any]`. The id always points to a defined type.

## Types