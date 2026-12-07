# Oryn 1.0 공식 테스트 스위트 (32 Cases)

파서, 검증기(권한·타입·모듈), 런타임, 2D/3D 게임 엔진, HTML/JS 변환기의 정확도를 검증하기 위한 **32개의 공식 테스트 예제**입니다. (정상 통과 테스트 22개 + 오류 검출 테스트 10개)

---

## A. 어휘 및 기본 구문 (4개)

### T01. 기본 앱 선언 및 2칸 들여쓰기
```text
app "Hello Oryn":
  state msg = "안녕하세요"
  page "/home":
    title msg [size:24 bold]
```
- **기대 결과**: 통과 (`msg`는 `str`로 추론, `/home` 페이지 렌더링)

### T02. 주석(`#`)과 스타일 내 Hex 색상(`#hex`) 분리
```text
app "Color Test": # 앱 주석
  page "/home":
    # 아래 카드는 다크 네이비 배경
    card [bg:#1e293b p:16 r:12]:
      text "색상 테스트"
```
- **기대 결과**: 통과 (`bg` 스타일 값이 `#1e293b`로 보존되고 `# 앱 주석`만 무시됨)

### T03. 문자열 보간과 인라인 조건식 (`if ... then ... else ...`)
```text
app "Inline Cond":
  state done = true
  state count = 3
  page "/home":
    text "상태: {if done then '완료' else '진행'} ({count}건)"
```
- **기대 결과**: 통과 (`"상태: 완료 (3건)"` 출력)

### T04. [오류] 금지 문법 사용 (`{ }`, `;`, 삼항 `? :`)
```text
app "Bad Syntax":
  fn test(): {
    x = 10;
    y = x > 5 ? 1 : 0
  }
```
- **기대 결과**: `E103_FORBIDDEN_SYNTAX` 오류 발생

---

## B. 파일 헤더, 보안 권한, 모듈 (`oryn`, `link`, `pub`) (5개)

### T05. `oryn` 권한 선언 후 `net` / `store` 정상 사용
```text
oryn net, store

app "Perm OK":
  state token = "" @persist
  fn sync():
    res = wait net.get("https://api.example.com/ping")
    token = res.token
```
- **기대 결과**: 통과

### T06. [오류] `oryn net` 미선언 상태에서 `net.get()` 호출
```text
oryn store

app "Perm Fail Net":
  fn load():
    data = wait net.get("https://api.example.com/data")
```
- **기대 결과**: `E401_PERMISSION_DENIED` 오류 발생

### T07. [오류] `oryn store` 미선언 상태에서 `@persist` 사용
```text
app "Perm Fail Store":
  state count = 0 @persist
```
- **기대 결과**: `E401_PERMISSION_DENIED` 오류 발생

### T08. `pub` 심볼 및 `link` 상대 경로 가져오기
```text
# 파일: ./parts/badge.oryn
pub part StatusBadge(label: str):
  badge label [emerald]

# 파일: ./main.oryn
link "./parts/badge.oryn"

app "Module OK":
  page "/home":
    StatusBadge("정상")
```
- **기대 결과**: 통과

### T09. [오류] `link` 순환 참조 및 비공개 심볼 접근
```text
# a.oryn -> link "./b.oryn"
# b.oryn -> link "./a.oryn"
```
- **기대 결과**: `E201_CIRCULAR_LINK` 오류 발생 (또한 `pub` 없는 심볼 호출 시 `E202_PRIVATE_SYMBOL` 발생)

---

## C. 타입 시스템, 제네릭, 모델, 상수 (6개)

### T10. 제네릭 `list<T>` 및 `map<K, V>` 명시 선언
```text
model User:
  name: str
  score = 0

app "Generics":
  state users: list<User> = []
  state dict: map<str, num> = {}
```
- **기대 결과**: 통과

### T11. [오류] 빈 목록/맵에 제네릭 타입 누락
```text
app "Missing Generic":
  state items = []
```
- **기대 결과**: `E301_MISSING_GENERIC` 오류 발생

### T12. 명시적 형변환 (`to_num`, `to_str`, `to_bool`)
```text
app "Cast OK":
  fn calc(raw: str) -> str:
    n = raw |> trim() |> to_num()
    return (n * 2) |> to_str()
```
- **기대 결과**: `calc(" 21 ")` 호출 시 `"42"` 반환

### T13. [오류] 암묵적 형변환 시도 (`str + num`)
```text
app "Bad Cast":
  fn bad() -> str:
    return "점수: " + 100
```
- **기대 결과**: `E302_TYPE_MISMATCH` 오류 발생 (`"{100}"` 보간 또는 `to_str()` 필요)

