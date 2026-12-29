```
// DJTerefang74

setcpm(160/4)

register('acidenv', (x,pat) => pat.lpf(100)
  .lpenv( x * 9 ).lps(.2).lpd(.12)
)


$: note(`< E F B E E E B E G B B E E E E B>*16`)
  .sound("supersaw")
  // `<-5 -5 -5 0 -5 0 -5 -5 -5 -5 0 0 0 0 5 0 >*7`
  .transpose(`<-5 -6 -7 0 -5 0 -5 -4 -3 -2 0 0 0 0 5 0 >*7`.mul(slider(2,0,10,1)))
.acidenv(perlin.range(.5,.8))
.room(1)
.roomsize(slider(1.39,0,2,.01))
  ._scope()
// kick   "x - - - x - - - x - - - x - - - "
const s1 = s("bd").clip(3).decay(2.5).acidenv(slider(0.55,0,1,.01))
// rumble "- - x - - - x - - - x - - - x - "
const s2 = s("sd").clip(2).delay(slider(0.42,0,1,.01)).acidenv(slider(0.47,0,1,.01))
// cl hh  "x x x x x x x x x x x x x x x x "
const s3 = s("hh").clip(2).decay(1).delay(slider(0.05,0,.25,.01)).acidenv(slider(0.66,0,1,.01))
// op hh  "- - - - x - x - - - - - x - x - "
const s4 = s("oh").clip(4).decay(2).acidenv(berlin.range(.6,.9))

$: stack(
  s1.n("<x - - - x - - - x - - - x - - - >"),
  s2.n("<- - x - - - x - - - x - - - x - >"),
  s3.n("<x x x x x x x x x x x x x x x x >").slow(2),
  s4.n("<- - - - x - x - - - - - x - x - >")
  ).fast(16)

```
