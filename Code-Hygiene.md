* **Be careful with range variables.** Range variables, as in `for i, value := range array`, are overwritten on each loop iteration. Taking a reference to a range variable or capturing one in a closure can cause all kinds of fun bugs.
* **Be careful with arrays.** An array is a value type; a slice is (kind of) a reference type. `[N]Type` is an array; `[]Type` is a slice. `array[:]` is roughly equivalent to `&array`, as it creates a slice that points to the array.
* **Don't panic.** In general, the only case where a panic is appropriate is conditions where the program or at least the goroutine should crash. **In tests**, it is appropriate to panic under conditions that invalidate the test. For example, if a helper function receives an invalid argument, panicking makes it clear that the caller needs to be fixed before the test can proceed.
* **Don't ignore errors.** It is rarely appropriate to completely ignore an error. If a function needs to return a recoverable error, such as 'entry not found', use a specific error value and have the caller check for it.
* **Don't use pointers to `string`.** Since we're not writing a general purpose API like gRPC, the only reason to use `*string` is to differentiate between `nil` and `""`, and there is rarely a good reason to do that.
* **Don't use pointers to `time.Time`.** The official Go docs make it pretty clear that `time.Time` should be passed by value, not by reference.
* **Don't use pointers to slices.** Except when a function needs to modify a slice in-place, using a pointer to a slice (instead of just a slice) adds an unnecessary level of indirection.

### Range variable example

https://play.golang.org/p/1r2EShU0yDS

```go
package main

import (
	"sync"
)

func main() {
	var wg sync.WaitGroup
	var ch = make(chan bool)
	
	for i := 0; i < 10; i++ {
		wg.Add(1)
		go func() { <-ch; println(i); wg.Done() }()
	}
	
	close(ch)
	wg.Wait()
}
```

### Array example

https://play.golang.org/p/y331p3nbDYN

```go
package main

import (
	"sync"
	"fmt"
)

func main() {
	var wg sync.WaitGroup
	var ch = make(chan bool)
	
	r := [][1]int{{1},{2},{3}}
	for _, r := range r {
		wg.Add(1)
		go func(r []int) { <-ch; fmt.Println(r); wg.Done() }(r[:])
	}
	
	close(ch)
	wg.Wait()
}
```