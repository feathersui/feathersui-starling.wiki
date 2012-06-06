A few notes about this document. It will probably expand over time. At the time of this writing, some of the rules outlined below are not strictly followed everywhere in Foxhole. As Foxhole stabilizes, it will head in that direction. In order to keep development moving quickly, things are currently looser than ideal. External contributions may be held to a higher standard.

The terms "public" and "private" are used below in a general sense. When the specific `public` or `private` namespace is referenced, it will be clearly styled. When not marked as a namespace, public refers to any API that is meant to be exposed to someone using a particular class. It may include things like `public` members and `protected` members that are meant to be accessed in subclasses. Similarly, private refers to APIs that are meant to be used only internally. These may also be marked `protected`.

## Whitespace
* Use tabs, not spaces.
* Place one space before and after operators like +, -, *, /, ?, :, <, >, ==, etc.
* One empty line should appear between member functions.

## Line Length
* Try to keep lines shorter than 80 characters. If a statement is longer than 80 characters, try to break it before 80, and continue on the next line with one indent more than the first line.
* Particularly messy `if` statements should be organized with extra braces and new lines to make them as readable as possible.

## Braces
* All opening braces `{` should be placed on a new line. Braces should not appear at the end of the line.
* All if/for/while and other constructs must always use braces, even if the language considers them optional for content that is only one line.

## Naming
* Names should be descriptive and clear. Extreme brevity is not a goal.
* When an API is similar to one in Apache Flex or Adobe's `fl.*` components, the same name or a similar one is recommended for use in Foxhole.
* Names should not be abbreviated, but commonly recognized acronyms are generally acceptable. Acronyms should have every letter capitalized.
* Classes should use `CamelCaseNames`, and they must start with a capital letter.
* Variable and functions should use `camelCaseNames`, and they must start with a lower-case letter.
* However, private member variables should start with an underscore `_`.

## Access Levels
* In general, properties and methods should be `public` or `protected`. Use of `private` is discouraged because it limits developers trying to extend components.
* Custom namespaces are strongly discouraged.

## Class Organization
In general, classes should be organized in the following manner:

1. `static` Variables
2. `static` Functions
3. Constructor
4. Member Variables and Properties
5. `public` Member Functions
6. `protected` Member Functions
7. `private` Member Functions

### Additional Notes on Class Organization
* Public getters and setters should appear immediately after the private variable that they expose.
* In general, within a function category (such as `public` or `protected`), overridden functions should appear first, followed by new functions, followed by event listeners. If there's a mix of event listeners and signal listeners, signal listeners should appear before event listeners.
* Static functions should follow the same access level ordering as member functions.

## `this`
The `this` keyword should be used to reference member variables and functions. The author is particularly serious about this one, in case you didn't notice when you looked at the Foxhole source code.

## Documentation
* Use <a href="http://help.adobe.com/en_US/flex/using/WSd0ded3821e0d52fe1e63e3d11c2f44bb7b-7fed.html">asdoc comments</a> for all public APIs.
* Mark private APIs `@private` so that they are hidden from the generated HTML. If needed, they may still contain a description, but it will only be seen when reading the source code.
* Use `<code></code>` tags when referring to specific classes, variables, properties, and functions in your descriptions.