아래는 건반들을 마우스로 연주하기위해 querySelector로 건반들을 선택한 뒤 eventListener를 설정하는 코드다.

[링크](https://github.com/artisan91/ssapiano/blob/4150f84e4104e865ea4a81cfd17e6630bda598dd/js/sound.js#L361)


```javascript
let keys = document.querySelectorAll('.key'); // 모든 건반 요소

function registerMousedownPlay(keys) {
  keys.forEach((keyElement) => {
    keyElement.addEventListener('mousedown', (event) => {
      // 마우스가 클릭한 key에 해당하는 li 요소 선택
      // (li 요소 일부 위치 위에 다른 요소가 존재하기 때문에 currentTarget을 통해 이벤트 버블링 활용)
      let key = event.currentTarget;

      // 해당 키가 이미 연주중인 키라면 return
      if (playing_keys[event.key]) {
        return;
      }
      startSound(event, key);
      startEffect(event, key);
    });
  });
}

registerMousedownPlay(keys);
```

건반 재배치 시 innerHTML을 교체한 뒤, 교체된 건반들을 querySelector로 선택한 뒤 함수 registerMousedownPlay를 실행할 때 발생한다.

[링크](https://github.com/artisan91/ssapiano/blob/4150f84e4104e865ea4a81cfd17e6630bda598dd/js/sound.js#L56)

```javascript
// 모든 건반 요소를 선택한 유사 배열 갱신
keys = document.querySelectorAll('.key');
// 마우스 연주 관련 이벤트리스너 재등록
registerMousedownPlay(keys);
```

이 때 기존 건반들의 eventListener는 삭제될까?

결론부터 말하자면 Yes다.

