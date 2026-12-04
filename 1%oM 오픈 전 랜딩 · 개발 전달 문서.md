# 1%oM 오픈 전 랜딩 · 개발 전달 문서

Dec 1, 2026 · 유지

## 작업 순서

아래 순서대로 확인한 뒤 디자인을 시작해 주세요.

1. 이 개발 전달 문서를 끝까지 읽고 섹션 구성, 문구, 인터랙션을 파악합니다.
2. 참고 폴더의 ver1을 보고 분위기, 폰트, 글자 크기, 모션을 가져옵니다. 히어로 영상도 ver1 것을 그대로 씁니다.
3. 와이어프레임을 보고 섹션 순서와 배치, 모바일 배치를 확인합니다. 보드를 직접 눌러 보면 움직임도 볼 수 있어요.
4. 세 가지를 합쳐 디자인을 시작합니다. 스타일은 ver1, 구조와 문구는 이 문서와 와이어프레임을 따릅니다.

## 개요

와이어프레임의 구조·문구·인터랙션을 그대로 구현하되, 비주얼 톤은 랜딩 v1을 따릅니다. 와이어프레임은 회색 박스로 배치만 잡은 상태라 색·폰트·이미지 스타일은 v1 기준으로 입혀 주세요.

- 참고 와이어프레임: [1%oM 오픈 전 랜딩페이지 와이어프레임](https://claude.ai/artifact/FmZFMhvDAi5HwsLE4ibLqr) (캔버스의 각 보드를 클릭하면 실제로 눌러볼 수 있어요)
- 히어로 영역: 랜딩 v1의 히어로 영상을 그대로 사용 (와이어프레임의 [히어로 이미지] 자리)
- 디자인: 참고 폴더의 ver1을 그대로 참고 (분위기, 폰트, 글자 크기, 모션)

| 보드 이름 | 화면 | 비고 |
| --- | --- | --- |
| Landing · Desktop | 랜딩 데스크톱 (1440) | 메인 |
| Landing · Mobile | 랜딩 모바일 (390) | 데스크톱과 같은 순서·문구 |
| Find Your Balance · 모달 흐름 | 퀴즈 모달 1~5단계 | 랜딩 CTA 버튼으로 열림 |
| Find Your Balance · 피부 타입 + 단계 선택 | 퀴즈 1단계 확정안 | 피부 타입 선택 시 단계(Mild·Moderate·Severe) 펼침 |
| Become a Partner · 신청 폼 / Mobile | 파트너 신청 페이지 | 별도 페이지 |

## 디자인 기준

분위기, 폰트, 글자 크기, 여백, 버튼, 모션은 모두 참고 폴더의 ver1을 따라 주세요. 와이어프레임의 회색 박스, 검정 버튼, 글자 크기는 배치를 보여주기 위한 자리 표시예요.

와이어프레임에서 가져갈 것은 섹션 순서, 배치, 문구, 인터랙션입니다. 모바일 배치는 Landing · Mobile 보드를 따라 주세요.

## 랜딩 섹션별 구성

섹션은 위에서부터 이 순서입니다: Header → Hero → What We Offer → 루틴 → 퀴즈 CTA → Upcoming Event → Our Partners → Founding Member → Footer. 문구는 아래 그대로 사용해 주세요(/ 는 줄바꿈 위치).

### 1. Header

- 로고 1%oM만. 스크롤해도 상단 고정(sticky)

### 2. Hero

- 영상: 랜딩 v1 히어로 영상 그대로. 데스크톱은 오른쪽, 모바일은 맨 위
- 제목: Beauty is Balance.
- 서브: True Beauty Begins with Harmony.
- 설명: A curated beauty & wellness platform / connecting mindful consumers with products, experiences, and meaningful connections.
- 버튼: Join Us to Find Your Balance → 퀴즈 모달 열림

### 3. What We Offer

- 순서: 라벨 What We Offer → 제목 → 모션 → 질문 → 강조 문장 → 설명 → 카테고리 카드 3개
- 제목: From skincare to inner wellness and everyday self-care, / 1%oM brings it all together.
- 모션: Outer Beauty · Inner Beauty · Wellness 카드 더미(각 6장)가 하나씩 1%oM 박스로 날아가 들어가고, 들어갈 때마다 박스 안 Outer / Inner / Wellness 칩이 켜짐
- 질문: Skincare here, wellness essentials there, experiences somewhere else?
- 강조 문장: True beauty begins when / inner wellness and outer beauty exist in harmony.
- 설명: We believe beauty and wellness work better together. / Thoughtfully curated products and experiences, all in one place.
- 카드 3개(이미지 + 제목 + 설명)
  - Outer Beauty: Curated across brands, / validated by experts and real users.
  - Inner Beauty: Ingredients, manufacturing, and testing, / made clear and simple.
  - Wellness Experiences: Classes vetted by our team, / easy to explore and book.

### 4. 루틴

- 질문: So many options, but not sure what’s right for you?
- 제목: The best of every brand, in one routine.
- 설명: More than a product list. / Thoughtfully curated for your skin, body, and lifestyle.
- 모션: 위에 Brand A·B·C 선반(각 5칸), 아래에 루틴 7칸. 선반에서 제품 5개가 하나씩 Step 2~6 칸으로 날아가 채워짐. Step 1(1%oM Hydrate)과 Step 7(1%oM Class Activities)은 처음부터 채워진 상태
- 모션 캡션: Example routine for Sensitive skin · Stress relief (예시는 민감성 피부 하나만)
- 단계 이름: Hydrate · Cleanser · Toner · Serum · Moisturizer · Wellness · Activities
- 혜택 3개(아이콘 + 두 줄): Cross-brand pairings / that work better together · Validated by experts / and real user testing · Handpicked / across brands
- 모바일: 루틴 7칸 한 줄, 혜택은 2열 카드(마지막 카드는 가로 전체)

### 5. 퀴즈 CTA

- 제목: Which routine fits you?
- 굵은 안내: Take our quick quiz.
- 설명: When we launch, / we’ll email you a personalized routine and product recommendations.
- 버튼: Join Us to Find Your Balance → 퀴즈 모달 열림

### 6. Upcoming Event

- 라벨 Upcoming Event, 왼쪽 이벤트 이미지 + 오른쪽 텍스트(모바일은 이미지 위)
- 1%oM Pop-up / Dec 12, 2026 · LA
- A day of curated beauty, / wellness classes, / and first looks.
- Join the waitlist for a chance to attend the pop-up.

### 7. Our Partners

- 제목: Our Partners
- 가치 문장: We believe beauty should be honest, proven, and in balance.
- 굵게: Believe in what we believe? / Let’s build something meaningful together.
- 기준 4개: Purpose-Driven Brands · Proven Quality · Full Transparency · Trusted Wellness Experts (설명은 와이어프레임 문구)
- Brands we're working with: 로고 가로 무한 흐름(마퀴)
- 하단: Let’s build something meaningful together. + Become a Partner 버튼(테두리형) → 파트너 신청 페이지

### 8. Founding Member

- 라벨 Founding Member Invitation
- 제목(두 줄 같은 크기): The First 1,000 / 1%oM Founding Members
- Open through December 20, 2026 (PT)
- 설명: We're welcoming our first 1,000 founding members / to be part of the community shaping what comes next at 1%oM.
- 진행 바: 91 / 1,000 spots claimed, 9%
- Founding Member Benefits(카드 제목보다 큰 제목) + 카드 3개: VIP Member Status · 1%oM Ambassador · Early Event Access (설명은 세 줄 고정)
- 버튼: Join Us to Find Your Balance → 퀴즈 모달 열림

### 9. Footer

- 1%oM 로고, © 2026 1percentofmiracle, Inc. · Los Angeles, CA
- Instagram · TikTok · Facebook · Privacy Policy · Contact

## 무엇을 누르면 무엇이 보이나

랜딩의 버튼 3개(Join Us to Find Your Balance)는 모두 같은 퀴즈 모달을 엽니다. 페이지 이동은 Become a Partner 하나뿐이에요.

| 위치 | 누르는 것 | 보이는 것 |
| --- | --- | --- |
| Hero | Join Us to Find Your Balance | 퀴즈 모달 1단계(Outer Beauty) |
| 퀴즈 CTA | Join Us to Find Your Balance | 퀴즈 모달 1단계 |
| Founding Member | Join Us to Find Your Balance | 퀴즈 모달 1단계 |
| Our Partners | Become a Partner | 파트너 신청 페이지로 이동 |
| Footer | Instagram · TikTok · Facebook | 각 공식 계정 새 탭 |
| Footer | Privacy Policy · Contact | 해당 페이지(기존 v1 링크) |
| 퀴즈 1단계 | 피부 타입 선택 | 바로 아래 단계 3개가 펼쳐짐, 나머지 타입은 흐려짐 |
| 퀴즈 1단계 | 단계(Mild·Moderate·Severe) 선택 | 타입 옆에 단계 표시, Next 활성화 |
| 퀴즈 1~3단계 | Next | 다음 단계 |
| 퀴즈 2~3단계 | Back | 이전 단계(선택 유지) |
| 퀴즈 모든 단계 | × | 모달 닫힘, 랜딩 그대로 |
| 퀴즈 4단계 | Join the waitlist | 완료 화면(5단계) |
| 퀴즈 5단계 | Follow us on Instagram | 인스타그램 새 탭 |
| 퀴즈 5단계 | Back to 1%oM | 모달 닫힘 |
| 파트너 신청 | Choose file | 파일 선택창, 고르면 파일 이름 표시 |
| 파트너 신청 | Submit | 폼 대신 감사 화면 |
| 파트너 신청 | ← Back to home / 로고 | 랜딩으로 이동 |

## Find Your Balance 퀴즈 모달

랜딩 위에 뜨는 모달이고, 질문 3개 → 이메일 → 완료 5단계입니다. 단계마다 상단에 1 / 3 진행 표시와 진행 바, 오른쪽에 × 닫기가 있고, 답을 고르기 전엔 Next가 비활성이에요.

1. **Outer Beauty · What's your skin type?** — Dry · Oily · Combination · Sensitive · Acne-Prone 중 하나. 버튼: Next
    - 타입을 누르면 그 바로 아래 단계 선택이 펼쳐짐. 다른 타입을 누르면 이전 것은 접힘
    - 선택한 타입 외 나머지 타입은 연하게
    - 단계 버튼 3개: 🙂 Mild · 😕 Moderate · 😣 Severe. 고르면 타입 오른쪽에 단계 글자 표시
    - 타입별 질문: How dry does your skin feel? / How oily does your skin get? / How uneven does your skin feel? / How easily does your skin react? / How severe are your breakouts?
    - 타입과 단계를 둘 다 골라야 Next 활성화
2. **Inner Beauty · What would you like support with?** — Energy & fatigue · Better sleep · Digestion & gut health · Stress & mood. 버튼: Back / Next
3. **Wellness Experiences · What would you love to experience?** — Relax & recharge · Move & strengthen · Find my balance · Connect & explore. 버튼: Back / Next
4. **이메일 입력** — Your routine is almost ready. / 안내 문구 / Email 입력 / 수신 동의 체크박스(I agree to receive emails from 1%oM. Unsubscribe anytime.) / Join the waitlist 버튼 / 아래에 혜택 3개 목록
    - 이메일 형식이 맞고 동의에 체크해야 버튼 활성화
    - 현재 안내 문구: When we launch, we'll email you the 1%oM routine and product picks for your type.
5. **완료** — 체크 아이콘 / You're on the list. / Your routine and product picks / will land in your inbox at launch. / Follow us on Instagram / Back to 1%oM

모바일은 화면 전체를 덮는 형태, 데스크톱은 랜딩 위에 뜨는 형태로 보여 주세요. 모달 모양과 열리고 닫히는 모션은 ver1 톤에 맞춰 주세요.

## Become a Partner 신청 페이지

랜딩과 별도 페이지입니다. 헤더(로고 + ← Back to home), 본문, 랜딩과 같은 푸터로 구성돼요. 모든 글자는 영어로 나와야 해서, 파일 첨부는 브라우저 기본 버튼 대신 직접 만든 버튼을 써 주세요.

- 라벨: Partner with 1%oM
- 제목: Become a Partner
- 굵고 크게: Do we share the same vision?
- 설명: Join a community of brands and wellness experts / who believe in beauty, wellness, and balance.

| 항목 | 입력 방식 | 필수 | 안내 문구 |
| --- | --- | --- | --- |
| Company name | 한 줄 텍스트 | 필수 | Your brand or company |
| Email | 이메일 | 필수 | you@company.com |
| Message | 여러 줄(6줄) | 필수 | Tell us about your brand, products, or classes. |
| Attachment | 파일 1개, Choose file 버튼 | 선택 | Brand deck, product sheet, or portfolio · PDF, JPG, PNG up to 20MB |

- 파일을 고르기 전엔 No file chosen, 고르면 파일 이름 표시
- Submit을 누르면 폼 자리가 감사 화면으로 바뀜: 체크 아이콘 / Thank you for reaching out. / Our team will review your submission / and get back to you by email. / Back to home
- 모바일은 같은 내용을 가운데 정렬

## 데이터·확인 필요 사항

퀴즈 답변과 이메일은 한 건으로 묶어 저장해 주세요. 오픈 시 타입별 루틴 메일 발송과 초기 큐레이션 근거로 씁니다.

| 데이터 | 내용 |
| --- | --- |
| 퀴즈 응답 | email, 피부 타입, 피부 단계(Mild/Moderate/Severe), 몸 컨디션, 원하는 경험, 수신 동의 여부, 가입 시각 |
| 파트너 신청 | 회사명, 이메일, 내용, 첨부파일, 신청 시각 |
| 파운딩 멤버 수 | 진행 바의 91 / 1,000은 가입자 수와 연동하는 것을 전제로 함 |

구현 전에 정해야 할 것:

- [ ] 파트너 신청을 받을 이메일 주소와 첨부 용량 제한(현재 가안 20MB)
- [ ] 진행 바를 실제 가입자 수와 연동할지, 빼고 1,000명 한정만 표기할지
- [ ] 오픈 예정 시기(현재 When we launch로만 표기)
- [ ] 퀴즈 4단계 안내 문구를 랜딩 CTA와 맞출지(랜딩은 personalized routine, 모달은 for your type)
- [ ] 공식 SNS 계정 주소, Privacy Policy·Contact 링크
