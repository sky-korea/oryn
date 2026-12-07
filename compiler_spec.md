# Oryn 1.0 컴파일러 및 런타임 공식 기술 규격서 (Compiler & Engine Spec)

이 문서는 **Oryn 1.0**을 파싱, 타입 검사, 2D/3D 렌더링, HTML/JavaScript로 변환(트랜스파일)하는 컴파일러 및 에디터 엔진(Oryn Studio)을 구현하기 위한 공식 기술 규격입니다.

---

## 1. Lexer / Parser 공식 규격

### 1.1 Lexer 토큰 정의 (Token Types)
Lexer는 UTF-8 소스 코드를 줄 단위로 스캔하며 아래 토큰 스트림을 생성합니다.

| 토큰 | 패턴 / 규칙 | 예시 |
|---|---|---|
| `NEWLINE` | 줄바꿈 (`\r\n`은 `\n`으로 정규화) | `\n` |
| `INDENT` / `DEDENT` | 이전 줄 대비 공백 2칸 단위 증가/감소 | 들여쓰기 깊이 변화 |
| `KEYWORD` | 예약어 (`oryn`, `link`, `pub`, `model`, `app`, `state`, `fix`, `fn`, `wait`, `if`, `then`, `else`, `when`, `for`, `in`, `try`, `catch`, `throw`, `on`, `return`, `and`, `or`, `not`, `true`, `false`, `none`) | `state`, `fn` |
| `IDENT` | `[A-Za-z_][A-Za-z0-9_]*` | `user_name`, `Post` |
| `NUMBER` | `\d+(\.\d+)?` | `42`, `3.14` |
| `STRING` | `"..."` 또는 `'...'` (내부 `{...}` 보간 세그먼트 분리) | `"안녕 {name}"` |
| `STYLE_BLOCK` | UI 라인의 최상위 `[...]` 블록 (내부 `#`은 Hex 색상으로 보존) | `[navy p:20 bg:#1e293b]` |
| `OP_ARROW` | `->` (함수 반환타입 또는 UI 액션) | `->` |
| `OP_BIND` | `<->` (양방향 바인딩) | `<->` |
| `OP_PIPE` | `\|>` (데이터 파이프) | `\|>` |
| `OP_MATCH` | `=>` (`when` 분기 화살표) | `=>` |
| `OP_COND` | `?` (타입 접미사 `T?` 또는 줄 끝 조건부 렌더링) | `?` |
| `ANNOTATION` | `@intent`, `@persist` | `@intent` |

### 1.2 들여쓰기(Indentation) 및 주석 규칙
- **탭 처리**: 모든 탭(`\t`)은 줄 선두에서 공백 2칸(`"  "`)으로 변환합니다.
- **짝수 들여쓰기 강제**: 공백 수가 2의 배수가 아니면 `E101_INVALID_INDENT` 오류를 발생시킵니다.
- **빈 줄·주석 무시**: 공백만 있는 줄이나 `#` 주석만 있는 줄은 `INDENT`/`DEDENT` 계산에서 제외합니다.
- **주석 vs Hex 색상 분기**: `STYLE_BLOCK`(`[...]`) 및 `STRING` 내부의 `#`는 주석으로 처리하지 않으며, 그 외 위치의 `#`부터 줄 끝까지는 주석으로 폐기합니다.

### 1.3 핵심 EBNF 문법 요약

```text
Program       := HeaderStmt* LinkStmt* TopDecl* AppDecl?
HeaderStmt    := "oryn" Ident ("," Ident)* NEWLINE
LinkStmt      := "link" STRING NEWLINE
TopDecl       := "pub"? (ModelDecl | PartDecl | FnDecl)
AppDecl       := "app" STRING ":" NEWLINE INDENT AppItem* DEDENT
AppItem       := StateDecl | FixDecl | FnDecl | PartDecl | PageDecl | HookDecl

StateDecl     := "state" IDENT (":" TypeExpr)? "=" Expr "@persist"? NEWLINE
FnDecl        := "fn" IDENT "(" ParamList? ")" ("->" TypeExpr)? ":" NEWLINE INDENT IntentStmt? Stmt* DEDENT
PageDecl      := "page" STRING ":" NEWLINE INDENT UiNode* DEDENT
PartDecl      := "part" IDENT "(" ParamList? ")" ":" NEWLINE INDENT UiNode* DEDENT
HookDecl      := "on" ("load" | "change" IDENT | "tick" "(" IDENT ")") ":" NEWLINE INDENT Stmt* DEDENT

UiNode        := UiElement StyleBlock? ActionClause? CondClause? (":" NEWLINE INDENT UiNode* DEDENT)? NEWLINE
ActionClause  := "->" (Expr | Stmt | ":" NEWLINE INDENT Stmt* DEDENT)
CondClause    := "?" Expr
```

