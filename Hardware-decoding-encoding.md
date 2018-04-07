This is mainly a post about why you shouldn't use it when transcoding.

Firstly, _decoding_. Hardware decoding is only really useful when your are going to hardware decoding to hardware encoding without moving the frame data back to system memory (RAM) in between. "Why" you ask? Because of the time it takes to move the decoded data (which is huge) from RAM to GRAM (Graphics RAM). In my tests you lose all the speed benefit from offloading the encoding work to copying the decoded data. **TL;DR: You should never use this by itself.**

Now hardware _encoding_ sucks for archiving and is mostly only useful for streaming. The quality/bitrate trade off is simply too large for me. It basically comes down to the fact that hardware encoders just aren't nearly as good as software based encoders. **TL;DR: There is a use-case here, but it's minimal and the amount of work to implement it doesn't undercut the benefits of it.**

Finally hardware decoding to hardware encoding. If you are fine with the lower quality/bitrate trade off when encoding with hardware then you should almost always use hardware decoding along with it. **TL;DR: Use HW Decoding with HW Encoding**
```
Size:      small      ->    large -> small    ->    small
Coding:   encoded     ->   decode -> encode   ->   encoded
Location:   RAM       ->          GRAM        ->     RAM
```