# Oryn 1.0 공식 언어 명세서 (Language Specification)

이 문서는 **Oryn(오린) 1.0** 프로그래밍 언어의 어휘, 문법, 타입 시스템, UI 선언, 스타일 규칙, 표준 영역을 정의합니다.

---

## 1. 어휘 및 기본 구문 (Lexical & Syntax Rules)

- **파일 확장자**: `.oryn` (UTF-8 인코딩)
- **들여쓰기(Indentation)**: 블록은 콜론(`:`)으로 시작하고 **공백 2칸** 들여쓰기로 구분합니다. 탭(`\t`)은 공백 2칸으로 간주합니다.
- **문장 구분**: 세미콜론(`;`)을 사용하지 않으며 줄바꿈으로 문장을 구분합니다.
- **주석(Comment)**:
  - `#`부터 줄 끝까지 주석으로 처리합니다.
  - **예외**: 대괄호 스타일 `[...]` 내부의 `#` (예: `[bg:#1e293b]`)은 16진수 색상 코드로 해석하며 주석으로 처리하지 않습니다.
- **식별자(Identifier)**: 영문자 또는 밑줄(`_`)로 시작하며 영문자, 숫자, 밑줄을 포함할 수 있습니다.
  - `model`과 `part` 이름은 대문자(PascalCase)로 시작합니다. (예: `Post`, `NavBar`)
  - 변수, `state`, `fn` 이름은 소문자(snake_case)를 권장합니다. (예: `user_name`, `add_task`)

---

## 2. 파일 헤더 및 모듈 시스템 (`oryn`, `link`, `pub`)

### 2.1 표준 영역 선언 (`oryn`)
파일 최상단에 사용할 표준 영역을 쉼표로 구분해 선언합니다. UI(`ui`) 영역은 기본 내장이므로 생략할 수 있습니다.

```text
oryn ai, net, store
```

### 2.2 외부 파일 연결 (`link`)
다른 `.oryn` 파일에 정의된 공개 요소를 가져올 때 사용합니다.

```text
link "./parts/navbar.oryn"
link "./models/user.oryn"
```

### 2.3 공개 제어 (`pub`)
다른 파일에서 `link`로 가져다 쓸 수 있도록 공개하려면 선언 앞에 `pub`을 붙입니다. `pub`이 없는 최상위 `model`, `part`, `fn`은 해당 파일 내부에서만 유효합니다.

```text
pub model User:
  name: str
  role = "member"

pub part NavBar():
  row [slate p:10 r:12 g:8]:
    button "홈" [ghost] -> route = "/home"
```

---

## 3. 데이터 타입 및 모델 (`model`)

### 3.1 기본 타입 5종

| 타입 | 설명 | 리터럴 예시 |
|---|---|---|
| `num` | 정수 및 부동소수점 숫자 | `0`, `42`, `3.14` |
| `str` | 문자열 (큰따옴표 또는 작은따옴표) | `"Oryn"`, `'안녕'` |
| `bool` | 불리언 논리값 | `true`, `false` |
| `list` / `list<T>` | 순서가 있는 가변 목록 | `["a", "b"]`, `[1, 2, 3]` |
| `map` | 키-값 쌍 객체 | `{ name: "민수", age: 25 }` |

### 3.2 복합 데이터 모델 (`model`)
구조화된 데이터를 정의할 때 사용합니다. 기본값을 지정할 수 있으며, 기본값이 있는 필드는 타입 추론을 지원합니다.

```text
model Task:
  title: str
  priority = 1
  done = false
```

생성 시에는 이름 기반 인자를 사용합니다.

```text
item = Task(title: "문서 작성", priority: 2)
```

---

## 4. 변수 선언 및 상태 관리 (`state`, `fix`)

| 선언 방식 | 용도 | 화면 자동 갱신 | 재할당 |
|---|---|---|---|
| `state 이름 = 값` | 앱 전역 반응형 상태 | 가능 | 가능 |
| `fix 이름 = 값` | 앱 전역 또는 블록 상수 | 불가 | 불가 |
| `이름 = 값` | 함수·블록 내부 지역 변수 | 불가 | 가능 |

### 4.1 타입 명시와 추론
초기값으로 타입이 명확할 때는 타입을 생략할 수 있으며, 빈 목록이나 엄격한 타입이 필요할 때만 `: 타입`을 표기합니다.

```text
state count = 0                  # num으로 추론
state name = ""                  # str으로 추론
state items: list<Task> = []     # 제네릭 타입 명시
fix max_items = 100              # 재할당 불가 상수
```

### 4.2 영구 저장 애노테이션 (`@persist`)
`state` 선언 끝에 `@persist`를 붙이면 앱 재시작 또는 새로고침 시 로컬 저장소에 상태를 자동 저장·복원합니다.

```text
state theme_mode = "dark" @persist
state tasks: list<Task> = [] @persist
```

### 4.3 상태 이름 보호 규칙
전역 `state`로 이미 선언된 이름과 동일한 이름으로 함수 내부에 새 지역변수를 선언할 수 없습니다. 함수 내부에서 `state` 변수에 대입하면 항상 전역 상태가 갱신됩니다.

