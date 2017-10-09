## Motivation
`//TODO`

## Example
```swift
let names = ArraySeq.of("alice", "bob", "catherine")
let lengths = names.map{$0.count}  // Will not execute until an eager operation
```