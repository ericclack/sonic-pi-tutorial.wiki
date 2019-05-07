To create great drum patterns we want to control the timing *and* the volume of samples. That's a lot of work if we use `sample` and `sleep` for each beat. So let's make a function makes things easier for us. 

This function takes a string like this "7-2- 6-2- 5-2- 8-2-" and creates a list of amplitudes that we can use with the `sample` command. 

```
define :p do |s|
  s.delete(" ").gsub("-", "0").chars.map{ |c| c.to_f / 9 }.ring()
end
```

In english that means: ignore spaces, hyphen means 0, convert each character to an amplitude between 0 and 1, then make a ring (a never ending list) that we can use in a `live_loop`.

Copy that code into a buffer, then add in the following... feel free to choose your favourite samples

```
use_bpm 125
beat = 1.0/4

live_loop :drums do
  sample :drum_bass_soft,     amp: p("7--- 9-3- 7--- --3-").look
  sample :drum_snare_soft,    amp: p("-1-2 -51- ---- 8--2").look
  sample :drum_cymbal_closed, amp: p("--8- --6- --4- 3-84").look
  tick
  sleep beat
end
```

Now press play. 