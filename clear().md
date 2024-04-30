## clear()

The clear function is pretty self explanatory. It clears the terminal of everything.

Here is a code example that utilizes the clear function to initialize the workspace of an animation. 

```rust
mod trender;
use crossterm::style::Color::Rgb;
use trender::pixel;
use std::io;
use std::{thread, time};


fn main() {
    init();

    pixel(0, 0, Rgb { r: (0), g: (0), b: (255) });

    let face_align = (5,5); 
    let eye_height = 5+face_align.1;
    let mouth_height = 1+face_align.1;

    let pix_arr_mouth = [        
        // Mouth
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

        
    
        // Mouth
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
    
                thread::sleep(time::Duration::from_millis(200));
    
                // Clears the eyes
                for pix in pix_arr_eye{
                    trender::real_pixel(pix.0,pix.1-height,Rgb { r: (0), g: (0), b: (0) });
                }
            }
        }

}

fn init() {
    println!("Drawing :)");
    trender::clear();  /* The clear function is here*/
    trender::fill_screen(Rgb { r: (0), g: (0), b: (0) });    
}

```

## Here is the inner workings:

```rust
pub fn clear(){
    let _ = Command::new("clear").status();
}
```

As you can see, it uses the clear function of the terminal to clear everything.
