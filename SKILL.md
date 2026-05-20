---
name: rebuild-index
description: |
  Use this skill when the user wants to refresh, rebuild, or regenerate the work-log
  topic index (~/work-log/_index/topics.md). Triggers include the slash command
  /rebuild_index, and natural-language phrases like "인덱스 다시 만들어줘",
  "인덱스 갱신", "토픽 재정리", "rebuild index", "reindex", "재인덱싱". Also
  automatically invoked at the end of /work_done so the index stays fresh after
  every new session file. The skill performs two passes: (1) normalizes every
  session file's `topics:` frontmatter against the current _index/tags.md
  dictionary (self-healing — old files inherit new synonyms automatically), then
  (2) regenerates _index/topics.md from scratch using the normalized session
  files. Idempotent — running it multiple times yields the same result. Scans both
  _sessions/ and _archive/**/ so prior day_merge output is preserved in the index.
  Always use this skill when the user wants the topic index to reflect the current
  state of session files.
---

# rebuild-index — 토픽 인덱스 재생성 (멱등·자가치유)

`_sessions/`와 `_archive/`의 세션 파일들을 **진실의 원천(source of truth)**으로 두고, 거기서부터 `_index/topics.md`를 **매번 통째로 재생성**한다. 동시에 옛 세션 파일들의 `topics:` 프론트매터를 현재 `_index/tags.md` 사전 기준으로 일괄 정규화한다 (자가치유).

`/work_done`이 매 호출 끝(7단계)에서 본 스킬을 자동으로 호출하므로, 사용자가 별도로 부를 일은 많지 않다. 다만 `_index/tags.md`를 손으로 편집해 새 동의어를 추가한 직후엔 명시적으로 호출해 옛 세션들을 일괄 정리할 수 있다.

---

## 핵심 원칙

- **멱등성** — 몇 번 돌려도 결과 동일. `topics.md`는 통째로 덮어쓴다.
- **자가치유** — `tags.md`에 동의어 하나 추가 → 다음 호출에서 옛 세션 표기들이 자동으로 표준명에 수렴.
- **본문 불가침** — 세션 파일의 본문(한 일/왜/의사결정/다음)은 절대 수정하지 않는다. frontmatter의 `topics:` 줄만 손댐.
- **진실의 원천은 세션 파일** — `topics.md`는 그 요약본일 뿐. 깨지면 언제든 재생성 가능.
- **OS 중립** — Windows/macOS/Linux 모두 동작.

---

## 1단계: 작업 디렉토리 해결

`work-done` 스킬과 동일:

```
1. <HOME>/.claude/work-log.config.json 확인
   - 존재 → JSON 파싱해서 "path" 값을 work-log 디렉토리로 사용
   - 없음 → <HOME>/work-log/ 기본값
2. OS 분기:
   - Windows: $env:USERPROFILE
   - macOS/Linux: $HOME
```

사전 점검:
- `<work-log>/` 자체가 없음 → "work-log이 아직 초기화 안 됨. `/work_done` 먼저 호출해주세요." 출력 후 종료
- `_sessions/`와 `_archive/`에서 발견된 세션 파일 합계가 0 → `topics.md`에 "항목 없음" 헤더만 작성하고 종료
- `_index/tags.md` 없음 → Pass 1 전체 스킵 (정규화 불가), Pass 2만 진행 + 사용자에게 경고

---

## 2단계: 호출 옵션 파싱

| 호출 | 동작 |
|---|---|
| `/rebuild_index` | 전체 재생성 (기본). `_sessions/*.md` + `_archive/**/*.md` 전부 |
| `/rebuild_index YYYY-MM-DD` | 해당 날짜 세션만 Pass 1 정규화. Pass 2는 어차피 전체 재생성 |
| `/rebuild_index --dry-run` | 실제 쓰기 없이 변경 사항만 출력 |

**Pass 2는 항상 전체 재생성.** 부분 갱신은 stale 위험.

---

## 3단계: tags.md 사전 로드

`<work-log>/_index/tags.md`를 Read해 사전을 메모리에 구성:

