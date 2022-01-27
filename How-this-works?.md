# This is where i explain every feature of this app
## About app
This app was written on Python, with some additional libraries, such as Pillow and tkinter<br>
I spent about 4-6 hours on this, so don't @ me for bugs, just report them to [Issues](https://github.com/RodionGromo/image-modifer/issues) tab<br>
And _actually_ I didn't know **anything** about Pillow and tkinter before starting this project, so I think this is a good one?
## About image modifiers
### My normalizer
My normalizer works on every pixel, doing this:<br>
1. Sum up all RGB values of pixel
2. Divide R, G and B values by their sum and multiply by 255 to restore their values<br>
> _I don't even know if this is right thing to do_<br>
***
### Grayscaler
Grayscaler works by:<br>
1. Sum up all RGB values of pixel
2. Divides sum by 3<br>
> Easy as that!<br>
***
### RGB shifter
RGB shifter works by:<br>
1. Reading RGB values from pixel
2. Adding user inputted values to every channel (and fixing 255 overflow if it happens)
> Easy, easy now
***
### Calculating brightness
Calculating brightness is easiest by far:<br>
1. Read RGB values of pixel
2. Add them together and divide by 3
3. Save them
4. Repeat for every pixel
4. Send user array of saved values divided by array's size
> Requires a bit of memory, but works just fine!
***
### Removing metadata
I don't want to get too technical so I did the easiest thing I could:<br>
1. Open file
2. Save as new
> ...no comments