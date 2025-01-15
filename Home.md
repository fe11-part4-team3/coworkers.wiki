<br/>

## 팀 규칙
☎️ 연락 가능 시간
* 우재현 : 13시 - 04시
* 김관호 : 09시 - 02시
* 최주영 : 16시 - 05시
* 신휘철 : 09시 - 24시
* 양정화 : 11시 - 24시

💬 커뮤니케이션
* 적극적인 커뮤니케이션 하기
* 버그 또는 이슈 발생 시 팀원 전체에게 빠르게 공유하기
* 상대방을 배려하는 언행으로 부드럽게 말하기

📄 문서화
* 문서화 하는 습관화 하기
* js doc 사용하여, 문서화 하기
* (각자) 미리 안건 정리하여 회의 참석하기

⏰ 시간 엄수
* 일정 내에 작업을 완료 못할 경우 팀원에게 빠르게 공유하기

👨🏻‍💻 코드 작성
* SOLID 원칙 고려하기

<br/>

## 회의 룰
  - 회의 내용을 미리 정해놓고, 애자일 한 회의 하기
  - 10분동안 프로젝트 현황 공유하기
      - 어디까지 진행
      - 앞으로의 계획
  - 회의가 끝난 후 회의록 작성하기

<br/>

## PR 규칙
  - PR은 가장 작은 단위로 진행 => 추가 이슈 방지
  - PR 리뷰는 2명 이상 Approve 했을 경우 머지
      - 리뷰어는 평일 5일(고정 리뷰어 1명 지정), 그외 1명은 선착순 / 주말에는 자유
  - 모든 리뷰에 완료처리가 되어야 머지

<br/>

## 컨벤션

### 코드 컨벤션

**JSX 컴포넌트 🧩**
* 파스칼 케이스 사용
* 컴포넌트 종류에 따른 명명:
* 리스트: ...List (예: ProductList)
* 리스트 아이템: ...Item (예: ProductListItem)
* 기타: 핵심 명사 + 명사/요소 (예: PasswordInput, ItemAddForm)

**변수 📊**
* 카멜 케이스 사용
* 원시 변수: 값을 직관적으로 표현 (예: product, nameValue)
* 참조 변수: 원시 변수 + 's' (예: products, formValues)
* 중요 단어를 앞에 배치

**상수 🔒**
* 대문자와 언더스코어 사용
* 예: DEFAULT_VALUE, API_BASE_URL

**함수 🛠️**
* 카멜 케이스 사용
* 컴포넌트 함수는 function, 일반 함수는 화살표 함수 사용
* 명명 패턴: 동사 + 명사 + 명사/형용사
* 예: getProductItems(), setCommentContent(), checkInputValid()


### 네이밍 컨벤션

**핸들러 🔧**
* 카멜 케이스 사용
* 명명 패턴: handle + 이벤트 + 명사/형용사
* 예 : handleClickButton, handleSubmitForm

**TypeScript 관련 🔵**
* 인터페이스: I 접두사 + 파스칼 케이스 (예: IProduct)
* 타입: 파스칼 케이스 (예: ProductType)
* 제네릭: 대문자 한 글자 또는 설명적인 파스칼 케이스 (예: T, TData)
* 주로 사용하는 문자 : T(type) > U > V > W
* 특정 의미를 가진 문자 : K(Key), V(Value), E(Element), N(Number)

**Next.js App Router 특정 명명 🔷**
* 레이아웃 함수: Layout
* 페이지 함수: Page
* 로딩 UI: loading
* 에러 UI: error
* Not Found UI: notFound
* 라우트 핸들러 (API): GET, POST, PUT, DELETE 등 HTTP 메서드명


**이미지 파일 네이밍**

- icon-
- img-

### 커밋 컨벤션

**gitmoji 활용**

- [gitmoji 사용법](https://inpa.tistory.com/entry/GIT-%E2%9A%A1%EF%B8%8F-Gitmoji-%EC%82%AC%EC%9A%A9%EB%B2%95-Gitmoji-cli)


- 너무 많은 이모지를 모두 사용하려 한다기보다는, 자주 사용되는 이모지를 사용하며, 최대한 커밋의 내용에 크게 벗어나지 않는 선에서 이모지를 선택해 사용하면 좋을 듯 합니다.
- gitmoji를 사용한다 하더라도 커밋 컨벤션의 중요한 핵심은 **“다른사람이 봐도 쉽게 알 수 있도록 간략하게 적기”**
- 자주 사용하는 리스트

```jsx
⚡️ :zap: 성능 개선
💄 :lipstick: UI/스타일 파일 추가/수정
✨ :sparkles: 새 기능
📝 :memo: 문서 추가/수정
🐛 :bug: 버그 수정
🔥 :fire: 코드/파일 삭제
🚚 :truck: 리소스 이동, 이름 변경
📦 :package: 컴파일된 파일 추가/수정
🔨 :haer: 개발 스크립트 추가/수정
♻️ :recycle: 코드 리팩토링
```

- 예를 들어, 스크립트의 수정이 있었는데 💩 이모지를 사용하거나, 👽 이런 이모지를 사용하는 것은 금합니다(커밋의 내용과 너무 상반되는 이모지)

