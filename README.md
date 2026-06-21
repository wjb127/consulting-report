# consulting-report

컨설팅펌 스타일의 HTML 보고서를 생성하는 Claude Code 스킬.

사용자 입력을 기반으로 4개 테마(A: Swiss/Signal, B: Slate/Teal, C: Warm Serif, G: 아이보리/남색/골드) 중 선택해
컨설팅 보고서 형식의 단일 HTML 파일을 만든다. 등급 태그, 비교 카드, 데이터 테이블, direction 등
재사용 컴포넌트와 60/30/10 색상 비율 규칙을 포함한다.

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
