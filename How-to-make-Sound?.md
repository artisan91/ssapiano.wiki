싸피아노가 소리를 내는 원리는 다음과 같다.

1. mousedown 또는 keydown event를 받는다.
```javscript
keys.forEach((keyElement) => {
  keyElement.addEventListener('mousedown', (event) => {
    // ...
  }
}
```

2. event가 발생한 html tag에 있는 data code에 해당하는 진동수(음)를 찾는다.
```javascript
let key = event.currentTarget;
// 진동수를 저장하는 코드 : key.dataset.code (ex. C3) 
// 진동수를 갖고있는 변수 : noteValues (ex. C3: 130.81)
```

3. 해당 진동수로 전기진동을 일으키는 Oscillator와 GainNode를 생성한다. Oscillator의 진동수를 설정한다. [HTML5 Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
```javascript
o = audioCtx.createOscillator();
g = audioCtx.createGain();
o.frequency.value = noteValues[key.dataset.code];
```

4. 생성한 Oscilliator, GainNode 객체를 배열의 'keyCode'번째 인덱스에 각각 저장한다.
```javascript
oscillatorNodes[key.dataset.code] = o;
gainNodes[key.dataset.code] = g;
```

5. type, volume 등을 설정하고 전기진동을 발생시킨다.
```javascript

// 미리 정한 설정 적용(같은 주파수더라도 어떤 종류의 소리를 낼 지)
o.type = oscillatorType;
// volume 설정
g.gain.setValueAtTime(volume, audioCtx.currentTime);

// oscillatorNode와 gainNode 연결
o.connect(g);
// gainNode를 destination(소리가 최종적으로 render될 곳)가 연결
g.connect(audioCtx.destination);

// 진동 발생! (파라미터는 소리 발생 시작 시점)
o.start(audioCtx.currentTime);
```