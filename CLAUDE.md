# Business Speech 프로젝트

## 목적
- "스피치 대학" (이영선 교수) 비즈니스 스피치 강의 내용을 텍스트로 정리하여 보관
- 중요한 발표 준비 시 관련 내용을 빠르게 찾아볼 수 있는 참고 자료로 활용
- 내 발표 원고/스크립트에 대한 리뷰 요청 시 강의 내용을 기반으로 피드백 제공

## 구조

```
business_speech/
├── CLAUDE.md          # 프로젝트 가이드
├── README.md          # 프로젝트 소개
├── youtube.md         # 강의 영상 URL 목록
├── lectures/          # 강의별 정리 노트
│   ├── 01_좋은_스피치의_조건.md
│   ├── 02_xxx.md
│   └── ...
└── transcripts/       # Whisper 원본 텍스트
    ├── 01_raw.txt
    └── ...
```

## 강의 정리 방식
1. `yt-dlp`로 영상 다운로드 (720p mp4)
2. `mlx-whisper` (large-v3-turbo)로 음성인식 → `transcripts/` 에 원본 저장
3. 원본 텍스트를 구조화하여 `lectures/` 에 핵심 내용 정리

## 강의 정리 노트 형식
```markdown
# N강: 제목

## 핵심 요약
- 3~5줄 요약

## 주요 내용
### 소제목 1
- 내용 정리

## 핵심 키워드
- 키워드 나열

## 실전 적용 포인트
- 발표 준비 시 체크할 사항
```

## 발표 리뷰 요청 시
사용자가 발표 원고나 스크립트를 제공하면:
1. `lectures/` 폴더의 강의 내용을 참고하여 피드백
2. 스피치 3요소 (구조, 전달력, 마인드셋) 기준으로 평가
3. 구체적인 개선 방안 제시

## 도구
- 가상환경: `.venv/` (mlx-whisper 설치됨)
- 음성인식 실행: `source .venv/bin/activate && python3 -c "import mlx_whisper; ..."`
- 영상 다운로드: `yt-dlp -f 'bestvideo[height<=720][ext=mp4]+bestaudio[ext=m4a]' URL`