### T14. 선택적 타입(`T?` / `none`) 및 `fix` 상수
```text
app "Optional & Fix":
  fix limit = 10
  state nickname: str? = none
  page "/home":
    text "닉네임 없음" ? nickname == none
    text "닉네임: {nickname}" ? nickname != none
```
- **기대 결과**: 통과

### T15. [오류] `fix` 상수 재할당 및 `state` 이름 섀도잉
```text
app "Const & Shadow":
  fix pi = 3.14
  state total = 0
  fn broken(total: num):
    pi = 3.1415
```
- **기대 결과**: `E204_STATE_SHADOWING` 및 `E303_CONST_REASSIGN` 오류 발생

---

## D. 함수, 비동기(`wait`), 예외 처리(`try / catch / throw`) (5개)

### T16. `fn`과 선택적 `@intent` 동작
```text
app "Intent Optional":
  fn double(x: num) -> num:
    return x * 2

  fn triple(x: num) -> num:
    @intent "입력값의 3배를 반환한다"
    return x * 3
```
- **기대 결과**: 두 함수 모두 정상 컴파일 통과

### T17. `wait` 자동 비동기 승격 및 `wait.all` 병렬 호출
```text
oryn net

app "Async Parallel":
  state a = ""
  state b = ""
  fn load_both():
    @intent "두 엔드포인트를 병렬로 조회한다"
    res = wait.all([
      net.get("https://api.example.com/a"),
      net.get("https://api.example.com/b")
    ])
    a = res[0].title
    b = res[1].title
```
- **기대 결과**: 통과 (`load_both`는 자동으로 `async` 함수로 컴파일됨)

### T18. [오류] 비동기 함수 호출 시 `wait` 누락
```text
oryn net

app "Missing Wait":
  fn fetch_one() -> map:
    return wait net.get("https://api.example.com/1")
  fn caller():
    item = fetch_one()
```
- **기대 결과**: `E203_MISSING_WAIT` 오류 발생

### T19. `try / catch / throw` 커스텀 에러 코드 처리
```text
app "Error Handling":
  state err_msg = ""
  fn validate(age: num):
    try:
      if age < 0:
        throw Error(code: "NEG_AGE", msg: "나이는 0 이상이어야 합니다")
    catch err:
      err_msg = "{err.code}: {err.msg}"
```
- **기대 결과**: `validate(-5)` 실행 시 `err_msg`가 `"NEG_AGE: 나이는 0 이상이어야 합니다"`로 설정됨

### T20. `when` 패턴 분기 및 `for` 인덱스 반복
```text
app "Control Flow":
  state grade = 85
  state logs: list<str> = ["시작", "완료"]
  page "/home":
    when grade:
      >= 90 => badge "A" [emerald]
      >= 80 => badge "B" [indigo]
      else  => badge "C" [slate]
    for item, idx in logs:
      text "{idx + 1}. {item}"
```
- **기대 결과**: 통과 (`B` 배지와 `1. 시작`, `2. 완료` 렌더링)

---

## E. 반응성, UI 컴포넌트, 파이프라인 (6개)

### T21. 중첩 객체 속성 반응성 갱신
```text
model Profile:
  name: str
  likes = 0

app "Nested State":
  state me = Profile(name: "오린", likes: 0)
  page "/home":
    title "{me.name} ({me.likes})"
    button "+1" [indigo] -> me.likes += 1
```
- **기대 결과**: 버튼 클릭 시 `me.likes` 증가 및 제목 즉시 재렌더링

### T22. 양방향 바인딩(`<->`) 및 파이프라인(`|>`)
```text
app "Bind & Pipe":
  state keyword = ""
  page "/home":
    input <-> keyword [hint:"검색어 입력"]
    text "대문자: {keyword |> trim() |> upper()}" ? keyword != ""
```
- **기대 결과**: 입력창 타이핑 즉시 공백 제거 후 대문자 변환 텍스트 표시

### T23. 멀티 페이지(`page`) 및 `->:` 다중 줄 액션 블록
```text
app "Multi Page":
  state route = "/a"
  state count = 0
  page "/a":
    button "B로 이동" [indigo] ->:
      count += 1
      route = "/b"
  page "/b":
    title "페이지 B (이동 횟수: {count})"
    button "뒤로" [ghost] -> route = "/a"
```
- **기대 결과**: `/a`에서 클릭 시 `count`가 `1`이 되고 `/b` 페이지로 전환

### T24. 모달(`modal`), 토스트(`toast`), 슬라이더(`slider`), 토글(`toggle`)
```text
app "Rich UI":
  state open_modal = false
  state volume = 50
  state dark = true
  page "/home":
    slider <-> volume [min:0 max:100 step:5 label:"음량"]
    toggle <-> dark [label:"다크모드"]
    button "팝업 열기" [indigo] -> open_modal = true
    modal "알림" ? open_modal:
      text "현재 음량: {volume}"
      button "닫기" [emerald] ->:
        open_modal = false
        toast "확인 완료" [emerald]
```
- **기대 결과**: 통과

