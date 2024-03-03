This module is inspired by [`Optional`](https://developer.apple.com/documentation/swift/optional) from the Swift programming language.

## Import

The following examples assume the `optional` package is being imported for [unqualified access](https://go.dev/ref/spec#Import_declarations) (also known as a "dot import").

```go
import . "github.com/nicwaller/optional"
```

## Long Form Declaration

In Swift:

```swift
let longForm: Optional<Int> = Int("42")
```

In Go:

```go
var longForm = NewOptionalVal(42)
```

## Short Form Declaration

In Swift:

```swift
let shortForm: Int? = Int("42")
````

In Go:

There is no comparable syntactic sugar in Go. Only the long form declaration is available in Go.

## Nil Test

In Swift:

```swift
if noNumber == nil {
```

In Go:

```go
if noNumber.Nil() {
```