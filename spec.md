# Oryn 1.0 공식 언어 명세서 (Language Specification)

이 문서는 **Oryn(오린) 1.0** 프로그래밍 언어의 어휘, 문법, 타입 시스템, 모듈 및 보안 권한, 비동기·예외 처리, 반응성 규칙, UI 선언, 스타일 시스템을 정의합니다.

## 1. 어휘 및 기본 구문 (Lexical & Syntax Rules)

* **파일 확장자**: `.oryn` (UTF-8 인코딩)

* **들여쓰기(Indentation)**: 블록은 콜론(`:`)으로 시작하고 **공백 2칸** 들여쓰기로 구분합니다. 탭(`\t`)은 공백 2칸으로 간주합니다.

* **문장 구분**: 세미콜론(`;`)을 사용하지 않으며 줄바꿈으로 문장을 구분합니다.

* **주석(Comment)**:

  * `#`부터 줄 끝까지 주석으로 처리합니다.

  * **예외**: 대괄호 스타일 `[...]` 내부의 `#` (예: `[bg:#1e293b]`)은 16진수 색상 코드로 해석하며 주석으로 처리하지 않습니다.

* **식별자(Identifier)**: 영문자 또는 밑줄(`_`)로 시작하며 영문자, 숫자, 밑줄을 포함할 수 있습니다.

  * `model`과 `part` 이름은 대문자(PascalCase)로 시작합니다. (예: `Post`, `NavBar`)

  * 변수, `state`, `fn` 이름은 소문자(snake_case)를 권장합니다. (예: `user_name`, `add_task`)

## 2. 파일 헤더, 모듈 시스템 및 보안 권한 (`oryn`, `link`, `pub`)

### 2.1 표준 영역 선언 및 권한 샌드박스 (`oryn`)

파일 최상단에 사용할 표준 영역을 쉼표로 구분해 선언합니다. UI(`ui`) 영역은 기본 내장이므로 생략할 수 있습니다.

**보안 및 최소 권한 규칙**: `oryn` 헤더는 단순한 가져오기 선언이 아니라 **해당 파일의 실행 권한 매니페스트** 역할을 합니다.

* `net`을 선언하지 않은 파일에서 `net.get()` 또는 `net.post()`를 호출하면 컴파일/실행 단계에서 차단됩니다.

* `store`를 선언하지 않은 파일에서 `@persist` 또는 `store.*`를 사용하면 차단됩니다.

* `ai`를 선언하지 않은 파일에서는 `ai.*` 호출이 차단됩니다.

```
oryn ai, net, store


```

### 2.2 외부 파일 연결 및 의존성 규칙 (`link`)

다른 `.oryn` 파일에 정의된 공개(`pub`) 요소를 가져올 때 사용합니다.

```
link "./parts/navbar.oryn"
link "./models/user.oryn"


```

**모듈 해석 및 순환 참조 규칙**:

* **상대 경로 강제**: `link`는 현재 파일 기준의 상대 경로(`./`, `../`)만 허용합니다.

* **단일 로드(싱글톤)**: 여러 파일에서 동일한 모듈을 중복 `link`하더라도 최초 1회만 평가·로드됩니다.

* **순환 참조 금지**: `A.oryn → B.oryn → A.oryn`처럼 순환 의존이 발생하면 컴파일 단계에서 즉시 에러를 발생시켜 차단합니다.

### 2.3 공개 제어 (`pub`)

다른 파일에서 `link`로 가져다 쓸 수 있도록 공개하려면 선언 앞에 `pub`을 붙입니다. `pub`이 없는 최상위 `model`, `part`, `fn`은 해당 파일 내부에서만 유효합니다.

```
pub model User:
  name: str
  role = "member"

pub part NavBar():
  row [slate p:10 r:12 g:8]:
    button "홈" [ghost] -> route = "/home"


```

## 3. 엄격한 타입 시스템 및 모델 (`model`)

### 3.1 기본 타입, 선택적 타입(`?`), 명시적 변환

