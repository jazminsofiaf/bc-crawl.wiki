## Basics
Perhaps programing in rust is more tedious because all the compilation errors, but it guarantees safe programs.
Rust is a statically and strongly typed programming language. _Statically_ means that all types are known at compile-time, _strongly_ means that these types are designed to make it harder to write incorrect programs.
A successful compilation means you have a much better guarantee of correctness than with any other language.


## Variables

Rust has different behaviour than other languages. First of all the variables are all inmutable by default.

>     fn main() {
>         let x = 5;
>         println!("The value of x is: {}", x);
>         x = 6;
>         println!("The value of x is: {}", x);
>     }

would rise a compilation error. 
To make them mutable the keyword mut should be use

>     fn main() {
>         let mut x = 5;
>         println!("The value of x is: {}", x);
>         x = 6;
>         println!("The value of x is: {}", x);
>     }

Another big difference is that in other programming language variables are always references (like Java or Python). In C++, a variable has a value, and it is copied to  new variable in assignation. But Rust moves the value. It doesn't see  types as copyable ("does not implement the Copy trait").

(We would not see this with 'primitive' types like numbers, since they are just values; they are allowed to be copyable because they are cheap to copy.)

When rust move the variable it could not be used later. 
>     fn main() {
>         let s1 = "hello dolly".to_string();
>         let s2 = s1;
>         println!("s1 {}", s1);
>     }
that would generate the following error
>     error[E0382]: use of moved value: `s1`
>      --> move1.rs:5:22
>       |
>     4 |     let s2 = s1;
>       |         -- value moved here
>     5 |     println!("s1 {}", s1);
>       |                      ^^ value used here after move
>       |
>       = note: move occurs because `s1` has type `std::string::String`,
>       which does not implement the `Copy` trait


## Ownership

variables are in charge of freeing their own resources (value of references). resources can only have one owner to prevents resources from being freed more than once. When doing assignments (let x = y) or passing function arguments by value (foo(x)), the ownership of the resources is transferred. In Rust-speak, this is known as a **_move_**
. After moving resources, the previous owner can no longer be used. This avoids creating dangling pointers.


>     // This function takes ownership of the heap allocated memory
>     fn use_and_destroy_box(c: Box<i32>) {
>         println!("Destroying a box that contains {}", c);
>     
>         // `c` is destroyed and the memory freed
>     }

>     fn main() {
>         // _Stack_ allocated integer
>         let x = 5u32;
>     
>         // *Copy* `x` into `y` - no resources are moved
>         let y = x;
>     
>         // Both values can be independently used
>         println!("x is {}, and y is {}", x, y);
>     
>         // `a` is a pointer to a _heap_ allocated integer
>         let a = Box::new(5i32);
>     
>         println!("a contains: {}", a);
>     
>         // *Move* `a` into `b`
>         let b = a;
>         // The pointer address of `a` is copied (not the data) into `b`.
>         // Both are now pointers to the same heap allocated data, but
>        // `b` now owns it.
>         
>         // Error! `a` can no longer access the data, because it no longer owns the
>         // heap memory
>         //println!("a contains: {}", a);
>     
>         // This function takes ownership of the heap allocated memory from `b`
>         use_and_destroy_box(b);
>     
>         // Since the heap memory has been freed at this point, this action would
>         // result in dereferencing freed memory, but it's forbidden by the compiler
>         // Error! Same reason as the previous Error
>         //  println!("b contains: {}", b);
>     }
## Borrowing = passing ref
Instead of passing objects by value (T), objects can be passed by reference (&T). That is called borrowing and male possible accessing data without taking ownership over it.

The compiler statically guarantees (via its borrow checker) that references always point to valid objects. That is, while references to an object exist, the object cannot be destroyed.
>     // This function takes ownership of a box and destroys it
>     fn eat_box_i32(boxed_i32: Box<i32>) {
>         println!("Destroying box that contains {}", boxed_i32);
>     }

>     // This function borrows an i32
>     fn borrow_i32(borrowed_i32: &i32) {
>         println!("This int is: {}", borrowed_i32);
>     }

>     fn main() {
>         // Create a boxed i32, and a stacked i32
>         let boxed_i32 = Box::new(5_i32);
>         let stacked_i32 = 6_i32;
>     
>         // Borrow the contents of the box. Ownership is not taken,
>         // so the contents can be borrowed again.
>         borrow_i32(&boxed_i32);
>         borrow_i32(&stacked_i32);
>     
>         {
>             // Take a reference to the data contained inside the box
>             let _ref_to_i32: &i32 = &boxed_i32;
>     
>             // Error!
>             // Can't destroy `boxed_i32` while the inner value is borrowed later in scope.
>             // eat_box_i32(boxed_i32);
>     
>             // Attempt to borrow `_ref_to_i32` after inner value is destroyed
>             borrow_i32(_ref_to_i32);
>             // `_ref_to_i32` goes out of scope and is no longer borrowed.
>         }
>     
>         // `boxed_i32` can now give up ownership to `eat_box` and be destroyed
>         eat_box_i32(boxed_i32);
>     }


If you want to force the closure to take ownership of the values it uses in the environment, you can use the move keyword before the parameter list.

>     fn main() {
>        let x = vec![1, 2, 3];
>     
>         let equal_to_x = move |z| z == x;
>     
>         // println!("can't use x here: {:?}", x);
>     
>         let y = vec![1, 2, 3];
>     
>         assert!(equal_to_x(y));
>     }


## Static vs Constant
A **const** variable in Rust is immutable. You neither can reassign nor modify it:

>     struct Foo(u32);
>     
>     const FOO: Foo = Foo(5);
>     
>     fn main() {
>         FOO = Foo(1); //illegal
>         FOO.0 = 2; //illegal
>     }
When you compile a binary, all const "occurrences" (where you use that const in your source code) will be replaced by that value directly

