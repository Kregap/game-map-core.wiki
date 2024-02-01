Based on code version: 1.2.0

***

Coordinates are a group of coordinate components that represent:
* X - horizontal position,
* Y - height,
* Z - vertical positon.

E.g.: `[123, 234, 345]` where `X = 123`, `Y = 234` and `Z = 345`.

### Rules for single point
- Simple coordinate component (X, Y, Z) is a real number (floating point number, can be negative). Floating point separator is a dot (`.`).\
Examples: `123.5`, `123`, `-123.943`.
- Height component (Y) can be ommited.\
Examples: `123, 345` or `123, 234, 345` where `X = 123`, `Y = 234` and `Z = 345`
- Components have to be separated by combination of following symbols: `,`, `;`, ` ` (space). At least 1 separator character is required.\
Examples: `123, 345`, `123 234 345`, `123;345`.
- **(Optional)** Coordinates can optionally be inside square brackets, but it's not required.\
Examples: `[123, 345]`, `[123 234 345]`.

### Rules for multi-point coordinates
When providing coordinates for multiple points for single marker (in case of an area or a line) list of coordinates is required, thus some extra rules are needed. All rules for single point are still valid.
- Every point coordinates has to be enclosed by square brackets.\
Examples: `[123, 345][123 234 345]`.
- **(Optional)** Separate points can optionally be separated by combination of following symbols: `,`, `;`, ` `, but it's not required.\
Examples: `[123, 345] , [123, 345]` , `[123, 345];[123, 345]`
- **(Optional)** Points list can optionally be surrounded by square brackets, but it's not required.\
Examples: `[[123, 345], [123, 345]]`.