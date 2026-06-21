# 앱이름: HearMe AI
프로젝트 내용: 청각장애인을 위한 AI 기반 위험알림 & 간단한 교육 서비스 

## 한 줄 소개

주변 소리를 실시간으로 감지하고 위험 상황을 AI가 분석해 알려주는, 청각장애인을 위한 스마트 안전 도우미 앱

## 앱 핵심 기능

1. 실시간 소리 감지: 주변 소리를 지속적으로 분석해 종류를 구분 
2. AI 위험도 판단 및 상황 설명: 단순 알림이 아닌, "왜 위험한지"를 AI가 근거와 함께 텍스트로 설명
3. 긴급 알림 (팝업 + 진동): 위험 상황 발생 시 즉시 화면 알림과 강한 진동으로 전달
4. 감지 기록 및 분석 리포트: 하루 동안 감지된 소리를 통계와 그래프로 정리해 패턴 파악 가능
5. 개인 맞춤 설정: 가족 목소리 우선 인식, 알림 종류·진동 강도 커스터마이징
6. 수화 학습 탭: 일상·긴급 상황 수화 단어를 카드 게임으로 재미있게 학습

## 고급 기법 활용
### Role-playing 

프롬프트에 역할 부여
'''
You are a senior UX/UI designer specializing in accessibility-first 
healthcare-tech applications for people with disabilities. 
Design with WCAG accessibility guidelines in mind
'''
### 프롬프트 템플릿화 (시스템화)

화면 프롬프트를 보면 다 같은 구조(배경색/스타일/스크롤바 금지 문구) 반복. "재사용 템플릿"으로 명시
'''
{화면 역할 + 목적 1문장}
IMPORTANT: no visible scrollbar UI element, native mobile feel.
White background, blue (#2563EB) accent, accessibility-focused design.
{화면별 고유 콘텐츠}
Style: rounded cards, soft shadows, flat icons, consistent typography 
with SoundSense design system.
'''
## 차별점

단순 소리 감지를 넘어 "AI가 상황을 해석해서 설명해준다" 는 점이 핵심입니다. 사용자는 "무슨 소리가 났다"가 아니라 "왜 위험하고 어떻게 대응해야 하는지"까지 즉시 알 수 있습니다.

## 기대 효과

청각장애인의 일상 안전 사고를 예방하고, 소리 정보 접근성을 높여 보다 독립적인 생활을 지원합니다.

# PPT파일

[HearMe.pdf](https://github.com/user-attachments/files/29174481/HearMe.pdf)

#