---

## 2. AST 구조 (Abstract Syntax Tree)

모든 AST 노드는 소스 위치 추적을 위해 `loc: { line: number; col: number }` 필드를 포함합니다.

```ts
export interface SourceLoc {
  line: number;
  col: number;
}

export interface ProgramNode {
  type: "Program";
  permissions: Array<"ai" | "net" | "store" | "data" | "time" | "game">;
  links: Array<{ path: string; loc: SourceLoc }>;
  models: ModelDeclNode[];
  parts: PartDeclNode[];
  functions: FnDeclNode[];
  app?: AppDeclNode;
}

export interface ModelDeclNode {
  type: "ModelDecl";
  isPub: boolean;
  name: string;
  fields: Array<{
    name: string;
    typeAnnotation?: TypeNode;
    defaultValue?: ExprNode;
    loc: SourceLoc;
  }>;
  loc: SourceLoc;
}

export interface StateDeclNode {
  type: "StateDecl";
  name: string;
  typeAnnotation?: TypeNode;
  initExpr: ExprNode;
  persist: boolean;
  loc: SourceLoc;
}

export interface FnDeclNode {
  type: "FnDecl";
  isPub: boolean;
  name: string;
  params: Array<{ name: string; typeAnnotation: TypeNode }>;
  returnType?: TypeNode;
  isAsync: boolean; // 본문에 WaitExpr 존재 시 true로 자동 승격
  intent?: string;
  body: StmtNode[];
  loc: SourceLoc;
}

export interface UiNode {
  type: "UiNode";
  kind:
    | "row" | "col" | "grid" | "card"
    | "title" | "text" | "badge" | "image" | "metric" | "bar"
    | "button" | "input" | "textarea" | "slider" | "toggle" | "toast" | "modal"
    | "canvas" | "rect" | "circle" | "sprite" | "label"
    | "scene" | "camera" | "light" | "cube" | "sphere" | "plane" | "model3d"
    | "part_call" | "for" | "when";
  args: ExprNode[];
  bindTarget?: string;           // <-> 바인딩 대상 state 이름
  styles: Record<string, string | number | boolean | number[]>;
  action?: StmtNode[] | ExprNode; // -> 액션
  condition?: ExprNode;          // ? 조건부 렌더링
  children: UiNode[];
  loc: SourceLoc;
}

export type TypeNode =
  | { kind: "primitive"; name: "num" | "str" | "bool" | "any" }
  | { kind: "model_ref"; name: string }
  | { kind: "list"; element: TypeNode }
  | { kind: "map"; key: TypeNode; value: TypeNode }
  | { kind: "optional"; inner: TypeNode };
```

---

## 3. 타입 검사 및 오류 코드 (Type Checker & Error Codes)

### 3.1 타입 검사 규칙
1. **타입 추론과 빈 컬렉션 강제**: `state x = 10`은 `num`으로 추론합니다. 단, 빈 목록 `[]`이나 빈 맵 `{}`은 추론 불가하므로 `: list<T>` 또는 `: map<K, V>` 명시가 필수입니다.
2. **엄격한 연산 검사**: `+` 연산은 `(num, num)` 또는 `(str, str)`만 허용합니다. `(str, num)` 혼합 연산은 컴파일 에러(`E302`)를 발생시킵니다.
3. **Optional 안전성**: `T?` 타입 변수에 접근하거나 메서드를 호출할 때는 `none` 체크(`if x != none:`) 없이 직접 속성 접근 시 경고 또는 `E304`를 발생시킵니다.
4. **비동기 전파 검사**: `isAsync === true`인 `fn`을 `wait` 없이 호출하면 `E203`을 발생시킵니다.
5. **상태 스코프 보호**: 전역 `state` 이름과 동일한 지역 변수 대입은 선언이 아닌 **상태 갱신**으로 해석하되, `fn` 매개변수 이름과 `state` 이름이 충돌할 경우 `E204`를 발생시킵니다.