Oryn은 초기값 기반 **타입 추론**을 지원하지만, 실행 시 타입 안정성을 위해 엄격한 타입 검사(Strict Typing)를 적용합니다.

| 타입 | 설명 | 리터럴 예시 | 
| ----- | ----- | ----- | 
| `num` | 정수 및 부동소수점 숫자 | `0`, `42`, `3.14` | 
| `str` | 문자열 (큰따옴표 또는 작은따옴표) | `"Oryn"`, `'안녕'` | 
| `bool` | 불리언 논리값 | `true`, `false` | 
| `list` / `list<T>` | 순서가 있는 가변 목록 | `["a", "b"]`, `[1, 2, 3]` | 
| `map` | 키-값 쌍 객체 | `{ name: "민수", age: 25 }` | 
| `T?` (`none`) | 값이 없을 수 있는 선택적(Optional) 타입 | `state user: User? = none` | 

**타입 변환 규칙**:

* **암묵적 형변환 금지**: `"10" + 5` 또는 `true + 1`처럼 서로 다른 타입 간 암묵적 연산은 허용하지 않습니다. (단, 문자열 보간 `"{num_val}"` 내부에서는 자동으로 문자열로 표현됩니다.)

* **명시적 변환 함수**: `to_str()`, `to_num()`, `to_bool()`을 사용해 명시적으로 변환합니다. `to_num()` 변환에 실패할 경우 예외(`TYPE_ERROR`)를 발생시킵니다.

```
raw = "42"
age = raw |> trim() |> to_num()
label = "나이: " + (age |> to_str())


```

### 3.2 제네릭 타입 (`list<T>`, `map<K, V>`)

컬렉션 타입은 원소 타입을 지정하는 제네릭 문법을 정식으로 지원합니다.

- **`list<T>`**: 모든 원소가 타입 `T`인 목록입니다. (`list<num>`, `list<Post>`, `list<str?>`)
- **`map<K, V>`**: 키가 타입 `K`, 값이 타입 `V`인 키-값 맵입니다. (`map<str, num>`, `map<str, User>`)
- **추론 및 필수 명시 규칙**: 초기 원소가 존재하면 타입을 자동 추론하지만, 빈 컬렉션(`[]`, `{}`)을 선언할 때는 반드시 제네릭 타입을 명시해야 합니다.

```text
state scores = [90, 85, 100]              # list<num>으로 자동 추론
state posts: list<Post> = []              # 빈 목록은 제네릭 명시 필수
state prices: map<str, num> = {}          # 빈 맵은 키·값 타입 명시 필수
```

### 3.3 복합 데이터 모델 (`model`)

구조화된 데이터를 정의할 때 사용합니다. 기본값을 지정할 수 있으며, 기본값이 있는 필드는 타입 추론을 지원합니다.

```
model Task:
  title: str
  priority = 1
  done = false


```

생성 시에는 이름 기반 인자를 사용합니다.

```
item = Task(title: "문서 작성", priority: 2)


```

## 4. 변수 선언 및 상태 반응성 (`state`, `fix`)

| 선언 방식 | 용도 | 화면 자동 갱신 | 재할당 | 
| ----- | ----- | ----- | ----- | 
| `state 이름 = 값` | 앱 전역 반응형 상태 | 가능 | 가능 | 
| `fix 이름 = 값` | 앱 전역 또는 블록 상수 | 불가 | 불가 | 
| `이름 = 값` | 함수·블록 내부 지역 변수 | 불가 | 가능 | 

### 4.1 타입 명시와 추론

초기값으로 타입이 명확할 때는 타입을 생략할 수 있으며, 빈 목록이나 선택적 타입(`none`)이 필요할 때만 `: 타입`을 표기합니다.

```
state count = 0                  # num으로 추론
state name = ""                  # str으로 추론
state items: list<Task> = []     # 제네릭 타입 명시
state current_user: User? = none # 선택적 타입 명시
fix max_items = 100              # 재할당 불가 상수


```

### 4.2 영구 저장 애노테이션 (`@persist`)

