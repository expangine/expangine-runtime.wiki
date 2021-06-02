Gin is composed of 3 core objects: Types, Expressions, and Data.

- **Types**: Describes a data type.
- **Expressions**: Code that can also have data embedded in it (as constants)
- **Data**: User data for a known type. May also contain function expressions.

All three are stored as a JSON tuple in the following format: `['id', ...payload]`.

- **Types**: `[id: string, options?: object, comment?: string]`. There are system defined ids, but the user can create new types.
- **Expressions**: `[id: string, options: object, comment?: string]`. All ids are system defined, no custom expressions.
- **Data**: `[typeId: string, value: any]`. The id always points to a defined type.

The 3 core objects compromise more complex concepts in Gin:
- **Global Function**: A function type and implementation expression. Can have unit tests.

- **Reference/Global Data**: A type & data pair that is accessible in any function/program.