### 3.2 표준 오류 코드표

| 코드 | 단계 | 이름 | 발생 조건 |
|---|---|---|---|
| `E101` | Lexer | `INVALID_INDENT` | 홀수 칸 들여쓰기 또는 잘못된 `DEDENT` 깊이 |
| `E102` | Parser | `UNEXPECTED_TOKEN` | 문법 규칙에 맞지 않는 토큰 또는 누락된 콜론(`:`) |
| `E103` | Parser | `FORBIDDEN_SYNTAX` | 중괄호 블록 `{ }`, 세미콜론 `;`, 삼항 연산자 `? :` 사용 |
| `E201` | Module | `CIRCULAR_LINK` | `link` 간 순환 참조 (`A -> B -> A`) 감지 |
| `E202` | Module | `PRIVATE_SYMBOL` | `pub`이 붙지 않은 외부 파일 심볼 참조 |
| `E203` | Async | `MISSING_WAIT` | 비동기 함수 또는 `net.*`/`ai.*` 호출 시 `wait` 누락 |
| `E204` | Scope | `STATE_SHADOWING` | `fn` 매개변수에 전역 `state`와 동일한 이름 사용 |
| `E301` | Type | `MISSING_GENERIC` | 빈 `[]` 또는 `{}` 선언 시 제네릭 타입(`list<T>`, `map<K,V>`) 누락 |
| `E302` | Type | `TYPE_MISMATCH` | 암묵적 형변환(`"10" + 5`) 또는 함수 인자/반환 타입 불일치 |
| `E303` | Type | `CONST_REASSIGN` | `fix` 상수에 값 재할당 시도 |
| `E401` | Security | `PERMISSION_DENIED` | 파일 상단 `oryn` 헤더에 선언하지 않은 영역(`net`, `store`, `ai`, `game`) 호출 |
| `E501` | Runtime | `TYPE_ERROR` | `to_num()` 등 명시적 형변환 실패 |
| `E502` | Runtime | `NETWORK_ERROR` | `net.get` / `net.post` 요청 실패 또는 타임아웃 (`try/catch`로 포착 가능) |

---

## 4. 3D 물리와 충돌 규격 (`oryn game` / Three.js)

### 4.1 좌표계 및 단위 규격
- **좌표계**: 오른손 좌표계(Right-handed Y-up: `+X` 오른쪽, `+Y` 위쪽, `+Z` 화면 앞쪽)를 사용합니다.
- **단위**: 길이 `1.0` = `1m`, 시간 `dt` = 초(seconds), 회전 `rot:(rx, ry, rz)` = 라디안(radian) 단위입니다.
- **프레임 상한**: `on tick(dt):`에 전달되는 `dt`는 탭 전환 시 물리 폭발을 막기 위해 `Math.min(rawDt, 0.05)`(최대 50ms)로 클램프합니다.

### 4.2 물리 속성 및 중력 시뮬레이션
- `scene [gravity:-9.8]` 선언 시 씬 전역 중력 가속도 `g = -9.8 m/s²`가 활성화됩니다. (기본값 `0`)
- **물리 바디 유형**:
  - `[physics:static]`: 고정 지형/바닥(`plane`, `cube` 등). 질량 무한대, 위치 이동 없음.
  - `[physics:dynamic mass:1 bounce:0.3]`: 중력, 속도, 충돌 반발(`bounce` `0.0 ~ 1.0`), `game.impulse(target, (vx, vy, vz))`의 영향을 받습니다.
- **적분 규칙**: 매 `tick(dt)`에서 `vy += gravity * dt`, `pos += vel * dt` 순서로 오일러(Semi-implicit Euler) 적분을 수행하고 정적 바닥/벽과 AABB 충돌 해소(Position Correction + 반발 계수 적용)를 수행합니다.

### 4.3 2D 및 3D 충돌 판정 규격
- **`game.hit(a, b)` (2D AABB)**: 두 객체가 `{ x, y, w, h }` 속성을 가지며, `a.x < b.x + b.w && a.x + a.w > b.x && a.y < b.y + b.h && a.y + a.h > b.y`일 때 `true`를 반환합니다. (`circle`은 외접 사각형 또는 중심 반지름 거리로 판정)
- **`game.hit3d(a, b)` (3D AABB / Sphere)**:
  - 객체 `a`, `b`의 중심 좌표 `(x, y, z)`와 크기(`scale` 또는 `size`, 기본 `1.0`)를 기준으로 각 축의 절반 크기 합보다 중심 거리가 작으면 `true`를 반환합니다.

