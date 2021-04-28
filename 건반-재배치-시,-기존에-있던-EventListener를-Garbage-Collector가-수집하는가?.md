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

이 때 기존 건반들의 eventListener는 메모리에서 삭제될까?

결론부터 말하자면 **Yes**다.

우선 JavaScript는 고급언어로, Garbage Collection이라는 자동 메모리 관리 기법을 사용한다. [자바스크립트의 메모리관리](https://developer.mozilla.org/ko/docs/Web/JavaScript/Memory_Management)

메모리 생존주기는 다음과 같다.
1. 필요할때 할당한다.
2. 사용한다. (읽기, 쓰기)
3. 필요없어지면 해제한다. 

Garbage Collector는 "더 이상 필요없는 객체"를 "어떤 다른 오브젝트도 참조하지 않는 오브젝트" (참조-세기, Reference-Counting), 또는 "닿을 수 없는 오브젝트" (표시하고-쓸기, Mark-and-sweep, 2012년 이후 브라우저들의 가비지컬렉션에서 사용)로 정의한다. 즉, HTML 요소(ex. div 변수)와 이벤트 핸들러가 roots로 부터 닿을 수 없어지면 가비지 콜렉션이 일어난다.



그렇다면 건반을 재배치하면 기존의 eventListener는 "닿을 수 없는 오브젝트"가 될까?

답은 Yes다.

