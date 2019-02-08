Type each block of code, and press Run to hear how it sounds.
```
use_bpm 105

live_loop :drums do
  sample :drum_bass_hard
  sleep 0.5
  sample :drum_cymbal_closed
  sleep 0.5
end
```
---
Change your code, don't press Stop, just press Run again...
```
use_bpm 105

live_loop :drums do
  sample :drum_bass_hard
  sleep 0.5
  sample :drum_cymbal_closed
  sleep 0.25
  sample :drum_cymbal_closed, amp: 0.5
  sleep 0.25
end
```