```
{
  "<표준명>": {
    "synonyms": ["<동의어1>", "<동의어2>", ...],
    "category": "공정"|"작업유형"|"프로젝트"|"도구"|"기타"
  },
  ...
}
```

파싱 규칙:
- `## <카테고리명>` 줄 → 이후 항목들의 카테고리 설정
- `- <표준명>` → 동의어 없는 표준명
- `- <표준명> (<동의어1>, <동의어2>, ...)` → 표준명 + 괄호 안 동의어들
- 표준명·동의어 양쪽 모두 trim 후 비교 (양 끝 공백 제거)
- 빈 줄·H1·인용(`>` 시작)·기타 주석은 무시

파싱 실패 시: Pass 1 전체 스킵 + 사용자에게 알림 ("tags.md 파싱 실패: <에러>. Pass 1 건너뜀, Pass 2만 진행."). 매칭은 **대소문자 정확 일치**.

---

## 4단계: Pass 1 — 세션 파일 정규화

**대상 파일 목록:**
- 기본: `<work-log>/_sessions/*.md` + `<work-log>/_archive/**/*.md`
- 날짜 지정 시: `<work-log>/_sessions/YYYY-MM-DD__*.md` + `<work-log>/_archive/YYYY-MM-DD/*.md`

각 파일에 대해:

```
1. Read.
2. 첫 줄이 "---"이 아니면 → frontmatter 없음, 건너뛰기 + 경고 누적
3. 두 번째 "---"까지를 frontmatter, 그 이후를 본문으로 인식
4. frontmatter에서 topics: 줄 추출
   - 형식: topics: [A, B, C]
   - 없으면 건너뛰기 + 경고 누적
5. 각 토픽에 대해:
   a. 사전의 표준명 정확 매칭 → 그대로 유지
   b. 사전의 동의어 정확 매칭 → 표준명으로 치환 (변경 기록 누적)
   c. 미등록 → 그대로 유지 + 미등록 태그 목록에 추가 (출처 파일명 포함)
6. 한 파일 내에서 동의어들이 같은 표준명으로 수렴 시 dedup (1개만 남김)
7. 치환 발생했으면:
   - Edit 도구로 topics: 줄만 교체
   - old_string: 원본 줄 (예: `topics: [GWD, KPI]`)
   - new_string: 정규화된 줄 (예: `topics: [Generative-Water-Design, KPI]`)
   - replace_all: false
8. 치환 없으면 Edit 호출 안 함
```

**중요:**
- 본문은 한 글자도 수정 금지.
- `topics:` 줄 외의 다른 frontmatter 필드(`date`, `session_id`, `start_time`, `projects` 등)도 절대 건드리지 않음.

`--dry-run`이면 Edit 호출 대신 "변경 예정" 로그만 누적.

---

## 5단계: Pass 2 — topics.md 재생성

**대상:** `<work-log>/_sessions/*.md` + `<work-log>/_archive/**/*.md` 전체 (Pass 1 결과 반영된 상태).

각 파일에서 추출:

```
- date         : frontmatter의 date 필드
- start_time   : frontmatter의 start_time 필드 (HH:MM)
- session_id   : frontmatter의 session_id 필드
- topics       : 정규화된 topics 배열
- title        : 본문 첫 H1("# ...") 줄에서 "YYYY-MM-DD HH:MM " 접두사를 제외한 나머지
                 (H1 없으면 파일명 자체를 fallback 제목으로)
- path         : topics.md(=_index/topics.md) 기준 상대 경로
                 - _sessions/: ../_sessions/<파일명>
                 - _archive/:  ../_archive/<YYYY-MM-DD>/<파일명>
```

**토픽별 그룹핑:**

```
groups = {}
for file in files:
    for topic in dedup(file.topics):
        groups.setdefault(topic, []).append({
            date, time, title, session_id, path
        })
```

**정렬:**
- 토픽 간: 가나다·알파벳 혼합 정렬 (영문 → 한글 순서). 카테고리별 그룹핑 안 함 (단일 평면 리스트)
- 토픽 내부 항목: `date DESC, time DESC` (최신이 위로)

