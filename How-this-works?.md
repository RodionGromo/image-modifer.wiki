First, my normaliser works on every pixel, doing this:
1. Sum up all RGB values
2. Divide R, G and B values by their sum and multiply by 255 to restore their values<br>
_I don't even know if this is right thing to do_<br>
***
Second, grayscaler works by:
1. Sum up all RGB values
2. Divides sum by 3<br>
Easy as that!<br>
Third