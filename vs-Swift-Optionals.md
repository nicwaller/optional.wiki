This module is inspired by [`Optional`](https://developer.apple.com/documentation/swift/optional) from the Swift programming language. Swift examples are taken from here: https://developer.apple.com/documentation/swift/optional

The following Go examples assume the `optional` package is being imported for [unqualified access](https://go.dev/ref/spec#Import_declarations) (also known as a "dot import").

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
var longForm = OptionalValue(42)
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

## Nil Coalescing

In Swift:

```swift
let defaultImagePath = "/images/default.png"
let finalPath = myOptional ?? defaultImagePath
```

In Go:

```go
const defaultImagePath = "/images/default.png"
finalPath := myOptional.Or(defaultImagePath)
```

## Optional Binding

In Swift:

```swift
if let starPath = myOptional {
    print("starPath is '\(starPath)'")
} else {
    print("starPath is nil")
}
```

In Go:

```go
starPath.Unwrap(func(starPath *int) {
    fmt.Printf("starPath is %v\n", *starPath)
})
if starPath.Nil() {
    fmt.Println("starPath is nil")
}
```

## Optional Chaining

In Swift:

```swift
if imagePaths["star"]?.hasSuffix(".png") == true {
    print("The star image is in PNG format")
}
```

In Go:

⛔ Optional chaining does not seem to be possible in Go, because method functions cannot be genericized.

## Unconditional Unwrapping

In Swift:

```swift
let number = Int("42")!
```

In Go:

The `optional` package does not allow for unconditional unwrapping. If you need that, just use pointers.