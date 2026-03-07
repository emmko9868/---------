# F. Product Data — 어깨 깡패

## User

```
User {
  id: string (uuid)
  nickname: string
  createdAt: date
}
```

---

## WorkoutLog

하루 1개. 당일 최고 기록으로 갱신.

```
WorkoutLog {
  userId: string
  date: string (YYYY-MM-DD)
  reps: number        // 당일 최고 횟수
  completedAt: datetime
}
```

---

## DailyRanking

날짜별 순위 계산용. WorkoutLog에서 파생.

```
DailyRanking {
  date: string
  rank: number
  userId: string
  nickname: string
  reps: number
  streak: number
}
```

---

## Streak 계산 규칙

- WorkoutLog가 연속된 날짜(reps > 0)로 존재하는 경우 streak 증가
- 오늘 아직 운동 안 했어도 어제까지 streak 유지
- 하루라도 빠지면 streak 0 리셋

---

## 랭킹 정렬 기준

1. `reps` 내림차순 (많이 한 사람이 위)
2. 동점 시 `completedAt` 오름차순 (먼저 한 사람이 위)

---

## 데이터 보존 정책

- WorkoutLog는 영구 보존 (캘린더/스트릭 계산 필요)
- DailyRanking은 날짜 기준 캐싱 가능 (일별 스냅샷)

---

## 운동 카운팅 규칙 (클라이언트)

- 팔(wrist) 키포인트가 어깨(shoulder) 키포인트보다 일정 임계값 이상 위로 올라올 때 "올라감" 감지
- "올라감 → 내려감" 1사이클 = 1회
- 당일 최고 기록만 서버에 저장 (세션 중 최대값 전송)
- 카메라 없을 때: 탭 1회 = 1회 수동 카운트
