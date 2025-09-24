# 농식품유통과 스케쥴 공유 (Open Edit Plus)

추가 기능
- ✅ 링크 받은 누구나 **익명 로그인 → 작성/삭제 가능**
- ✅ 일정 **완료(삭선)** 토글
- ✅ 일정별 **배경/글자색** 지정, **중요도**에 따른 날짜칸 하이라이트
- ✅ **오늘 스케쥴 팝업** (오늘 하루 그만보기 포함)
- ✅ 정확한 **2025 추석 연휴** 반영 (10/5~7 + 10/8 대체), 10/3·10/9 포함

## Firebase 설정
1. Authentication → **Sign-in method → Anonymous** 사용 설정
2. Realtime Database 규칙 예시
```
{
  "rules": {
    ".read": true,
    "schedules": { ".write": "auth !== null", ".read": true },
    "notes":     { ".write": "auth !== null", ".read": true }
  }
}
```
3. `config.js`의 `firebaseConfig`를 본인 값으로 교체

## 배포
- ZIP 업로드 (Vercel) 또는 GitHub→Vercel 연동

## 팁
- 중요 일정은 색상을 진하게, **중요도=아주 중요**로 지정하면 날짜칸이 더 진하게 표시됩니다.
- 오늘 팝업은 로컬스토리지 `tp_suppress_YYYY-MM-DD` 키로 당일만 숨길 수 있습니다.