A **static** variable can be mutable and therefore can either be modified or reassigned. Note that writing/modifying a global static variable is unsafe and therefore needs an unsafe block:
>     struct Foo(u32);
>     
>     static mut FOO: Foo = Foo(5);
>     
>     fn main() {
>       unsafe {
>         FOO = Foo(1); 
>         FOO.0 = 2; 
>       }
>     }

A 'static lifetime is the longest possible lifetime, and lasts for the lifetime of the running program. It is stored in the read-only memory of the binary. As many threads can use the variable (read it and change it at the same time) it is important to use an unsafe block to make it as an atomic transaction. 


## closures
Rust’s closures are anonymous functions you can save in a variable or pass as arguments to other functions. You can create the closure in one place and then call the closure to evaluate it in a different context. 

>     fn generate_workout(intensity: u32, random_number: u32) {
>         let expensive_closure = |num| {
>               .....
>          };
>          if intensity < 25 {
>               println!(expensive_closure(intensity));
>          } else {
>              if random_number == 3 {
>                  println!("Take a break today! Remember to stay hydrated!");
>               } else {
>                  println!(expensive_closure(intensity));
>               }
>         }
>      }

Closures don’t require you to annotate the types of the parameters or the return value like fn functions do. But closure definitions will have one concrete type inferred for each of their parameters and for their return value.

>     let example_closure = |x| x;
>     let s = example_closure(String::from("hello"));
>     let n = example_closure(5);

would return an error, because it would expect receive a string and return an string (inferred for the first usage)
 

we can save a closure in a trait using generics

>     impl<T> Cacher<T>where T: Fn(u32) -> u32{
>         fn new(closure: T) -> Cacher<T> {
>             Cacher {
>                 closure,
>                 value: None,
>             }
>         }
>     
>         fn value(&mut self, arg: u32) -> u32 {
>             match self.value {
>                 Some(v) => v,
>                 None => {
>                     let v = (self.closure)(arg);
>                     self.value = Some(v);
>                     v
>                 },
>             }
>         }
>     }

>     let mut expensive_result = Cacher::new(|num| {
>             num + 1;
>         });
 
## Files

Files are automatically closed when they go out of scope

## Concurrency 
 Many operating systems provide an API for creating new threads. This model where a language calls the operating system APIs to create threads is sometimes called 1:1, meaning one operating system thread per one language thread.

Many programming languages provide their own special implementation of threads. Programming language-provided threads are known as green threads, and languages that use these green threads will execute them in the context of a different number of operating system threads. For this reason, the green-threaded model is called the M:N model: there are M green threads per N operating system threads, where M and N are not necessarily the same number.
The green-threading M:N model requires a larger language runtime to manage threads. As such, the Rust standard library only provides an implementation of 1:1 threading.
to create a thread

>     thread::spawn(|| { println!("in other thread") } );

The thread closures must use move keyword, otherwise it could generate bus.
Lets see an example:
>     fn main() {
>         let v = vec![1, 2, 3];
>     
>         let handle = thread::spawn(|| {
>             println!("Here's a vector: {:?}", v);
>         });
>     
>         drop(v); // oh no!
>     
>         handle.join().unwrap();
>     }

If we were allowed to run this code, there’s a possibility the spawned thread would be immediately put in the background without running at all. The spawned thread has a reference to v inside, but the main thread immediately drops v, using the drop function we discussed in Chapter 15. Then, when the spawned thread starts to execute, v is no longer valid, so a reference to it is also invalid. Oh no!


One major tool Rust has for accomplishing message-sending concurrency is the channel, a programming concept that Rust’s standard library provides an implementation of. You can imagine a channel in programming as being like a channel of water, such as a stream or a river. If you put something like a rubber duck or boat into a stream, it will travel downstream to the end of the waterway.

>     let (transmitter, receiver) = mpsc::channel();

example of usage
>     fn main() {
>         let (tx, rx) = mpsc::channel();
>     
>         thread::spawn(move || {
>             let val = String::from("hi");
>             tx.send(val).unwrap();
>         });
>     
>         let received = rx.recv().unwrap();
>         println!("Got: {}", received);
>     }

It is important to know that the recv() is safe, wait until value is assigned to read it

>     fn main() {
>     
>         let (address_channel_tx,address_channel_rx) = mpsc::channel();
>         
>         let handle = thread::spawn(move || {
>             for i in 1..5 {
>                 println!("hi number {} from the spawned thread!", i);
>                 thread::sleep(Duration::from_millis(1));
>             }
>             address_channel_tx.send(3).unwrap();
>         });
>         
>         // println!("recivi: {}\n", address_channel_rx.recv().unwrap()); wait thread to finish
>         
>         for i in 1..5 {
>             println!("hi number {} from the main thread!", i);
>             thread::sleep(Duration::from_millis(1));
>         }
>         
>         println!("recivi: {}\n", address_channel_rx.recv().unwrap());
>     
>         handle.join().unwrap();
>     }

would print
> hi number 1 from the main thread!

> hi number 1 from the spawned thread!

> hi number 2 from the main thread!

> hi number 2 from the spawned thread!

> hi number 3 from the main thread!

> hi number 3 from the spawned thread!

> hi number 4 from the main thread!

> hi number 4 from the spawned thread!

> recivi: 3


but if we uncomment the first one the main thread will wait for the spawned thread to finish

> hi number 1 from the spawned thread!

> hi number 2 from the spawned thread!

> hi number 3 from the spawned thread!

> hi number 4 from the spawned thread!

> recivi: 3

> hi number 1 from the main thread!

> hi number 2 from the main thread!

> hi number 3 from the main thread!

> hi number 4 from the main thread!