`state` 선언 끝에 `@persist`를 붙이면 앱 재시작 또는 새로고침 시 로컬 저장소에 상태를 자동 저장·복원합니다. (파일 상단에 `oryn store` 권한 선언 필수)

```
state theme_mode = "dark" @persist
state tasks: list<Task> = [] @persist


```

### 4.3 상태 변경 감지 및 반응성 규칙 (Reactivity)

1. **갱신 트리거 (직접·중첩 속성 포함)**: 반응형 갱신은 아래 연산이 실행될 때 자동으로 감지됩니다.
   - `state` 변수에 대한 직접 대입(`=`) 및 복합 대입(`+=`, `-=`, `*=`)
   - `state` 내부 **중첩 객체·목록 속성 변경** (`player.x += 260 * dt`, `posts[0].likes += 1`, `user.name = "민수"`)
   - 내장 컬렉션 변이 메서드 (`.push()`, `.remove_at()`, `.clear()`)
2. **게임 루프(`on tick`) 분리 갱신**: `on tick(dt):` 내부에서 변경된 2D/3D 게임 좌표(`player.x`, `star.y` 등)는 일반 UI DOM을 매 프레임 다시 그리지 않고 `canvas`/`scene` 그래픽 객체만 60fps로 직접 갱신합니다. 일반 UI(`title "점수: {score}"`)는 해당 UI가 참조하는 `state`(`score`)가 실제로 바뀔 때만 갱신됩니다.
3. **선택적 갱신 및 배치 처리**: 하나의 `fn` 블록 안에서 여러 `state`를 연속으로 수정할 경우, 매 줄마다 화면을 그리지 않고 함수(또는 이벤트 블록) 실행이 끝나는 시점에 **변경된 `state`를 참조하는 UI 노드만 모아서 일괄 갱신**합니다.
4. **상태 이름 보호 규칙**: 전역 `state`로 이미 선언된 이름과 동일한 이름으로 함수 내부에 새 지역변수를 선언할 수 없습니다. 함수 내부에서 `state` 변수에 대입하면 항상 전역 상태가 갱신됩니다.

## 5. 연산자 및 시그니처 기호

### 5.1 Oryn 시그니처 기호 4종

- **`->` (액션 화살표)**: `button "저장" -> save()` — 클릭 등 이벤트 발생 시 우측 문장 또는 블록(`->:`)을 실행합니다.
- **`<->` (양방향 바인딩)**: `input <-> query` — UI 입력값과 `state` 변수를 실시간으로 양방향 동기화합니다.
- **`?` (조건부 렌더링)**: `badge "인기" ? likes >= 10` — 줄 끝에 위치하며 우측 조건이 참일 때만 해당 UI 요소를 렌더링합니다.
- **`|>` (데이터 파이프)**: `s |> trim() |> upper()` — 좌측 평가 결과를 우측 함수의 첫 번째 인자로 전달합니다.

### 5.2 문자열 보간 (`{...}`)

문자열 리터럴 내부에 `{표현식}`을 넣어 값을 삽입합니다. 별도의 접두사(`f` 등)를 붙이지 않습니다.

```
text "총 {tasks.length}개의 할 일이 있습니다."
badge "합계: {price * count}원"


```

### 5.3 인라인 조건 표현식 (`if ... then ... else ...`)

줄 끝의 조건부 렌더링 `?`와 문법이 충돌하지 않도록, 값 계산식이나 문자열 보간 내부에서는 삼항 연산자 `? :` 대신 `if ... then ... else ...`를 사용합니다.

```
text "상태: {if done then '완료' else '진행 중'}"
discount = if is_vip then 0.2 else 0.0


```

### 5.4 기본 연산자

* **산술**: `+`, `-`, `*`, `/`, `%`

* **복합 대입**: `+=`, `-=`, `*=`

* **비교**: `==`, `!=`, `>`, `<`, `>=`, `<=`

* **논리**: `and`, `or`, `not`

