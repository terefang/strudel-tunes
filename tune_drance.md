```
// DJTerefang74

samples({
  wic:'Ambient_Soundscapes/Whale_in_Clouds.wav',
  dk:'Ambient_Soundscapes/Loops/Dream_Killer.wav',
  awd:'Ambient_Soundscapes/Loops/Are_We_Dreaming.wav',
  fd:'Ambient_Soundscapes/Loops/Falling_Down.wav',
  edj:'EDM/EDM/Loop/EDM-Jasmine_Loop.wav'
},'http://127.1.1.1:5555/')

register('acidenv', (x,pat) => pat.lpf(100)
  .lpenv( x * 9 ).lps(.2).lpd(.12)
)

setcps(160/60/8)

$: "<x x x x>*8".s(`fd`).clip(slider(1.1,1,3,.1))
  .note("c# d# f# g# a# c# d# f# g# a# c# d# f# g#")
  .transient(perlin.range(0,1))
  .acidenv(perlin.range(.5,.8).pow(2))
  .delay(.5)
  .postgain(.25)
._scope()

//mridangam_gumki
$: "<x x x x x x x x>*8"
  //.sound('gm_taiko_drum')
  .sound('gm_synth_drum')
  //.note("c1")
  .acidenv(slider(0.4,0,1,.1))
  .delay(slider(0.28,0,1,.01).pow(2))
  .postgain(slider(2.69,.5,5,.01))
  ._scope()

$: "<x x x x x x x x>*8". sound('ace_bd')
  .note("c1")
  .acidenv(slider(0.6,0,1,.1))
  .gain(slider(3.01,.5,5,.01))
  ._scope()


```
