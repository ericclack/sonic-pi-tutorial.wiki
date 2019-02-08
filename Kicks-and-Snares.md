Type each block of code, and press Run to hear how it sounds.

---
First make a kick and cymbal loop that you are happy with from the previous page: [[First Loops]]

```
# Your kick and cymbal loop goes here

live_loop :snares do
  sleep 0.5
  sample :drum_snare_hard
  sleep 0.5
end
```
---
If you add up the sleeps in your `:drums` loop, and the sleeps in the `:snares` loop, are they the same? Make sure they are first. Now change the first sleep in `:snares` to `1.5`.