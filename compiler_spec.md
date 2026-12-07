Oryn 1.0 컴파일러 및 런타임 공식 기술 규격서 (Compiler & Engine Spec)이 문서는 Oryn 1.0을 파싱, 타입 검사, 2D/3D 렌더링, HTML/JavaScript로 변환(트랜스파일)하는 컴파일러 및 에디터 엔진(Oryn Studio)을 구현하기 위한 공식 기술 규격입니다.1. Lexer / Parser 공식 규격1.1 Lexer 토큰 정의 (Token Types)Lexer는 UTF-8 소스 코드를 줄 단위로 스캔하며 아래 토큰 스트림을 생성합니다.토큰패턴 / 규칙예시NEWLINE줄바꿈 (\r\n은 \n으로 정규화)\nINDENT / DEDENT이전 줄 대비 공백 2칸 단위 증가/감소들여쓰기 깊이 변화KEYWORD예약어 (oryn, link, pub, model, app, state, fix, fn, wait, if, then, else, when, for, in, try, catch, throw, on, return, and, or, not, true, false, none)state, fnIDENT[A-Za-z_][A-Za-z0-9_]*user_name, PostNUMBER\d+(\.\d+)?42, 3.14STRING"..." 또는 '...' (내부 {...} 보간 세그먼트 분리)"안녕 {name}"STYLE_BLOCKUI 라인의 최상위 [...] 블록 (내부 #은 Hex 색상으로 보존)[navy p:20 bg:#1e293b]OP_ARROW-> (함수 반환타입 또는 UI 액션)->OP_BIND<-> (양방향 바인딩)<->OP_PIPE|> (데이터 파이프)|>OP_MATCH=> (when 분기 화살표)=>OP_COND? (타입 접미사 T? 또는 줄 끝 조건부 렌더링)?ANNOTATION@intent, @persist@intent1.2 들여쓰기(Indentation) 및 주석 규칙탭 처리: 모든 탭(\t)은 줄 선두에서 공백 2칸("  ")으로 변환합니다.짝수 들여쓰기 강제: 공백 수가 2의 배수가 아니면 E101_INVALID_INDENT 오류를 발생시킵니다.빈 줄·주석 무시: 공백만 있는 줄이나 # 주석만 있는 줄은 INDENT/DEDENT 계산에서 제외합니다.주석 vs Hex 색상 분기: STYLE_BLOCK([...]) 및 STRING 내부의 #는 주석으로 처리하지 않으며, 그 외 위치의 #부터 줄 끝까지는 주석으로 폐기합니다.1.3 핵심 EBNF 문법 요약Program       := HeaderStmt* LinkStmt* TopDecl* AppDecl?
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
2. AST 구조 (Abstract Syntax Tree)모든 AST 노드는 소스 위치 추적을 위해 loc: { line: number; col: number } 필드를 포함합니다.export interface SourceLoc {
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
3. 타입 검사 및 오류 코드 (Type Checker & Error Codes)3.1 타입 검사, none 전파, 컬렉션 세부 규칙타입 추론과 빈 컬렉션 강제: state x = 10은 num으로 추론합니다. 단, 빈 목록 []이나 빈 맵 {}은 추론 불가하므로 : list<T> 또는 : map<K, V> 명시가 필수입니다(E301).목록(list<T>)과 맵(map<K, V>) 세부 규칙:list<T>의 모든 원소는 단일 타입 T와 일치해야 하며, 서로 다른 타입 혼용 시 E302를 발생시킵니다. (혼합이 필요하면 list<any> 명시)list[idx]의 인덱스는 반드시 num이어야 하며, 반환 타입은 T입니다. 런타임에 범위를 벗어나면 E503_INDEX_OUT_OF_BOUNDS 예외를 발생시킵니다.map<K, V>의 키 타입 K는 str 또는 num만 허용합니다. 키 조회 m[key]는 키가 존재하지 않을 수 있으므로 항상 V? (Optional) 타입을 반환합니다.none 전파 및 비교 규칙:none은 ==, != 비교만 허용됩니다(none == none은 true). none과 num/str 간 크기 비교(<, >, <=, >=) 및 산술 연산은 컴파일 에러(E302)입니다.T? 타입에 직접 . 속성 접근을 하면 E304_UNSAFE_OPTIONAL을 발생시킵니다. 반드시 if x != none: 분기 내부에서 사용하거나 안전 전파 연산자 x?.field (결과 FieldType?)와 기본값 병합 x?.field ?? 기본값을 사용해야 합니다.엄격한 연산 검사: + 연산은 (num, num) 또는 (str, str)만 허용합니다. (str, num) 혼합 연산은 컴파일 에러(E302)를 발생시킵니다.비동기 전파, 오류 및 취소 규칙:isAsync === true인 fn을 wait 없이 호출하면 E203을 발생시킵니다.wait 실행 중 page 전환 또는 앱 재실행으로 컨텍스트가 종료되면 런타임이 내부 AbortController를 호출해 대기 중인 net.* 요청을 자동 취소하며, 취소된 작업은 상태를 변경하지 않고 조용히 종료됩니다.wait.all([...])은 Fail-fast 방식으로 동작해, 하나라도 실패하면 나머지 대기 작업을 즉시 취소하고 해당 오류를 가장 가까운 try / catch로 전파합니다.상태 스코프 보호: 전역 state 이름과 동일한 지역 변수 대입은 선언이 아닌 상태 갱신으로 해석하되, fn 매개변수 이름과 state 이름이 충돌할 경우 E204를 발생시킵니다.3.2 표준 오류 코드표코드단계이름발생 조건E101LexerINVALID_INDENT홀수 칸 들여쓰기 또는 잘못된 DEDENT 깊이E102ParserUNEXPECTED_TOKEN문법 규칙에 맞지 않는 토큰 또는 누락된 콜론(:)E103ParserFORBIDDEN_SYNTAX중괄호 블록 { }, 세미콜론 ;, 삼항 연산자 ? : 사용E201ModuleCIRCULAR_LINKlink 간 순환 참조 (A -> B -> A) 감지E202ModulePRIVATE_SYMBOLpub이 붙지 않은 외부 파일 심볼 참조E203AsyncMISSING_WAIT비동기 함수 또는 net.*/ai.* 호출 시 wait 누락E204ScopeSTATE_SHADOWINGfn 매개변수에 전역 state와 동일한 이름 사용E301TypeMISSING_GENERIC빈 [] 또는 {} 선언 시 제네릭 타입(list<T>, map<K,V>) 누락E302TypeTYPE_MISMATCH암묵적 형변환("10" + 5) 또는 함수 인자/반환 타입 불일치E303TypeCONST_REASSIGNfix 상수에 값 재할당 시도E304TypeUNSAFE_OPTIONALnone 검사나 ?. 없이 T? 타입 직접 접근E401SecurityPERMISSION_DENIED파일 상단 oryn 헤더에 선언하지 않은 영역(net, store, ai, game) 호출E501RuntimeTYPE_ERRORto_num() 등 명시적 형변환 실패E502RuntimeNETWORK_ERRORnet.get / net.post 요청 실패 또는 타임아웃 (try/catch로 포착 가능)E503RuntimeINDEX_OUT_OF_BOUNDSlist[idx] 접근 시 유효 범위를 벗어난 인덱스 참조4. 3D 물리와 충돌 규격 (oryn game / Three.js)4.1 좌표계 및 단위 규격좌표계: 오른손 좌표계(Right-handed Y-up: +X 오른쪽, +Y 위쪽, +Z 화면 앞쪽)를 사용합니다.단위: 길이 1.0 = 1m, 시간 dt = 초(seconds), 회전 rot:(rx, ry, rz) = 라디안(radian) 단위입니다.plane 기본 방향 (수평 바닥): Y-up 좌표계에서 plane은 기본 회전 없이도 XZ 평면(법선 벡터 +Y, 위쪽을 바라보는 수평 바닥)으로 배치됩니다(scale:(sx, sz, 1)의 첫 두 값이 X·Z 너비/깊이). 세로 벽이 필요할 때는 rot로 회전시킵니다.시간 간격 상한(Delta Time Clamp): on tick(dt):에 전달되는 dt는 브라우저 탭 전환 등으로 큰 시간 공백이 생겼을 때 물리 계산이 폭주하는 것을 막기 위해 Math.min(rawDt, 0.05)(프레임당 최대 50ms)로 제한합니다.4.2 물리 속성 및 중력 시뮬레이션scene [gravity:-9.8] 선언 시 씬 전역 중력 가속도 g = -9.8 m/s²가 활성화됩니다. (기본값 0)물리 바디 유형:[physics:static]: 고정 지형/바닥(plane, cube 등). 질량 무한대, 위치 이동 없음.[physics:dynamic mass:1 bounce:0.3]: 중력, 속도, 충돌 반발(bounce 0.0 ~ 1.0), game.impulse(target, (vx, vy, vz))의 영향을 받습니다.적분 및 바닥 충돌 해소 규칙: 매 tick(dt)에서 vy += gravity * dt, pos += vel * dt 순서로 반암시적 오일러(Semi-implicit Euler) 적분을 수행합니다. plane [physics:static] 바닥과 충돌 시 동적 객체의 하단(y - halfY)이 바닥의 상단 면(plane.y) 아래로 내려가지 않도록 +Y 방향(위쪽 법선)으로 위치를 보정하고, 수직 속도 vy에 -vy * bounce 반발을 적용합니다.4.3 게임 프레임과 물리 업데이트 실행 순서매 프레임(requestAnimationFrame)마다 엔진은 아래 5단계 고정 파이프라인 순서로 실행합니다.입력 샘플링: 키보드(game.pressed) 및 포인터 상태를 현재 프레임 스냅샷으로 갱신사용자 로직 (on tick(dt)): dt = Math.min(rawDt, 0.05)를 전달해 사용자 게임 로직 및 game.impulse 호출 실행물리 적분 및 충돌 해소: vy += gravity * dt, pos += vel * dt 적분 후 정적(static) 충돌체와 위치 보정 및 반발(bounce) 계산애니메이션 업데이트: 모든 활성 AnimationMixer.update(dt) 실행렌더링 및 UI 배치 갱신: 2D canvas / 3D scene 프레임 렌더링 후, 일반 state가 바뀐 경우에만 해당 DOM UI를 선택적 일괄 갱신4.4 2D 및 3D 충돌 판정 기준game.hit(a, b) (2D AABB): 두 객체가 { x, y, w, h } 속성을 가지며, a.x < b.x + b.w && a.x + a.w > b.x && a.y < b.y + b.h && a.y + a.h > b.y일 때 true를 반환합니다.game.hit3d(a, b) (3D 바운딩 볼륨 판정):기본 볼륨: cube·model3d는 중심 기준 AABB(halfExtents = (sx/2, sy/2, sz/2), 기본 크기 1.0), sphere는 구(Sphere)(radius = sx / 2)로 취급합니다.AABB vs AABB: x, y, z 세 축 모두 |a.pos - b.pos| < (a.half + b.half)이면 trueSphere vs Sphere: 두 중심 간 유클리드 거리 dist(a, b) < (a.radius + b.radius)이면 trueAABB vs Sphere: AABB 내부에서 구 중심까지 가장 가까운 점 closest를 구한 뒤 dist(closest, sphere.pos) < sphere.radius이면 true5. GLB 모델 및 애니메이션 로딩 규칙5.1 파일 경로 및 포맷model3d "경로.glb" [pos:(x,y,z) scale:(s,s,s) anim:"idle"] 형식을 사용합니다.지원 포맷은 glTF 2.0 바이너리(.glb)를 표준으로 하며, Three.js GLTFLoader로 비동기 로드합니다.5.2 캐싱, 폴백 및 리소스 해제메모리 캐시: 동일한 .glb URL은 최초 1회만 네트워크에서 다운로드하고, 이후 복제 인스턴스는 SkeletonUtils.clone()으로 공유합니다.로딩 중 및 실패 폴백: .glb 로딩 완료 전까지는 투명 바운딩 박스(또는 와이어프레임 큐브)를 유지하고, 로드 실패 시 Console에 경고를 남기며 앱 전체는 중단하지 않습니다.애니메이션 믹서 및 상태 동기화 (AnimationMixer):단일 진실 공급원(Single Source of Truth): game.play_anim(target, "이름")은 내부적으로 target.anim = "이름" 상태를 갱신하는 것과 동일하게 동작하며, [anim:...] 바인딩과 항상 동일한 상태를 공유합니다.중복 전환 방지: 엔진은 객체별 직전 재생 클립(lastClip)을 기억하고, 현재 anim 값이 lastClip과 다를 때만 0.2초 크로스페이드(crossFadeTo) 전환을 1회 실행합니다. 따라서 on tick에서 매 프레임 game.play_anim(hero, "run")을 호출해도 애니메이션이 처음부터 다시 시작되지 않습니다.on tick(dt): 마다 모든 활성 AnimationMixer.update(dt)를 자동 호출합니다.페이지 이탈 시 정리: page 전환 또는 코드 재실행 시 이전 scene의 Geometry, Material, Texture, WebGLRenderer를 dispose()하여 GPU 메모리 누수를 방지합니다.6. HTML 및 JavaScript 변환 규격 (Transpilation Target)Oryn 1.0 코드를 독립 실행 가능한 단일 HTML 파일(oryn_app.html)로 내보낼 때 아래 변환 규칙을 따릅니다.6.1 HTML 골격 및 런타임 번들단일 <html lang="ko"> 문서 안에 Tailwind CSS CDN(또는 인라인 스타일시트)과 Oryn 경량 런타임(__oryn), 그리고 변환된 앱 모듈을 <script type="module">로 내장합니다.oryn game이 선언되어 scene 노드가 존재할 때만 Three.js CDN 스크립트를 조건부로 포함합니다.6.2 문법별 JS 변환 매핑표Oryn 1.0 구문생성되는 JavaScript 코드state count = 0 @persistconst __state = __reactive({ count: __loadPersist("count", 0) }, ["count"]);fn add(a: num, b: num) -> num:function add(a, b) { /* @intent: ... */ return a + b; }fn load(): (내부 wait 포함)async function load() { ... }res = wait net.get(url)const res = await __oryn.net.get(url);s |> trim() |> upper()__oryn.pipe(s, ["trim", []], ["upper", []])text "총 {n}개" ? n > 0n > 0 ? __el("p", {}, \총 ${n}개`) : null`input <-> msg__el("input", { value: __state.msg, oninput: e => { __state.msg = e.target.value; } })button "확인" -> run()__el("button", { onclick: () => run() }, "확인")try: ... catch err:try { ... } catch (__e) { const err = __oryn.normalizeError(__e); ... }6.3 권한 샌드박스 런타임 강제변환된 JS 코드 최상단에 __oryn.grant(["ai", "store"]) 형태로 파일별 권한을 등록하며, 런타임 헬퍼(__oryn.net, __oryn.store, __oryn.ai, __oryn.game)는 호출 시 현재 권한 목록을 확인해 미허용 시 E401_PERMISSION_DENIED 예외를 발생시킵니다.