---

## 5. 연산자 및 시그니처 기호

### 5.1 Oryn 시그니처 기호 4종

| 기호 | 이름 | 문법 예시 | 동작 설명 |
|---|---|---|---|
| `->` | 액션 화살표 | `button "저장" -> save()` | 클릭 등 이벤트 발생 시 우측 문장 또는 블록(`->:`) 실행 |
| `<->` | 양방향 바인딩 | `input <-> query` | UI 입력값과 `state` 변수를 실시간 양방향 동기화 |
| `?` | 조건부 렌더링 | `badge "인기" ? likes >= 10` | 줄 끝에 위치하며 우측 조건이 참일 때만 해당 UI 요소를 렌더링 |
| `\|>` | 데이터 파이프 | `s \|> trim() \|> upper()` | 좌측 평가 결과를 우측 함수의 첫 번째 인자로 전달 |

### 5.2 문자열 보간 (`{...}`)
문자열 리터럴 내부에 `{표현식}`을 넣어 값을 삽입합니다. 별도의 접두사(`f` 등)를 붙이지 않습니다.

```text
text "총 {tasks.length}개의 할 일이 있습니다."
badge "합계: {price * count}원"
```

### 5.3 인라인 조건 표현식 (`if ... then ... else ...`)
줄 끝의 조건부 렌더링 `?`와 문법이 충돌하지 않도록, 값 계산식이나 문자열 보간 내부에서는 삼항 연산자 `? :` 대신 `if ... then ... else ...`를 사용합니다.

```text
text "상태: {if done then '완료' else '진행 중'}"
discount = if is_vip then 0.2 else 0.0
```

### 5.4 기본 연산자
- **산술**: `+`, `-`, `*`, `/`, `%`
- **복합 대입**: `+=`, `-=`, `*=`
- **비교**: `==`, `!=`, `>`, `<`, `>=`, `<=`
- **논리**: `and`, `or`, `not`

---

## 6. 함수, 비동기, AI 계약 (`fn`, `@intent`, `wait`)

### 6.1 함수 정의 (`fn`)
반환값이 없는 함수는 `-> 반환타입`을 생략합니다. 반환값이 있을 때만 `-> 타입`을 표기합니다.

```text
fn add(a: num, b: num) -> num:
  @intent "두 숫자를 더한 결과를 반환한다"
  return a + b

fn reset_form():
  @intent "입력 상태를 초기값으로 되돌린다"
  name = ""
  note = ""
```

### 6.2 AI 의도 계약 (`@intent`)
`fn` 블록 첫 줄에 `@intent "..."`를 작성하면 사람에게는 문서 역할을, AI에게는 함수 구현·리팩토링 시 반드시 유지해야 할 **동작 계약** 역할을 합니다.

### 6.3 비동기 대기 (`wait`)
별도의 `async` 키워드 없이 함수 내부에서 시간이 걸리는 작업(`net.*`, `ai.*`) 앞에 `wait`를 붙여 동기 코드처럼 순차 실행합니다.

```text
fn fetch_profile(id: num):
  @intent "서버에서 사용자 프로필을 불러와 상태에 반영한다"
  loading = true
  profile = wait net.get("/api/users/{id}")
  loading = false
```

---

## 7. 제어문, 예외 처리, 생명주기

### 7.1 조건 분기 (`if / else`, `when`)

```text
if score >= 60:
  log "합격"
else:
  log "불합격"

when status:
  "ready"   => text "준비 완료"
  "running" => text "실행 중"
  else      => text "대기"
```

### 7.2 반복 (`for`)
로직 블록과 UI 블록 모두 동일한 `for` 문법을 사용합니다.

```text
for item in items:
  text item

for item, idx in items:
  text "{idx + 1}. {item}"
```

### 7.3 예외 처리 (`try / catch`)

```text
try:
  data = wait net.get("https://api.example.com/data")
catch err:
  toast "데이터를 불러오지 못했습니다" [rose]
```

### 7.4 생명주기 훅 (`on load`, `on change`)

```text
on load:
  log "앱 시작"

on change route:
  log "페이지 이동: {route}"
```

---

## 8. 앱 구조, UI 컴포넌트 및 스타일 시스템

### 8.1 앱, 페이지, 부품 (`app`, `page`, `part`)
- `app "이름":` — 애플리케이션의 루트 블록입니다.
- `page "/경로":` — `state route` 값과 일치하는 페이지가 화면에 렌더링됩니다.
- `part 이름(매개변수):` — 재사용 가능한 UI 컴포넌트입니다.

```text
part StatCard(label: str, val: num):
  card [slate p:14 r:12]:
    text label [muted]
    title "{val}" [size:22 bold]
```

### 8.2 레이아웃 및 컴포넌트 목록