## 6. 함수, 비동기 실행 모델, AI 계약 (`fn`, `@intent`, `wait`)

### 6.1 함수 정의 (`fn`)

반환값이 없는 함수는 `-> 반환타입`을 생략합니다. 반환값이 있을 때만 `-> 타입`을 표기합니다.

```
fn add(a: num, b: num) -> num:
  @intent "두 숫자를 더한 결과를 반환한다"
  return a + b

fn reset_form():
  @intent "입력 상태를 초기값으로 되돌린다"
  name = ""
  note = ""


```

### 6.2 AI 의도 계약 (`@intent`)

`@intent "..."`는 **선택 사항**(미작성 시 컴파일 에러 없음)이며, 외부 공개 함수(`pub fn`)와 AI 협업용 함수에서는 작성을 **강하게 권장**합니다(미작성 시 린트 경고 안내). 작성된 `@intent`는 사람에게는 문서 역할을, AI에게는 구현·리팩토링 시 반드시 유지해야 할 **동작 계약** 역할을 합니다.

### 6.3 비동기 실행 모델 (`wait`, `wait.all`)

Oryn은 별도의 `async` / `await` 키워드 구분 없이 **`wait` 단일 키워드**로 비동기를 통합합니다.

* **자동 비동기 승격**: 함수 본문 안에 `wait`가 1회 이상 등장하면 컴파일러가 해당 `fn`을 자동으로 비동기 함수로 분류합니다.

* **호출 시 `wait` 강제**: 비동기 함수를 호출해 반환값을 받거나 순차 실행을 보장하려면 호출부에서도 반드시 `wait`를 붙여야 합니다. (`wait` 누락 시 컴파일 에러)

* **병렬 실행 (`wait.all`)**: 여러 비동기 작업을 동시에 실행해 결과를 한꺼번에 받을 때는 `wait.all([...])`을 사용합니다.

```
fn fetch_dashboard(user_id: num):
  @intent "사용자 정보와 알림 목록을 병렬로 조회해 상태에 반영한다"
  loading = true
  results = wait.all([
    net.get("/api/users/{user_id}"),
    net.get("/api/alerts/{user_id}")
  ])
  user = results[0]
  alerts = results[1]
  loading = false


```

## 7. 제어문, 예외 처리, 생명주기 (`try / catch / throw`)

### 7.1 조건 분기 (`if / else`, `when`)

```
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

```
for item in items:
  text item

for item, idx in items:
  text "{idx + 1}. {item}"


```

### 7.3 예외 처리 (`try / catch / throw`)

명시적 예외 발생은 `throw`를 사용하며, `try / catch`로 포착합니다.

* `throw "메시지"` 또는 `throw Error(code: "코드", msg: "메시지")` 형식을 지원합니다.

* `catch err:` 블록에서 `err`는 항상 `code: str`과 `msg: str` 속성을 가집니다.

* `try` 블록 내부에서 발생한 비동기(`wait`) 오류도 동일하게 `catch`로 전달됩니다.

```
fn load_item(raw_id: str) -> map:
  @intent "ID를 검증하고 서버에서 항목을 조회한다"
  id = raw_id |> trim() |> to_num()
  if id <= 0:
    throw Error(code: "INVALID_ID", msg: "ID는 1 이상의 숫자여야 합니다")

  try:
    res = wait net.get("https://api.example.com/items/{id}")
    return res
  catch err:
    toast "조회 실패 ({err.code}): {err.msg}" [rose]
    throw err


```

### 7.4 생명주기 훅 (`on load`, `on change`)

```
on load:
  log "앱 시작"

on change route:
  log "페이지 이동: {route}"


```

## 8. 앱 구조, UI 컴포넌트 및 스타일 시스템

### 8.1 앱, 페이지, 부품 (`app`, `page`, `part`)

* `app "이름":` — 애플리케이션의 루트 블록입니다.

* `page "/경로":` — `state route` 값과 일치하는 페이지가 화면에 렌더링됩니다.

* `part 이름(매개변수):` — 재사용 가능한 UI 컴포넌트입니다.

```
part StatCard(label: str, val: num):
  card [slate p:14 r:12]:
    text label [muted]
    title "{val}" [size:22 bold]


