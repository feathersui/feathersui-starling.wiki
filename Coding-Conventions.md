A few notes about coding style and conventions. This document will probably expand over time. At the time of this writing, some of the rules outlined below are not strictly followed everywhere in Foxhole. As Foxhole stabilizes, it will head in that direction. In order to keep development moving quickly, things are looser than ideal.

# Private APIs

In general, properties and methods should be `public` or `protected`. Use of `private` is discouraged because it limits developers trying to extend components. Regardless of the actual access levels used in the code, the concept of "private APIs" can still exist. Members that are considered "private" in spirit should be clearly marked, either through naming convention or in documentation, so that developers know what they're getting into.

Variables that are considered private in spirit should be prefixed with an underscore `_`. Documentation comments should mark them `@private`. On the other hand, variables that are intended to be used directly (to avoid the overhead of calling getters) should have no underscore, and they should be documented clearly to describe their purpose.