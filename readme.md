# Oryn 1.0

**Oryn(오린, .oryn)**은 **사람이 읽고 쓰기 쉬우면서도 AI가 문법 오류 없이 정확하게 코드를 생성·수정할 수 있도록 설계된 웹·앱 중심 통합 프로그래밍 언어**입니다.

기존 웹 개발처럼 HTML(구조), CSS(스타일), JavaScript(동작)를 여러 파일과 문법으로 나누어 작성하는 대신, **들여쓰기 기반의 단일 문법** 안에 상태(`state`), 로직(`fn`), 데이터 모델(`model`), UI(`page`, `part`), 스타일(`[...]`)을 모두 통합했습니다.

---

## 핵심 특징

- **단일 통합 문법**: 닫는 태그(`</div>`), 중괄호 블록(`{ }`), 세미콜론(`;`) 없이 콜론(`:`)과 공백 2칸 들여쓰기만으로 구조와 로직을 표현합니다.
- **AI 의도 계약(`@intent`)**: 함수(`fn`) 내부에 `@intent "..."`를 선택적으로 명시해(공개 함수 `pub fn`은 권장) 사람에게는 문서 역할을, AI에게는 구현 시 지켜야 할 명확한 계약을 제공합니다.
- **Oryn 시그니처 기호 4종**:
  - `->` 이벤트 액션 연결 (`button "저장" [indigo] -> save()`)
  - `<->` 입력창과 상태의 양방향 바인딩 (`input <-> username`)
  - `?` 조건부 화면 표시 (`badge "완료" ? done`)
  - `|>` 왼쪽에서 오른쪽으로 흐르는 데이터 파이프라인 (`text |> trim() |> upper()`)
- **순수 Oryn 표준 영역**: 외부 언어 이름에 의존하지 않고 `oryn ai, net, store, game` 형태로 필요한 Oryn 표준 영역만 권한으로 선언해 웹·앱·2D/3D 게임까지 통합 작성합니다.

---

## 한눈에 보는 Oryn 1.0 예제

```text
oryn ai, store
link "./parts/navbar.oryn"

model Post:
  title: str
  likes = 0

app "오린 미니 블로그":
  state route = "/home"
  state draft = ""
  state posts: list<Post> = [] @persist
  state loading = false

  fn publish():
    @intent "작성한 글의 공백을 제거하고 AI 요약 후 목록에 추가한다"
    clean = draft |> trim()
    if clean == "":
      toast "내용을 입력하세요" [rose]
      return

    loading = true
    summary = wait ai.summarize(clean)
    posts.push(Post(title: summary))
    draft = ""
    loading = false
    toast "발행 완료!" [emerald]

  page "/home":
    NavBar()
    card [navy p:20 r:16]:
      title "새 글 쓰기" [size:22 bold]
      textarea <-> draft [hint:"여기에 자유롭게 적어보세요"]
      button "AI 요약 발행" [indigo] -> publish()
      text "처리 중..." [muted] ? loading

    for p, i in posts:
      card [slate p:14 r:12]:
        row [g:8]:
          text "{i + 1}. {p.title}" [bold]
          button "좋아요 {p.likes}" [ghost] -> p.likes += 1
```

---

## 저장소 문서 구성

| 파일 | 설명 |
|---|---|
| `README.md` | Oryn 1.0 프로젝트 개요 및 빠른 시작 안내 |
| `SPEC.md` | 어휘, 타입, 제어문, UI 컴포넌트, 스타일, 표준 라이브러리 전체를 정의한 공식 문법 명세서 |

---

## 사용 방법

1. **AI 기반 즉시 변환·실행**: `SPEC.md`의 문법 명세를 AI에게 제공한 뒤, 원하는 앱을 `.oryn`으로 작성해 달라고 요청하거나 작성한 `.oryn` 코드를 실행 가능한 HTML/웹 앱으로 변환해 바로 실행할 수 있습니다.
2. **컴파일러 / 전용 앱 확장**: `SPEC.md`의 파싱 규칙과 표준 영역 사양을 기반으로 CLI 컴파일러(`oryn build`)나 전용 데스크톱·웹 스튜디오를 구현할 수 있습니다.
