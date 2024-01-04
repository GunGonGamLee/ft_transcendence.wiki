### 1. 요소 선택하기
DOM에서 특정 요소를 선택하기 위한 메서드들입니다.

- `document.getElementById(id)`: id를 사용하여 요소를 선택합니다.
- `document.getElementsByClassName(name)`: 클래스 이름을 사용하여 요소를 선택합니다.
- `document.getElementsByTagName(name)`: 태그 이름을 사용하여 요소를 선택합니다.
- `document.querySelector(selector)`: CSS 선택자를 사용하여 요소를 선택합니다. 첫 번째로 일치하는 요소만 반환합니다.
- `document.querySelectorAll(selector)`: CSS 선택자를 사용하여 요소를 선택합니다. 모든 일치하는 요소를 반환합니다.

### 2. 요소 생성 및 추가하기
새로운 요소를 생성하거나, 기존 요소에 새로운 요소를 추가하는 방법입니다.

- `document.createElement(tagName)`: 새로운 요소를 생성합니다.
- `parentNode.appendChild(childNode)`: 기존 요소에 새로운 자식 요소를 추가합니다.
- `parentNode.insertBefore(newNode, referenceNode)`: 기존 요소에 새로운 요소를 참조 요소 앞에 추가합니다.

### 3. 요소 수정 및 삭제하기
DOM의 요소를 수정하거나 삭제하는 방법입니다.

- `element.innerHTML`: 요소의 내부 HTML을 가져오거나 설정합니다.
- `element.textContent`: 요소의 텍스트 내용을 가져오거나 설정합니다.
- `element.setAttribute(name, value)`: 요소의 속성을 설정합니다.
- `element.removeAttribute(name)`: 요소의 속성을 제거합니다.
- `parentNode.removeChild(child)`: 요소를 삭제합니다.

### 4. 이벤트 리스너
요소에 이벤트를 등록하거나 제거하는 방법입니다.

- `element.addEventListener(event, function)`: 요소에 이벤트 리스너를 추가합니다.
- `element.removeEventListener(event, function)`: 요소의 이벤트 리스너를 제거합니다.