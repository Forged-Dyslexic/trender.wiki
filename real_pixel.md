Draw a "real" pixel
    
Because the terminal primarily uses text, modifying the "character slot" (or whatever it is called) results in a vertical rectangle. I call this a real pixel.
    
To draw a blue real pixel: ```real_pixel(1,1, Rgb(0,0,255)```
     
This is the base of the whole graphics system for now. I will be working on a way to get more definition in the terminal.
I am looking into custom characters.

Here is the following code:
```rust

execute!(
        std::io::stdout(),
        cursor::MoveTo(x, y),
        SetBackgroundColor(color),
        Print(" "),
        DisableBlinking,
        ResetColor,
        Hide,
    ).unwrap();
```