# bori-office-feed

보리팀 사무실 미니앱이 읽어 가는 **오피스 상태 요약**입니다.
`status.json` 파일 하나뿐이고, 화면(미니앱)이 이 파일을 몇 초마다 다시 읽어 사무실 상태를 갱신합니다.

## 무엇이 들어 있나

사람을 알아볼 수 있는 정보(이름·연락처), 작업 내용 원문(글감·키워드·전략·문서 본문), 저장소 경로·URL은 담지 않습니다.
번호, 일의 종류, 상태, 담당, 시각만 담습니다.

| 필드 | 설명 |
| --- | --- |
| `updated_at` | 이 요약을 만든 시각 (KST, ISO 8601) |
| `staff[]` | 직원별 상태 — `id`, `status`(`working`/`idle`/`blocked`), `status_label`, `detail` |
| `kpi` | `open_issues`, `open_prs`, `merged_prs`, `staff_working`, `staff_total` |
| `issues[]` | `number`, `title`(일의 종류), `state`(`working`/`review`/`done`), `staff`, `updated_at` |
| `reports[]` | 올라온 결과 — `number`, `title`, `state`(`working`/`review`/`done`), `staff`, `updated_at` |
| `runs[]` | 자동 실행 기록 — `number`, `title`, `state`(`working`/`done`/`fail`/`skip`), `updated_at` |

## 예시

```json
{
  "updated_at": "2026-12-10T10:34:08+09:00",
  "staff": [
    { "id": "gemini", "status": "working", "status_label": "작업 중", "detail": "이슈 #32 작업 중" },
    { "id": "bori", "status": "working", "status_label": "검수 중", "detail": "초안 2건 검수 대기" }
  ],
  "kpi": { "open_issues": 4, "open_prs": 2, "merged_prs": 14, "staff_working": 2, "staff_total": 4 },
  "issues": [
    { "number": 32, "title": "블로그 글", "state": "working", "staff": "gemini", "updated_at": "2026-12-10T10:20:00+09:00" }
  ],
  "reports": [],
  "runs": []
}
```

## 읽는 쪽

```
https://raw.githubusercontent.com/hongbori/bori-office-feed/main/status.json
```

캐시를 피하려면 `?t=<밀리초 시각>`을 붙이세요.

## 갱신

팀 작업이 움직일 때마다 팀장 보리가 요약을 다시 만들어 이 파일을 덮어씁니다.
