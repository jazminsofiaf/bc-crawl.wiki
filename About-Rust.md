# Special characteristics 

## Variables
The variables are all inmutable by default.

>`fn main() {`

>` let x = 5;`

>` println!("The value of x is: {}", x);`

>`x = 6;`

>` println!("The value of x is: {}", x);`

> `}`

would rise a compilation error. 
To make them mutable the keyword mut should be use

>`fn main() {`

>` let mut x = 5;`

>` println!("The value of x is: {}", x);`

>`x = 6;`

>` println!("The value of x is: {}", x);`

> `}`
 
## Files

Files are automatically closed when they go out of scope


