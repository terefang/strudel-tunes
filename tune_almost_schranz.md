```
// DJTerefang74

register('acidenv', (x,pat) => pat.lpf(100)
  .lpenv( x * 9 ).lps(.2).lpd(.12)
)

setcpm(150)

// kick   "x - - - x - - - x - - - x - - - "
const s1 = s("bd").clip(3).decay(2.5).acidenv(slider(0.15,0,1,.01))
// rumble "- - x - - - x - - - x - - - x - "
const s2 = s("sd").clip(2).delay(slider(0.03,0,1,.01)).acidenv(slider(0.33,0,1,.01))
// cl hh  "x x x x x x x x x x x x x x x x "
const s3 = s("hh").clip(2).decay(1).delay(slider(0.01,0,.25,.01)).acidenv(slider(0.24,0,1,.01))
// op hh  "- - - - x - x - - - - - x - x - "
const s4 = s("oh").clip(4).decay(2).acidenv(slider(0.56,0,1,.01))

$: stack(
  s1.n("<x - - - x - - - x - - - x - - - >"),
  s2.n("<- - x - - - x - - - x - - - x - >"),
  s3.n("<x x x x x x x x x x x x x x x x >").slow(2),
  s4.n("<- - - - x - x - - - - - x - x - >")
  ).fast(4)

```