### T25. 생명주기 훅 (`on load`, `on change`)
```text
app "Lifecycle":
  state route = "/home"
  on load:
    log "초기화 완료"
  on change route:
    log "경로 변경 -> {route}"
```
- **기대 결과**: 앱 시작 시 및 `route` 변경 시 콘솔 로그 출력

### T26. 배열 파이프 통계(`unique`, `sort`, `avg`, `round`)
```text
app "Data Pipe":
  state nums: list<num> = [10, 20, 20, 30]
  fn mean() -> num:
    return nums |> unique() |> avg() |> round(1)
```
- **기대 결과**: `mean()` 호출 시 `20` 반환

---

## F. 2D & 3D 게임, 물리, GLB 모델 (`oryn game`) (6개)

### T27. 2D 캔버스 루프(`on tick`) 및 충돌(`game.hit`)
```text
oryn game

model Box:
  x: num
  y: num
  w = 30
  h = 30

app "2D Collision":
  state a = Box(x: 100, y: 100)
  state b = Box(x: 110, y: 110)
  state hit_flag = false
  on tick(dt):
    if game.hit(a, b):
      hit_flag = true
  page "/play":
    canvas [w:400 h:300 bg:#0b1020]:
      rect a [bg:#6366f1]
      rect b [bg:#f43f5e]
      label "충돌!" [center] ? hit_flag
```
- **기대 결과**: 첫 프레임에서 `hit_flag`가 `true`로 바뀌며 `"충돌!"` 라벨 표시

### T28. 3D 씬, 카메라, 조명, 기본 도형 회전
```text
oryn game

app "3D Basic":
  state angle = 0
  on tick(dt):
    angle += 1.5 * dt
  page "/play":
    scene [w:600 h:400 bg:#0b1020]:
      camera [pos:(0, 4, 6) look:(0, 0, 0) fov:60]
      light [type:"dir" pos:(5, 8, 5) intensity:1.2]
      plane [pos:(0, 0, 0) scale:(8, 8, 1) color:#1e293b]
      cube [pos:(0, 1, 0) rot:(0, angle, 0) color:#6366f1]
```
- **기대 결과**: 통과 (60fps로 큐브 Y축 회전, 일반 DOM 재렌더링 없음)

### T29. 3D 물리 중력, 바운스 및 `game.impulse` 점프
```text
oryn game

model Ball:
  x = 0
  y = 5
  z = 0

app "3D Physics":
  state ball = Ball()
  on tick(dt):
    if game.pressed("Space"):
      game.impulse(ball, (0, 6, 0))
  page "/play":
    scene [w:600 h:400 bg:#0b1020 gravity:-9.8]:
      camera [pos:(0, 4, 10) look:(0, 1, 0)]
      light [type:"ambient" intensity:0.8]
      plane [pos:(0, 0, 0) scale:(12, 12, 1) color:#334155 physics:static]
      sphere ball [pos:(ball.x, ball.y, ball.z) color:#facc15 physics:dynamic mass:1 bounce:0.5]
```
- **기대 결과**: 공이 중력으로 떨어져 바닥에서 `0.5` 탄성으로 튕기고 `Space` 입력 시 위로 점프

### T30. GLB 3D 모델 로딩 및 애니메이션 클립 전환
```text
oryn game

model Hero:
  x = 0
  y = 0
  z = 0
  anim = "idle"

app "GLB Hero":
  state hero = Hero()
  on tick(dt):
    if game.pressed("ArrowUp"):
      hero.z -= 3 * dt
      game.play_anim(hero, "run")
    else:
      game.play_anim(hero, "idle")
  page "/play":
    scene [w:640 h:420 bg:#0b1020]:
      camera [pos:(0, 3, 6) look:(0, 1, 0)]
      light [type:"dir" pos:(4, 6, 4) intensity:1.2]
      model3d "assets/hero.glb" [pos:(hero.x, hero.y, hero.z) anim:hero.anim]
```
- **기대 결과**: 통과 (`hero.glb` 비동기 로드, `ArrowUp` 입력 시 `"run"` 클립으로 0.2초 크로스페이드 전환)

### T31. [오류] `oryn game` 미선언 상태에서 `scene` 또는 `on tick` 사용
```text
app "Game Perm Error":
  on tick(dt):
    log dt
```
- **기대 결과**: `E401_PERMISSION_DENIED` 오류 발생

### T32. [오류] `on tick` 내부에서 암묵적 형변환 사용
```text
oryn game

app "Tick Type Error":
  state label_txt = ""
  state frame = 0
  on tick(dt):
    frame += 1
    label_txt = "Frame: " + frame
```
- **기대 결과**: `E302_TYPE_MISMATCH` 오류 발생 (`"Frame: {frame}"` 사용 필요)