```

### 8.2 레이아웃 및 컴포넌트 목록

| 분류 | 키워드 | 문법 예시 | 설명 | 
| ----- | ----- | ----- | ----- | 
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
| ----- | ----- | ----- | ----- | 
| 배경색 | `bg:<색>` 또는 프리셋 | `[bg:#1e293b]`, `[navy]`, `[slate]` | 배경색 지정 | 
| 버튼 테마 | 프리셋 | `[indigo]`, `[emerald]`, `[rose]`, `[amber]`, `[ghost]` | 버튼 색상 프리셋 | 
| 안쪽 여백 | `p:<px>` / `pad:<px>` | `[p:20]` | 패딩(px) | 
| 모서리 둥글기 | `r:<px>` / `round:<px>` | `[r:12]` | 테두리 반경(px) | 
| 자식 간격 | `g:<px>` / `gap:<px>` | `[g:8]` | 레이아웃 내부 간격(px) | 
| 글자 | `size:<px>`, `bold`, `muted`, `center` | `[size:22 bold]` | 글자 크기·굵기·색·정렬 | 
| 크기·열 | `full`, `cols:<n>` | `[full]`, `[cols:2]` | 너비 100%, 그리드 열 수 | 
| 입력 옵션 | `hint:"..."`, `min`, `max`, `step`, `label:"..."` | `[hint:"검색" min:0 max:10]` | 입력/슬라이더 전용 옵션 | 

## 9. 표준 내장 영역 및 파이프 함수

### 9.1 기본 파이프 및 형변환 함수 (`|>` 전역 사용)

* **문자열**: `trim()`, `upper()`, `lower()`, `words()`, `split(sep)`, `length()`, `reverse()`

* **목록·수치**: `sum()`, `avg()`, `min()`, `max()`, `sort()`, `unique()`, `round(n)`, `join(sep)`

* **명시적 형변환**: `to_str()`, `to_num()`, `to_bool()`

* **목록 변경 메서드**: `list.push(값)`, `list.remove_at(인덱스)`, `list.clear()`

* **디버그**: `log 표현식`

### 9.2 표준 영역별 함수 (헤더 권한 필요)

| 영역 | 필요 선언 | 주요 함수 | 설명 | 
| ----- | ----- | ----- | ----- | 
| `ai` | `oryn ai` | `ai.summarize(text)`, `ai.sentiment(text)`, `ai.keywords(text)`, `ai.ask(prompt)` | 텍스트 요약, 감정 분석, 키워드 추출, 질의 | 
| `net` | `oryn net` | `net.get(url)`, `net.post(url, body)` | HTTP GET/POST 비동기 통신 (`wait` 필수) | 
| `store` | `oryn store` | `@persist`, `store.save(key, val)`, `store.load(key)` | 영구 저장소 읽기/쓰기 | 
| `data` | `oryn data` | `data.parse_csv(str)`, `data.to_json(val)` | CSV/JSON 데이터 변환 | 
| `time` | `oryn time` | `time.now()`, `time.format(ts, fmt)`, `time.every(sec, fn)` | 현재 시각, 포맷팅, 주기 실행 | 
| `game` | `oryn game` | `canvas`(2D), `scene`(3D), `on tick(dt)`, `game.pressed(k)`, `game.hit` / `game.hit3d` | 실시간 2D/3D 게임 렌더링, 프레임 루프, 키보드·충돌 판정 | 

### 9.3 게임 영역 (`oryn game` — 2D & 3D)

실시간 2D 아케이드 게임(`canvas`)과 3D 공간 게임(`scene`)을 모두 작성할 수 있습니다. `oryn game` 권한을 선언하면 초당 60프레임 루프(`on tick(dt)`), 키보드 입력(`game.pressed`), 2D/3D 충돌 판정(`game.hit`, `game.hit3d`)이 활성화됩니다.

#### 2D 캔버스 (`canvas`)
- `canvas [w:600 h:400 bg:#0b1020 r:12]:` 내부에 `rect`, `circle`, `sprite`, `label`을 배치합니다.
- `game.hit(a, b)`로 두 2D 객체(`x`, `y`, `w`, `h`)의 충돌을 판별합니다.

#### 3D 씬 (`scene`) — 모델, 카메라, 조명, 애니메이션, 물리
- **씬 및 물리 월드**: `scene [w:600 h:400 bg:#0b1020 r:12 gravity:-9.8]:`로 3D 공간과 중력(`gravity`)을 선언합니다.
- **카메라 & 조명**:
  - `camera [pos:(0, 5, 8) look:(0, 0, 0) fov:60]` — 위치, 시선 대상, 시야각 지정
  - `light [type:"dir" pos:(5, 8, 5) intensity:1.2]` — 조명 종류(`"dir"`, `"point"`, `"ambient"`), 위치, 세기 지정
- **기본 도형 & 3D 모델**:
  - `cube`, `sphere`, `plane` 및 외부 에셋 `model3d "hero.glb"` 지원
  - 공통 속성: `[pos:(x, y, z) rot:(rx, ry, rz) scale:(sx, sy, sz) color:#hex]`
- **애니메이션**: `model3d`에 `[anim:"idle"]` 속성을 바인딩하거나 `game.play_anim(target, "jump")`로 애니메이션 클립을 전환합니다.
- **물리 및 충돌**: 객체에 `[physics:dynamic mass:1 bounce:0.3]` 또는 `[physics:static]`을 지정하며, `game.impulse(target, (0, 6, 0))`으로 물리 힘을 가하고 `game.hit3d(a, b)`로 3D 충돌을 판별합니다.

```text
oryn game

model Vec3:
  x = 0
  y = 0
  z = 0

app "Oryn 3D 큐브 탐험":
  state player = Vec3(x: 0, y: 0.5, z: 0)
  state coin = Vec3(x: 2, y: 0.5, z: -2)
  state spin = 0
  state score = 0

  on tick(dt):
    spin += 2.0 * dt
    if game.pressed("ArrowLeft"):
      player.x -= 4 * dt
    if game.pressed("ArrowRight"):
      player.x += 4 * dt
    if game.pressed("ArrowUp"):
      player.z -= 4 * dt
    if game.pressed("ArrowDown"):
      player.z += 4 * dt

    if game.hit3d(player, coin):
      score += 1
      coin.x = game.rand(-3, 3)
      coin.z = game.rand(-3, 3)

  page "/play":
    title "3D 점수: {score}" [size:20 bold]
    scene [w:640 h:420 bg:#0b1020 r:12]:
      camera [pos:(0, 5, 8) look:(0, 0, 0)]
      light [pos:(5, 8, 5) intensity:1.2]
      plane [pos:(0, 0, 0) scale:(10, 10, 1) color:#1e293b]
      cube [pos:(player.x, player.y, player.z) color:#6366f1]
      sphere [pos:(coin.x, coin.y, coin.z) rot:(0, spin, 0) color:#facc15]
```

## 10. 문법 금지 사항 (Anti-Patterns)

파서 일관성과 AI 코드 생성 정확도를 위해 아래 표현은 허용하지 않습니다.

1. 중괄호 코드 블록(`if (...) { ... }`) 및 HTML 닫는 태그(`</card>`) 사용 금지

2. 문장 끝 세미콜론(`;`) 사용 금지

3. 식 내부 삼항 연산자(`a ? b : c`) 사용 금지 (`if a then b else c` 사용)

4. 암묵적 타입 변환(`"10" + 5`) 금지 (`to_num()` / `to_str()` 명시 사용)

5. 전역 `state`와 같은 이름의 지역 변수 재선언 금지

6. `link` 간 순환 참조(`A → B → A`) 및 `oryn` 권한 선언 없는 영역(`net`, `store`, `ai`) 호출 금지