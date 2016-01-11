# Use Cases

## Person Binds "Fred" as `firstName`

* The person creates a `NameValue` with a value of `Fred`.  It is atomic.
* The person creates a `Name` with that `NameValue`.  By doing this, he establishes ownership of the `Name`, but that ownership is not typed in any way.
* The person creates a new `NameType` with a value of `firstName`.
* The person puts a new entry into a `Map`.  Its key is the `NameType` created above.  Its value is the `NameValue` created above.