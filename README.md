# consulting-report

> Part of [**claude-skills**](https://github.com/wjb127/claude-skills) — install everything with `/plugin marketplace add wjb127/claude-skills`

컨설팅펌 스타일의 HTML 보고서를 생성하는 Claude Code 스킬.

사용자 입력을 기반으로 4개 테마(A: Swiss/Signal, B: Slate/Teal, C: Warm Serif, G: 아이보리/남색/골드) 중 선택해
컨설팅 보고서 형식의 단일 HTML 파일을 만든다. 등급 태그, 비교 카드, 데이터 테이블, direction 등
재사용 컴포넌트와 60/30/10 색상 비율 규칙을 포함한다.

## 테마 미리보기

같은 견적서 콘텐츠를 4개 테마로 렌더한 샘플. (HTML 원본: [`samples/`](samples/))

| G — 아이보리/남색/골드 | A — Swiss/Signal |
|:---:|:---:|
| <img src="samples/img/sample-G.png" width="380"> | <img src="samples/img/sample-A.png" width="380"> |
| 전통 컨설팅펌. 견적·제안 범용 | 순백·잉크블랙·시그널레드. 데이터·진단·날선 분석 |

| B — Slate/Teal | C — Warm Serif |
|:---:|:---:|
| <img src="samples/img/sample-B.png" width="380"> | <img src="samples/img/sample-C.png" width="380"> |
| 쿨그레이·슬레이트·틸. SaaS·기술·디지털전환 | 크림·에스프레소·테라코타. 전략·읽히는 보고서 |

## 설치

```bash
mkdir -p ~/.claude/skills/consulting-report
curl -sL https://raw.githubusercontent.com/wjb127/consulting-report/main/SKILL.md \
  -o ~/.claude/skills/consulting-report/SKILL.md
```

## 사용

```
/consulting-report B 2026년 1분기 마케팅 성과 분석
/consulting-report --theme C 신규 사업 타당성 검토
```

식별자(A/B/C) 없으면 기본 테마 G로 생성된다.

## 테마 빠른 참조

| 테마 | 호출 | 색감 | 폰트 | 적합 |
|---|---|---|---|---|
| **G** | (기본) | 아이보리·남색·골드 | Pretendard + Georgia | 전통 컨설팅펌. 견적·제안 범용 |
| **A** | `A` | 순백·잉크블랙·시그널레드 | Inter + Space Mono | 스위스/맥킨지. 데이터·진단·날선 분석 |
| **B** | `B` | 쿨그레이·슬레이트·틸 | IBM Plex Sans/Mono | 테크 컨설팅. SaaS·기술·디지털전환 |
| **C** | `C` | 크림·에스프레소·테라코타 | Noto Serif KR + Spectral | 싱크탱크/이코노미스트. 전략·읽히는 보고서 |

## 컴포넌트

doc-header, summary-row, direction, module(SAFE/STANDARD/COMPLEX 등급 태그), total-bar,
flow, capacity, confirm-list, expand-section, data-table, quote-block, timeline,
compare-grid, doc-footer — 보고서 유형(견적서·제안서·분석·진행보고·비교분석)에 맞게 조합된다.