---

## 5. GLB 모델 및 애니메이션 로딩 규칙

### 5.1 파일 경로 및 포맷
- `model3d "경로.glb" [pos:(x,y,z) scale:(s,s,s) anim:"idle"]` 형식을 사용합니다.
- 지원 포맷은 **glTF 2.0 바이너리(`.glb`)**를 표준으로 하며, Three.js `GLTFLoader`로 비동기 로드합니다.

### 5.2 캐싱, 폴백 및 리소스 해제
1. **메모리 캐시**: 동일한 `.glb` URL은 최초 1회만 네트워크에서 다운로드하고, 이후 복제 인스턴스는 `SkeletonUtils.clone()`으로 공유합니다.
2. **로딩 중 및 실패 폴백**: `.glb` 로딩 완료 전까지는 투명 바운딩 박스(또는 와이어프레임 큐브)를 유지하고, 로드 실패 시 `Console`에 경고를 남기며 앱 전체는 중단하지 않습니다.
3. **애니메이션 믹서 (`AnimationMixer`)**:
   - `[anim:"이름"]` 속성 변경 또는 `game.play_anim(target, "이름")` 호출 시 현재 클립에서 새 클립으로 `0.2초` 크로스페이드(`crossFadeTo`) 전환합니다.
   - `on tick(dt):` 마다 모든 활성 `AnimationMixer.update(dt)`를 자동 호출합니다.
4. **페이지 이탈 시 정리**: `page` 전환 또는 코드 재실행 시 이전 `scene`의 `Geometry`, `Material`, `Texture`, `WebGLRenderer`를 `dispose()`하여 GPU 메모리 누수를 방지합니다.

---

## 6. HTML 및 JavaScript 변환 규격 (Transpilation Target)

Oryn 1.0 코드를 독립 실행 가능한 단일 HTML 파일(`oryn_app.html`)로 내보낼 때 아래 변환 규칙을 따릅니다.

### 6.1 HTML 골격 및 런타임 번들
- 단일 `<html lang="ko">` 문서 안에 Tailwind CSS CDN(또는 인라인 스타일시트)과 Oryn 경량 런타임(`__oryn`), 그리고 변환된 앱 모듈을 `<script type="module">`로 내장합니다.
- `oryn game`이 선언되어 `scene` 노드가 존재할 때만 Three.js CDN 스크립트를 조건부로 포함합니다.

### 6.2 문법별 JS 변환 매핑표

| Oryn 1.0 구문 | 생성되는 JavaScript 코드 |
|---|---|
| `state count = 0 @persist` | `const __state = __reactive({ count: __loadPersist("count", 0) }, ["count"]);` |
| `fn add(a: num, b: num) -> num:` | `function add(a, b) { /* @intent: ... */ return a + b; }` |
| `fn load():` (내부 `wait` 포함) | `async function load() { ... }` |
| `res = wait net.get(url)` | `const res = await __oryn.net.get(url);` |
| `s \|> trim() \|> upper()` | `__oryn.pipe(s, ["trim", []], ["upper", []])` |
| `text "총 {n}개" ? n > 0` | `n > 0 ? __el("p", {}, \`총 \${n}개\`) : null` |
| `input <-> msg` | `__el("input", { value: __state.msg, oninput: e => { __state.msg = e.target.value; } })` |
| `button "확인" -> run()` | `__el("button", { onclick: () => run() }, "확인")` |
| `try: ... catch err:` | `try { ... } catch (__e) { const err = __oryn.normalizeError(__e); ... }` |

### 6.3 권한 샌드박스 런타임 강제
변환된 JS 코드 최상단에 `__oryn.grant(["ai", "store"])` 형태로 파일별 권한을 등록하며, 런타임 헬퍼(`__oryn.net`, `__oryn.store`, `__oryn.ai`, `__oryn.game`)는 호출 시 현재 권한 목록을 확인해 미허용 시 `E401_PERMISSION_DENIED` 예외를 발생시킵니다.
