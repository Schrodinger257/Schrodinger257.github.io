---
title: "Simple optimization Trick, Double The Efficiency"
date: 2026-12-06 16:00:00 +0200
categories: [Programming Tricks]
tags: [memory, golang, rust, trick]
math: true
mermaid: true
---

In "Rust" the compiler have some optimizations techniques called "niche optimization" and one of them and the most astonishing technique is the "Null Pointer Optimization".

Suppose you are working on project lets say a backend project and you have a value that user can fill it or leave it blank, so you need to imply that this value is some type T or null. This is done in Rust using an enum called:
```
Option<T>
```

This enum needs a way to know if its data is something (means having a value) or None (means do not have a value), so the enum then stores a flag or tag that tells itself if it has data or None.
This behavior leads to a crucial problem which is the `Option<T>`
is double the size of T because of the additional flag it uses.

```
use std::mem::size_of;  
  
// An i32 is 4 bytes  
assert_eq!(size_of::<i32>(), 4);  
  
// An Option<i32> is 8 bytes!  
assert_eq!(size_of::<Option<i32>>(), 8); // 4 for the i32 + 4 for the tag/padding
```

this means if you created an array with size 1GB half of this size is wasted and your actual data is 512MB

Now comes the optimization the compiler do which is if the compiler found that you used a type that has a bit pattern it never uses, then it will use this bit pattern as the flag instead of allocating a new chunk of memory for the flag. 

This is done for example in the `NoneZero` types. This type is guaranteed to never be `0`, so the compiler takes the `0` value to be the null. so no need for extra flag and thus no wasting memory.

This idea of optimization can be carried to other languages too, for example in our implementation of "Raft" in repo "raft-core" in files "public/messages.go" and "public/storage.go" we have done the same idea of optimization for `RequestId` in `EntryRef` and `StoredRef`.

In go you can not define a variable to be `nil` or `T`, if you wanted to store `nil` or `T` in the variable you must use reference values `*T`.So we took the `RequestId` to be starting from 1 and taking the 0 value as representation of nil *(null in other languages)*

```
type EntryRef struct {
	Index Index
	Term  Term
	// request is starting from 1, 0 is taken to be the nil value
	Request RequestId
	Command []byte
}

type StoredEntry struct {
	Index Index
	Term  Term
	// request is starting from 1, 0 is taken to be the nil value
	Request RequestId
	Command []byte
}
```

With this trick we avoided creating a flag or using reference value `*RequestId` as this allocates twice the size *(one for the value itself and one for the pointer)* and need to check for `nil` value before using it so we need to write more code.

Credits to:
[K5062](https://github.com/k5602)

Refrences:
- [raft-core repo](https://github.com/snaps-sys/raft-core)
- [Rust’s Smartest Enum: How NPO Makes Option\<T \> Free](https://medium.com/@olcay.d.cabbas/rusts-smartest-enum-how-npo-makes-option-t-free-45ff94001bd5)
- [Niche Optimization in Rust](https://medium.com/@ksaivenu2010/niche-optimization-in-rust-7c968a1c2052)