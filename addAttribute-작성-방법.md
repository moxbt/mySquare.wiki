# addAttribute 작성 방법
mySquare는 개발자들이 새로운 도형 편집 속성을 만들어낼 수 있도록
기본적으로 `function.js` 파일에서 mySquare를 위한 다양한 함수를 제공하고 있습니다.
그 중 `addAttribute` 함수를 활용하면 도형 편집 창에 새로운 스타일을 만들 수 있습니다.

`addAttribute`는 기본적으로 다음과 같은 형식을 가집니다.
```
addAttribute({
 name: "이름",
 id: "아이디",
 default: function(square) {square.style.borderRadius = "예시"},
 style: "document.getElementById("square").style.borderRadius",
 save: function(square) {}
})
```

객체에서 `name`, `id`, `default`, `style`는 반드시 필수로 작성되어야 하며,
적용되지 않을 경우 내부적으로 오류가 발생할 수 있으니 주의하여야 합니다.


위의 정보들은 다음과 같은 의미를 지닙니다.

`name`: span에 표시될 내용입니다. 이 필드를 잘 설명할 수 있는 짧은 문자를 사용하는 것이 좋습니다.

`id`: input의 id입니다. 이 id는 다양하게 활용되며 매우 중요하므로, 신중히 골라주시기 바랍니다.

`default`: 네모의 기본 스타일 값을 function으로 정의합니다. square가 기본으로 제공됩니다. 예를 들어 square.style.borderRadius = "100px"을 통해 네모의 굴곡을 100px로 초기 설정할 수 있습니다.

`save`: 도형 저장 버튼을 눌렀을 때 실행될 코드입니다.

`style`: 이 필드가 네모에서 해당하는 부분을 String으로 작성합니다. 예를 들어 이 필드가 borderRadius와 관련된 필드라면, `document.getElementById("square").style.borderRadius"를 통해 이 필드가 borderRadius와 관련있다는 것을 사전에 정의할 수 있습니다.


이렇게 `addAttribute`로 추가한 값은 모두 attributes라는 배열에 저장됩니다. 콘솔에서 `attributes`를 입력하여 어떠한 속성들이 추가되었는지 확인해볼 수 있습니다.

(참고: 다른 사람과 코드를 공유할 때 projectInfo의 값에는 `addAttribute`를 통해 추가한 속성들만 포함됩니다. 만약 업데이트되기 전의 코드를 입력할 경우 업데이트 후에 새롭게 추가된 속성이 적용되지 않을 수 있기 때문에 추후에 새로운 필드를 추가할 때에는 `default` 기본값을 0으로 설정하는 것을 권장합니다.)