| 분류 | 키워드 | 문법 예시 | 설명 |
|---|---|---|---|
| 컨테이너 | `row` | `row [g:10]:` | 자식 요소를 가로로 배치 |
| 컨테이너 | `col` | `col [g:8]:` | 자식 요소를 세로로 배치 |
| 컨테이너 | `grid` | `grid [cols:3 g:12]:` | 격자 열 배치 |
| 컨테이너 | `card` | `card [navy p:20 r:16]:` | 배경과 패딩이 있는 카드 박스 |
| 표시 | `title` | `title "제목" [size:24 bold]` | 제목 텍스트 |
| 표시 | `text` | `text "본문" [muted]` | 일반 텍스트 |
| 표시 | `badge` | `badge "NEW" ? is_new` | 상태 배지 |
| 표시 | `image` | `image url [r:12 full]` | 이미지 출력 |
| 표시 | `metric` | `metric "총합", total` | 지표 요약 카드 |
| 표시 | `bar` | `bar "진행률", cur, max: 100` | 진행률 막대 |
| 입력 | `button` | `button "확인" [indigo] -> submit()` | 클릭 버튼 (여러 줄 블록은 `->:`) |
| 입력 | `input` | `input <-> email [hint:"이메일"]` | 한 줄 텍스트 입력 |
| 입력 | `textarea` | `textarea <-> memo [hint:"내용"]` | 여러 줄 텍스트 입력 |
| 입력 | `slider` | `slider <-> vol [min:0 max:100 step:5]` | 범위 슬라이더 |
| 입력 | `toggle` | `toggle <-> dark [label:"다크모드"]` | 온/오프 토글 스위치 |
| 오버레이 | `toast` | `toast "저장됨" [emerald]` | 일시적 알림 메시지 |
| 오버레이 | `modal` | `modal "삭제 확인" ? open:` | 조건부 모달 팝업 |

### 8.3 대괄호 스타일 시스템 `[...]`
UI 요소 뒤에 `[...]`를 붙여 스타일을 지정합니다. 속성은 공백으로 구분하며 축약형과 전체형을 모두 지원합니다.

| 속성 | 축약형 | 예시 | 설명 |
|---|---|---|---|
| 배경색 | `bg:<색>` 또는 프리셋 | `[bg:#1e293b]`, `[navy]`, `[slate]` | 배경색 지정 |
| 버튼 테마 | 프리셋 | `[indigo]`, `[emerald]`, `[rose]`, `[amber]`, `[ghost]` | 버튼 색상 프리셋 |
| 안쪽 여백 | `p:<px>` / `pad:<px>` | `[p:20]` | 패딩(px) |
| 모서리 둥글기 | `r:<px>` / `round:<px>` | `[r:12]` | 테두리 반경(px) |
| 자식 간격 | `g:<px>` / `gap:<px>` | `[g:8]` | 레이아웃 내부 간격(px) |
| 글자 | `size:<px>`, `bold`, `muted`, `center` | `[size:22 bold]` | 글자 크기·굵기·색·정렬 |
| 크기·열 | `full`, `cols:<n>` | `[full]`, `[cols:2]` | 너비 100%, 그리드 열 수 |
| 입력 옵션 | `hint:"..."`, `min`, `max`, `step`, `label:"..."` | `[hint:"검색" min:0 max:10]` | 입력/슬라이더 전용 옵션 |

---

## 9. 표준 내장 영역 및 파이프 함수

### 9.1 기본 파이프 함수 (`|>` 전역 사용)
- **문자열**: `trim()`, `upper()`, `lower()`, `words()`, `split(sep)`, `length()`, `reverse()`
- **목록·수치**: `sum()`, `avg()`, `min()`, `max()`, `sort()`, `unique()`, `round(n)`, `join(sep)`
- **목록 변경 메서드**: `list.push(값)`, `list.remove_at(인덱스)`
- **디버그**: `log 표현식`

### 9.2 표준 영역별 함수

| 영역 | 주요 함수 | 설명 |
|---|---|---|
| `ai` | `ai.summarize(text)`, `ai.sentiment(text)`, `ai.keywords(text)`, `ai.ask(prompt)` | 텍스트 요약, 감정 분석, 키워드 추출, 질의 |
| `net` | `net.get(url)`, `net.post(url, body)` | HTTP GET/POST 비동기 통신 (`wait`와 함께 사용) |
| `store` | `@persist`, `store.save(key, val)`, `store.load(key)` | 영구 저장소 읽기/쓰기 |
| `data` | `data.parse_csv(str)`, `data.to_json(val)` | CSV/JSON 데이터 변환 |
| `time` | `time.now()`, `time.format(ts, fmt)`, `time.every(sec, fn)` | 현재 시각, 포맷팅, 주기 실행 |

---

## 10. 문법 금지 사항 (Anti-Patterns)

파서 일관성과 AI 코드 생성 정확도를 위해 아래 표현은 허용하지 않습니다.

1. 중괄호 코드 블록(`if (...) { ... }`) 및 HTML 닫는 태그(`</card>`) 사용 금지
2. 문장 끝 세미콜론(`;`) 사용 금지
3. 식 내부 삼항 연산자(`a ? b : c`) 사용 금지 (`if a then b else c` 사용)
4. 전역 `state`와 같은 이름의 지역 변수 재선언 금지
5. `fn` 블록 내 `wait` 호출 시 별도 콜백 중첩 금지
