# 앱이름: HearMe AI
프로젝트 내용: 청각장애인을 위한 AI 기반 위험알림 & 간단한 교육 서비스 

# PPT파일

[HearMe.pdf](https://github.com/user-attachments/files/29174716/HearMe.pdf)

## 한 줄 소개

주변 소리를 실시간으로 감지하고 위험 상황을 AI가 분석해 알려주는, 청각장애인을 위한 스마트 안전 도우미 앱

## 앱 핵심 기능

1. 실시간 소리 감지: 주변 소리를 지속적으로 분석해 종류를 구분 
2. AI 위험도 판단 및 상황 설명: 단순 알림이 아닌, "왜 위험한지"를 AI가 근거와 함께 텍스트로 설명
3. 긴급 알림 (팝업 + 진동): 위험 상황 발생 시 즉시 화면 알림과 강한 진동으로 전달
4. 감지 기록 및 분석 리포트: 하루 동안 감지된 소리를 통계와 그래프로 정리해 패턴 파악 가능
5. 개인 맞춤 설정: 가족 목소리 우선 인식, 알림 종류·진동 강도 커스터마이징
6. 수화 학습 탭: 일상·긴급 상황 수화 단어를 카드 게임으로 재미있게 학습

## 차별점

단순 소리 감지를 넘어 "AI가 상황을 해석해서 설명해준다" 는 점이 핵심입니다. 사용자는 "무슨 소리가 났다"가 아니라 "왜 위험하고 어떻게 대응해야 하는지"까지 즉시 알 수 있습니다.

## 기대 효과

청각장애인의 일상 안전 사고를 예방하고, 소리 정보 접근성을 높여 보다 독립적인 생활을 지원합니다.

## 고급 기법 활용
### Role-playing 

프롬프트에 역할 부여

You are a senior UX/UI designer specializing in accessibility-first 
healthcare-tech applications for people with disabilities. 
Design with WCAG accessibility guidelines in mind

### 프롬프트 템플릿화 (시스템화)

화면 프롬프트를 보면 다 같은 구조(배경색/스타일/스크롤바 금지 문구) 반복. "재사용 템플릿"으로 명시

{화면 역할 + 목적 1문장}
IMPORTANT: no visible scrollbar UI element, native mobile feel.
White background, blue (#2563EB) accent, accessibility-focused design.
{화면별 고유 콘텐츠}
Style: rounded cards, soft shadows, flat icons, consistent typography 
with HearMe design system.

# 개선 사례1: 회원가입 화면 — 모바일 환경에 부적절한 스크롤바 렌더링문제 발견

1차로 생성한 회원가입 화면을 검수한 결과, 모바일 앱 UI임에도 화면 우측에 데스크톱 웹사이트에서나 보이는 스크롤바 트랙(▌)이 그대로 렌더링되는 것을 확인함. 실제 모바일 환경에서는 스와이프 제스처로 스크롤하며 스크롤바가 화면에 상시 노출되지 않는 것이 일반적인 UX 패턴이므로, 이는 명백한 디자인 오류로 판단.

## [Before] 1차 프롬프트

```
Mobile app sign-up screen, iPhone mockup, portrait, consistent style with login screen.
White background, blue (#2563EB) accent, accessibility-focused minimal UI.
Top header: back arrow icon, title "회원가입".
Form fields, each as rounded input card with icon:
- "이름" 
- "아이디" with real-time check icon...
- "비밀번호" with strength indicator bar below...
- "비밀번호 확인" with helper text...
- "휴대폰 번호" with "인증번호 받기" button inline
Checkbox group: "전체 동의", sub-items...
Bottom: large rounded primary button, blue background, white text "가입 완료".
Style: clear error/success color coding, rounded cards, soft shadows, 
large readable text, consistent with login screen typography.
```

## [After] 개선 프롬프트

```
Mobile app sign-up screen, iPhone mockup, portrait, consistent style with login screen.

IMPORTANT: No visible scrollbar track or scrollbar thumb anywhere on 
screen — this is a native mobile app, content should appear to flow 
naturally within the phone frame without any desktop-style scrollbar 
UI element on the right edge. Do not render a vertical scroll bar.

White background, blue (#2563EB) accent, accessibility-focused minimal UI.

Form fields, each as rounded input card with icon:
- "이름" 
- "아이디" with real-time check icon...
- "비밀번호" with strength indicator bar below...
- "비밀번호 확인" with helper text...
- "휴대폰 번호" with "인증번호 받기" button inline

Checkbox group: "전체 동의", sub-items...

Bottom: large rounded primary button, blue background, white text "가입 완료".

Style: clear error/success color coding, rounded cards, soft shadows, 
large readable text, consistent with login screen typography, 
no scrollbar visible, content fits naturally as a mobile screen.
```

## 변경 포인트

프롬프트 최상단에 IMPORTANT: 키워드로 강조된 명시적 제약조건 추가
"있어야 할 것"이 아닌 "있으면 안 되는 것"을 구체적으로 지정(negative constraint) — 단순히 "모바일 느낌으로"라는 추상적 지시가 아니라, "scrollbar track", "scrollbar thumb", "desktop-style" 등 구체적 UI 요소명을 직접 거론하여 모델이 회피해야 할 대상을 명확히 함
Style 섹션 마지막에도 동일 제약을 한 번 더 짧게 반복해 강조(prompt reinforcement)


## 2차 결과물

스크롤바 없이 콘텐츠가 모바일 네이티브 앱처럼 자연스럽게 배치됨
이후 동일 문제가 재발하지 않음을 확인


## 결과: 템플릿화를 통한 재발 방지 시스템 구축
이 문제가 회원가입 화면에만 국한된 게 아니라, 콘텐츠가 긴 모든 화면(설정, 기록 대시보드 등)에서 동일하게 발생할 수 있는 구조적 문제라고 판단. 이에 따라 해당 제약조건을 모든 화면 프롬프트의 공통 템플릿 헤더로 고정하여 적용:

## [Figma AI 공통 템플릿 헤더 — 9개 화면 전체 적용]

```
{화면 역할 및 목적 1문장}

IMPORTANT: No visible scrollbar UI element, native mobile feel only.
White background, blue (#2563EB) accent, accessibility-focused design.
```
```
{화면별 고유 콘텐츠}

Style: rounded cards, soft shadows, flat icons, consistent typography 
with SoundSense design system, no scrollbar visible.
```

이를 통해 매번 같은 오류를 개별적으로 수정하는 비효율을 없애고, 9개 화면 전체에서 디자인 일관성과 플랫폼 적합성을 동시에 시스템적으로 보장함.

