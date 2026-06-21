# 앱이름: HearMe AI
프로젝트 내용: 청각장애인을 위한 AI 기반 위험알림 & 간단한 교육 서비스

# PPT파일

[HearMe.pdf](https://github.com/user-attachments/files/29175053/HearMe.pdf)

# 영상

https://github.com/user-attachments/assets/0613999b-cb31-4d36-b59d-3a8e8d37e0b1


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

단순 소리 감지를 넘어 "AI가 상황을 해석해서 설명해준다"는 점이 핵심입니다. 사용자는 "무슨 소리가 났다"가 아니라 "왜 위험하고 어떻게 대응해야 하는지"까지 즉시 알 수 있습니다.

## 기대 효과

청각장애인의 일상 안전 사고를 예방하고, 소리 정보 접근성을 높여 보다 독립적인 생활을 지원합니다.

## 고급 기법 활용

### Role-playing

프롬프트에 역할 부여

```
You are a senior UX/UI designer specializing in accessibility-first 
healthcare-tech applications for people with disabilities. 
Design with WCAG accessibility guidelines in mind.
```

### 프롬프트 템플릿화 (시스템화)

화면 프롬프트를 보면 다 같은 구조(배경색/스타일/스크롤바 금지 문구)가 반복됨. 이를 "재사용 템플릿"으로 명시함.

```
{화면 역할 + 목적 1문장}
IMPORTANT: no visible scrollbar UI element, native mobile feel.
White background, blue (#2563EB) accent, accessibility-focused design.
{화면별 고유 콘텐츠}
Style: rounded cards, soft shadows, flat icons, consistent typography 
with HearMe design system.
```

# 개선 사례 1: 회원가입 화면 — 모바일 환경에 부적절한 스크롤바 렌더링

**문제 발견**

1차로 생성한 회원가입 화면을 검수한 결과, 모바일 앱 UI임에도 화면 우측에 데스크톱 웹사이트에서나 보이는 스크롤바 트랙이 그대로 렌더링되는 것을 확인함. 실제 모바일 환경에서는 스와이프 제스처로 스크롤하며 스크롤바가 화면에 상시 노출되지 않는 것이 일반적인 UX 패턴이므로, 이는 명백한 디자인 오류로 판단함.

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

- 프롬프트 최상단에 `IMPORTANT:` 키워드로 강조된 명시적 제약조건 추가
- "있어야 할 것"이 아닌 "있으면 안 되는 것"을 구체적으로 지정(negative constraint) — 단순히 "모바일 느낌으로"라는 추상적 지시가 아니라, "scrollbar track", "scrollbar thumb", "desktop-style" 등 구체적 UI 요소명을 직접 거론하여 모델이 회피해야 할 대상을 명확히 함
- Style 섹션 마지막에도 동일 제약을 한 번 더 짧게 반복해 강조(prompt reinforcement)

## 2차 결과물

스크롤바 없이 콘텐츠가 모바일 네이티브 앱처럼 자연스럽게 배치됨. 이후 동일 문제가 재발하지 않음을 확인함.

## 결과: 템플릿화를 통한 재발 방지 시스템 구축

이 문제가 회원가입 화면에만 국한된 게 아니라, 콘텐츠가 긴 모든 화면(설정, 기록 대시보드 등)에서 동일하게 발생할 수 있는 구조적 문제라고 판단함. 이에 따라 해당 제약조건을 모든 화면 프롬프트의 공통 템플릿 헤더로 고정하여 적용함.

## [Figma AI 공통 템플릿 헤더 — 9개 화면 전체 적용]

```
{화면 역할 및 목적 1문장}

IMPORTANT: No visible scrollbar UI element, native mobile feel only.
White background, blue (#2563EB) accent, accessibility-focused design.

{화면별 고유 콘텐츠}

Style: rounded cards, soft shadows, flat icons, consistent typography 
with HearMe design system, no scrollbar visible.
```

이를 통해 매번 같은 오류를 개별적으로 수정하는 비효율을 없애고, 9개 화면 전체에서 디자인 일관성과 플랫폼 적합성을 동시에 시스템적으로 보장함.

# 종합 분석 및 학습 성찰

## 종합분석

### 도구 선택 이유

이번 프로젝트는 화면(디자인)과 텍스트(보고서, 프롬프트) 둘 다 다뤄야 해서 도구를 역할별로 나눠 썼다. Figma AI는 프롬프트만으로 일관된 스타일의 화면을 빠르게 만들어주는 데 적합해서 디자인 생성용으로, Claude는 9개 화면 내내 맥락(색상, 톤)을 안 끊고 기억하면서 프롬프트를 같이 다듬고 보고서까지 정리하는 용도로 썼다.

### 프롬프트 설계 및 기법 적용

처음엔 "Mobile app UI for..." 식으로 단순하게 요청했는데, 화면마다 톤이 미묘하게 달라지는 문제가 있었다. 그래서 두 가지를 추가했다.

Role-playing: 프롬프트 앞에 "You are a senior UX/UI designer specializing in accessibility..."처럼 역할을 줬다. 그냥 화면 그려달라고 하는 것보다 접근성(버튼 크기, 대비 등)을 더 신경 써서 결과가 나왔다.

템플릿화: 9개 화면 프롬프트를 보니 배경색, 스타일 문구가 거의 똑같이 반복되는데 매번 새로 쓰다 보니 화면마다 톤이 조금씩 어긋났다. 그래서 공통 부분(배경/강조색/스타일)은 템플릿으로 고정하고, 화면별 내용만 바꿔 끼우는 방식으로 정리했다. 이후로는 화면 간 통일성이 훨씬 잘 맞았다.

문제 → 개선 → 시스템화

회원가입 화면을 만들었더니 모바일 앱인데 데스크톱처럼 스크롤바가 그대로 나오는 문제가 있었다. Figma AI가 "모바일"이라고만 하면 웹 레이아웃을 기본값으로 쓰는 것 같았다. 그래서 "no scrollbar"처럼 막연하게 쓰는 대신 "scrollbar track", "desktop-style" 같이 구체적으로 뭘 빼야 하는지 명시했더니 문제가 해결됐다. 한 화면만의 문제가 아니라 콘텐츠 긴 화면 전체에서 똑같이 생길 수 있는 문제라서, 이 문장을 아예 템플릿 맨 위에 고정해 모든 화면에 공통 적용했다.

## 학습 성찰

이번 학기 동안 제일 많이 배운 부분은 프롬프트를 한 번에 완벽하게 쓰려고 하기보다 결과물 보고 뭐가 문제인지 짚어서 다음 프롬프트에 반영하는 습관이다. 스크롤바 문제처럼 "이상하다"에서 끝내지 않고 왜 그런지 원인을 생각해보고 프롬프트로 고쳐보는 과정이 재밌었다.

아쉬운 부분도 있다. 화면을 Figma 프로토타입으로 만들었고, 실제로 작동하는 코드까지는 검증해보지 못했다.

앞으로는 이번에 익힌 방식을 실제 작업 초반 단계, 디자이너 없이 빠르게 시안 여러 개 만들어서 방향을 잡는 데 써보고 싶다. 또 템플릿 만드는 경험이 좋았어서, 반복되는 다른 작업(보고서 양식 같은 것)에도 적용해볼 생각이다.