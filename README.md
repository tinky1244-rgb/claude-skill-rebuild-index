# rebuild-index Skill

`work-done` 스킬이 만드는 세션 파일들을 **진실의 원천**으로 두고, `_index/topics.md`를 멱등하게 재생성하는 자매 스킬.

## 무엇을 하나

`/rebuild_index` 호출 시 (또는 `/work_done`이 7단계에서 자동 호출):

1. **Pass 1 — 세션 파일 정규화 (자가치유)**
   `_sessions/*.md` + `_archive/**/*.md`의 `topics:` frontmatter를 현재 `_index/tags.md` 사전 기준으로 표준명에 수렴시킴
2. **Pass 2 — topics.md 재생성**
   정규화된 세션 파일들에서 메타데이터 수집 → `_index/topics.md`를 통째로 새로 작성 (멱등)

이 두 패스를 함께 돌리면 `tags.md`에 새 동의어 하나만 추가해도 옛 세션 파일들이 일괄 정정되고 인덱스도 즉시 새 표기로 통일된다.

## 왜 만들었나

자매 스킬 `work-done`을 atomic 세션 파일 노선(=`/day_merge` 안 씀)으로 운영할 때, `_index/topics.md`가 stale해지는 문제 해결. day_merge가 통합본을 만들면서 부수적으로 하던 인덱스 갱신을, 통합 없이 인덱스만 따로 멱등하게 처리.

## 설치

이 폴더(`rebuild-index/`)를 다음 위치에 놓는다:

- **Windows:** `C:\Users\<유저명>\.claude\skills\rebuild-index\`
- **macOS/Linux:** `~/.claude/skills/rebuild-index/`

함께 쓰는 스킬:
- 부모: <https://github.com/tinky1244-rgb/claude-skill-work-done>
- (옵션) 통합본까지 만들고 싶다면: <https://github.com/tinky1244-rgb/claude-skill-day-merge>

Claude Code 재시작 후 자동 인식.

## work-done과의 통합

`work-done` SKILL.md 7단계 끝에서 본 스킬을 Skill 도구로 자동 호출하도록 설정하면, 사용자는 `/work_done`만 부르면 인덱스까지 자동 갱신된다. work-done 레포 메인은 별도 호출 가정이라, 자동 호출을 원하면 본인 로컬 work-done SKILL.md에 7단계를 추가하면 된다.

자세한 추가 방법은 `SKILL.md`의 "다른 스킬과의 관계" 섹션 참고.

## 사용

```
/rebuild_index                ← 전체 재생성 (기본)
/rebuild_index 2026-05-20     ← 해당 날짜 세션만 Pass 1, Pass 2는 전체
/rebuild_index --dry-run      ← 변경 사항만 출력, 실제 쓰기 X
인덱스 다시 만들어줘            ← 자연어 호출
```

## 멱등성

몇 번 돌려도 결과 동일. `topics.md`는 통째로 덮어쓴다. 옛 세션 파일이 삭제·이동되면 다음 호출에서 자동으로 인덱스에서도 빠진다 (dangling 항목 청소).

## 자가치유 예시

```
1. 옛 세션 파일: topics: [..., GWD]
2. 사용자가 _index/tags.md에 "- Generative-Water-Design (GWD)" 추가
3. /rebuild_index 호출
4. Pass 1이 옛 세션의 topics를 [..., Generative-Water-Design]으로 일괄 정정
5. Pass 2가 새 표기로 topics.md 재생성
```

## 파일

| 파일 | 역할 |
|---|---|
| `SKILL.md` | 트리거·6단계 워크플로우 (Claude가 읽음) |
| `README.md` | 이 파일 |

## 라이선스

자유롭게 수정·배포 가능.