**`_index/topics.md` Write (통째로 덮어쓰기):**

```markdown
# 주제 인덱스

> 이 파일은 `/rebuild_index` 스킬이 자동 재생성합니다. 직접 편집하지 마세요 (덮어쓰여집니다).
> 마지막 갱신: YYYY-MM-DD HH:MM
> 소스: _sessions/ + _archive/

## <표준명 A>
- YYYY-MM-DD HH:MM — <title> — [<session_id>](<path>)
- ...

## <표준명 B>
- ...
```

**빈 결과 처리:**

세션 파일이 0개면 다음 내용으로 작성:

```markdown
# 주제 인덱스

> 마지막 갱신: YYYY-MM-DD HH:MM
> 세션 파일이 아직 없습니다.
```

`--dry-run`이면 Write 대신 미리보기만 출력 (`[DRY-RUN] _index/topics.md (X줄, Y bytes)`).

---

## 6단계: 리포트

```
✓ 인덱스 재생성 완료

📁 스캔     : N개 세션 파일 (_sessions/ M개 + _archive/ K개)
🔧 정규화   : P개 파일
   - <파일명>: <옛 토픽> → <표준명>
   - ...
⚠️ 미등록 태그 Q개:
   - "<태그>" (출처: <파일명>, <파일명>, ...)
   - → _index/tags.md에 추가 권장
📊 topics.md: X개 토픽 / Y개 항목

🕐 처리 시간: Z초
```

`--dry-run`이면 상단에 `[DRY-RUN] 변경 미적용` 표시.

- P=0이면 "🔧 정규화: 0개 (모두 표준명)"로 간결화
- Q=0이면 "⚠️ 미등록" 줄 자체를 생략
- P가 큰 경우(예: 20+) 상위 5개만 보여주고 "... 외 N개" 줄임

파일 경로는 markdown 링크로 표기.

---

## 엣지 케이스

| 케이스 | 처리 |
|---|---|
| `<work-log>/` 자체가 없음 | "초기화 안 됨" 안내 후 종료 |
| 세션 파일 0개 | `topics.md`에 "항목 없음" 헤더만 |
| frontmatter 없는 파일 | 건너뛰기 + 경고 누적 |
| `topics:` 필드 없는 파일 | 인덱스에서 제외 + 경고 |
| `tags.md` 깨짐·없음 | Pass 1 전체 스킵 + 경고. Pass 2는 진행 (정규화 안 된 상태) |
| 본문에 H1 없음 | 파일명을 fallback 제목으로 |
| 토픽 배열에 동의어 중복 (`[GWD, Generative-Water-Design]`) | 정규화 후 dedup → `[Generative-Water-Design]` |
| 미등록 태그 출현 | 변경 없이 그대로 보존, 경고만. 자동 추가 X |
| 두 파일이 (date, start_time, session_id) 동일 | 둘 다 등재 (사용자 책임 영역) |
| frontmatter `topics:`가 빈 배열 `[]` | 인덱스에서 제외 + 경고 |
| `--dry-run`에서 미등록 태그 발견 | 정상 출력 (실제 쓰기 안 함) |

---

## 다른 스킬과의 관계

- **work_done** — 매 호출 끝(6단계 다음 7단계)에서 본 스킬을 자동 호출. 사용자가 따로 부를 필요 거의 없음
- **day_merge** — 사용자가 사용 안 함. 본 스킬이 그 인덱스 갱신 기능을 대체. 단 day_merge가 과거에 만들어둔 `_archive/`는 본 스킬이 스캔해서 인덱스에 포함시킴
- **tags.md** — 본 스킬은 읽기만. 작성권은 work_done이 (그리고 사용자가 직접 편집할 때) 소유

---

## 참고

- 모든 동작은 멱등. 안전하게 여러 번 호출 가능.
- 본문은 절대 수정하지 않으므로 git diff에서 변경은 항상 frontmatter `topics:` 줄 + `_index/topics.md`로 한정됨. 리뷰가 쉬움.
- 옛 세션 파일의 정규화는 frontmatter만 손대므로 git blame이 본문 작성자를 보존함.
