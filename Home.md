Welcome to the dvasil-strudel wiki!
```
const kickVol = slider(0.62, 0, 1.5, 0.01);

setcps(2); // 120 BPM (4 удара в такт)
$: s("bd <cp cp*2>").gain(kickVol);

$:  s("hh*2");
samples('github:algorave-dave/samples')

VOXCHOP: s("cocaina".fast(.8)).note("g#1")
.slice(8,"<5 6>".fast(.8))
.chop(32).cut(1).loopAt(16).room(2)
.gain("<0.6 1.6>".slow(2))
.lpf(slider(2836,2000,4000))
._scope({width:600})
  
const beat = 1
const PG = [
  "{0.3 0.8!6 0.3 0.8!2 0.3 0.8!3 0.3 1}",
  "{0.3 0.8}%8",
  "{0.8}"
]


BASSLINE: note("f#3@8 c#3@3 d3@5 a3@8 c#3@3 d3@5 f#2@8 c#3@3 d3@5 d2@8 d3@3 c#3@5".slow(8))
.struct("x^16" )
.sustain("0.5")
.sound ("[square, sawtooth]")
.transpose("[-12,0]")
.coarse(2)
.decay(0.075).gain(0.55).hpf(150)
.lpf(mouseX.segment(4).range(350,2000))
.lpf(slider(350, 350, 2000))
.postgain (pick(PG, beat) )
._punchcard( {width: 600})

```


```
$: stack( 
  
  //s("[bd <hh oh>]*2").bank("tr909").dec(.4),
  //s("casio").add(berlin.fast(4).mul(14)),
  //note("a1 a1 a#1 a1".fast(4)).s("pulse").tremsync(4).tremolodepth("<1 2 .7>"),
  s("[~ cp]").bank("korgddm110").speed(1).fast(2).postgain(0.15).lpf(3000)

)._punchcard({width:300})


```


```
// === Осенний меланхоличный поп-шансон вайб ===
// Темп: 92 BPM, тональность: A minor (местами гармонический минор)
const bpm = 92;
setcps(bpm/60/4);

// ---------------------------
// DRUMS: мягкий кик, щелчок на 2/4, 8-е хэты
// ---------------------------
$: s("bd ~ ~ ~ bd ~ ~ ~ bd ~ ~ ~ bd ~ ~ ~")
  .gain(0.9)
  .compressor("-18:6:20:.005:.08")
  .orbit(1);

$: s("~ cp ~ ~ ~ cp ~ ~ ~ cp ~ ~ ~ cp ~ ~")
  .gain(0.7)
  .orbit(1);

$: s("hh*8")
  .decay(0.03).sustain(0).release(0.02)
  .gain(0.35)
  .orbit(1);

// ---------------------------
// BASS: корневые ноты прогрессии Am–F–G–Em
// ---------------------------
const BASS = "a2 ~ ~ ~  f2 ~ ~ ~  g2 ~ ~ ~  e2 ~ ~ ~";
$: note(BASS)
  .s("sine")
  .attack(0).decay(0.18).sustain(0).release(0.15)
  .lpf(180).lpq(0.8)
  .gain(0.8)
  .duckorbit(1).duckattack(0.02).duckdepth(0.9)
  .orbit(2);

// ---------------------------
// CHORD STABS: «аккордеонные» короткие акценты
// ---------------------------
const CHORDS = "[a3c4e4] ~ ~ ~  [f3a3c4] ~ ~ ~  [g3b3d4] ~ ~ ~  [e3g3b3] ~ ~ ~";
$: n(CHORDS)
  .s("sawtooth")
  .attack(0.003).decay(0.12).sustain(0).release(0.12)
  .lpf(1600).lpq(0.9)
  .stut(2, 0.85, 0.5)          // лёгкий «тремоло»-шев
  .room(0.32).size(0.95)
  .gain(0.65)
  .duckorbit(1)
  .orbit(3);

// ---------------------------
// MELODY: свободная линия в A harmonic minor (g# встречается)
// ---------------------------
const MELO = "<a4 c5 e5 d5  c5 ~  b4 ~   a4 d5 c5 e5  f5 ~  g#5 ~>";
$: note(MELO)
  .s("sawtooth")
  .attack(0.005).decay(0.16).sustain(0).release(0.14)
  .lpf(2200).lpq(0.7)
  .delay(0.25).delaytime(0.33).delayfeedback(0.28)
  .gain(0.55)
  .duckorbit(1)
  .orbit(4);

// ---------------------------
// ЭМОЦИОНАЛЬНЫЕ ПРИЁМЫ/АРАНЖ
// ---------------------------
// 1) Каждые 8 тактов приглушаем хэты и делаем аккордовый «вздох»
every(8, stack(
  s("hh*8").gain(0.15),
  n("[a3c4e4] ~ ~ ~").s("sawtooth")
    .attack(0.002).decay(0.2).release(0.2)
    .lpf(1400).lpq(1.1).gain(0.85).orbit(3)
));

// 2) Каждые 16 тактов приоткрываем фильтр мелодии
every(16, x =>
  x.stack(
    note("<a4 c5 d5 e5  c5 ~  b4 ~>").s("sawtooth")
      .lpf(3000).lpq(0.9)
      .gain(0.6)
      .duckorbit(1)
      .orbit(4)
  )
);

// 3) Тихий «шумовой ветер» на заднем плане
$: s("noise*2")
  .hpf(5000).hpq(0.8)
  .attack(0.05).decay(0.6).sustain(0).release(0.6)
  .room(0.4).size(0.98)
  .gain(0.12)
  .almostNever(rev)
  .orbit(5);

// ---------------------------
// Склейка: лёгкая сатурация и мягкий клей-компрессор
// ---------------------------
$: stack(
  s("~").shape(0.15),
  s("~").compressor("-12:3:25:.005:.12")
);
```