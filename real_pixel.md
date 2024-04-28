# Draw a "real" pixel

Because the terminal primarily uses text, modifying the "character slot" (or whatever it is called) results in a vertical rectangle. I call this a real pixel.

To draw a blue real pixel: ```real_pixel(1,1, Rgb(0,0,255)```

This is the base of the whole graphics system for now. I will be working on a way to get more definition in the terminal.
I am looking into custom characters.

Here is a code example:
```rust
// Creates a animation of a simple face using Trender

mod trender;
use crossterm::style::Color::Rgb;
use std::io;
use std::{thread, time};


fn main() {

    init();
    
    let face_align = (5,5); 
    let eye_height = 5+face_align.1;
    let mouth_height = 1+face_align.1;

    // Locations of each real pixel of the face
    let pix_arr_mouth = [        
        (face_align.0+7,mouth_height+face_align.1), 
        (face_align.0+7,mouth_height+face_align.1+1),
        (face_align.0+8,mouth_height+face_align.1+1),
        (face_align.0+9,mouth_height+face_align.1+1),
        (face_align.0+10,mouth_height+face_align.1+1),
        (face_align.0+11,mouth_height+face_align.1+1),
        (face_align.0+12,mouth_height+face_align.1+1),
        (face_align.0+13,mouth_height+face_align.1+1),
        (face_align.0+14,mouth_height+face_align.1+1),
        (face_align.0+15,mouth_height+face_align.1+1),
        (face_align.0+16,mouth_height+face_align.1+1),
        (face_align.0+17,mouth_height+face_align.1+1),
        (face_align.0+18,mouth_height+face_align.1+1),
        (face_align.0+18,mouth_height+face_align.1),
        ];

        
    
        // Draw mouth
        for pix in pix_arr_mouth{
            trender::real_pixel(pix.0,pix.1,Rgb { r: (255), g: (255), b: (255) });
        }
        
        // Eyes
        let eye_anim = [0,1];
        let pix_arr_eye = [
            (face_align.0+10,eye_height), // Left Eye
            (face_align.0+15,eye_height)  // Right Eye
            ]; 

        loop{
            for height in eye_anim{
                // Draws the eyes
                for pix in pix_arr_eye{
                    trender::real_pixel(pix.0,pix.1-height,Rgb { r: (255), g: (255), b: (255) });
                }
    
                thread::sleep(time::Duration::from_millis(200)); // sleep 200 milliseconds
    
                // Clears the eyes
                for pix in pix_arr_eye{
                    trender::real_pixel(pix.0,pix.1-height,Rgb { r: (0), g: (0), b: (0) });
                }
            }
        }

}

// Turns the background black
fn init() {
    println!("Drawing :)");
    trender::clear();
    trender::fill_screen(Rgb { r: (0), g: (0), b: (0) });    
}

```
