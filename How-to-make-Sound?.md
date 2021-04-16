싸피아노의 음을 다루는 원리는 다음과 같다.

1. mousedown 또는 keydown event를 받는다.
```javscript
keys.forEach((keyElement) => {
  keyElement.addEventListener('mouseup', (event) => {
    // ...
  }
}
```
2. event가 발생한 html tag에 있는 data code에 해당하는 진동수(음)를 찾는다.
3. 해당 진동수로 전기진동을 일으키는 Oscillator와 GainNode를 생성한다. [HTML5 Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
4. 생성한 Oscilliator, GainNode 객체를 배열의 'keyCode'번째 인덱스에 각각 저장한다.
5. mouseup/mouseleave 또는 keyup event를 받으면 event가 발생한 html tag에 해당하는 GainNode를 불러와 소리의 크기를 줄인다. 