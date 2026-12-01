# AI 데이터센터 토론 보고서 — 자료 정리 노트

> 이 노트는 **직접 쓰기 위한 재료**입니다. 문장은 일부러 메모 형태로만 적었습니다.
> 본문은 본인 말로 쓰고, 수치는 반드시 원문 링크를 열어 확인한 뒤 인용하세요.

---

## A. 입장 고르기 — 3가지 선택지

### 선택지 1: "AI 거품론이 더 타당하다"
- 핵심 논리: 투자 속도 ≫ 매출 속도, 회수 구조 불확실
- 근거
  - Sequoia: 인프라 회수에 연 6,000억 달러 매출 필요 (Cahn, 2024)
  - Bain: 2030년 필요 매출 연 2조 달러, 비용 절감을 감안해도 8,000억 달러 부족 (Bain & Company, 2025)
  - MIT NANDA: 기업 95%가 P&L 효과 없음 (MIT NANDA, 2025)
  - GPU 감가상각 논쟁: Burry는 하이퍼스케일러 5곳이 2026~2028년 감가상각을 누적 1,760억 달러 과소계상한다고 주장
- 예상 반론 → 대응 준비 필요
  - "Azure는 연 1,000억 달러를 넘었고 43% 성장 중" → 클라우드 전체 매출이지 AI 순수익은 아니라는 점, 투자 증가율과 비교하기
  - "MIT 연구는 표본이 작다" → 인정하면서 Bain이나 Goldman 같은 다른 근거로 보완

### 선택지 2: "선제적 인프라 확보가 더 타당하다"
- 핵심 논리: 인프라는 늦으면 따라잡기 어렵고, 수요는 실제로 늘고 있음
- 근거
  - Microsoft AI 연 환산 매출 370억 달러, 전년 대비 123% 증가 (2026.4)
  - Azure 연 매출 1,000억 달러 돌파, 분기 성장률 43% (2026.7)
  - Gartner가 2026년에만 AI 지출 전망을 세 번 상향 (2.52조 → 2.59조 → 2.67조 달러)
  - 닷컴 버블 때 깔린 광케이블이 이후 인터넷·클라우드 기반이 됨
- 예상 반론 → 대응 준비 필요
  - "광케이블은 수십 년 가지만 GPU는 몇 년이면 구형" → 건물, 전력, 냉각 설비는 오래간다는 점으로 구분하기
  - "버블 때 깔린 인프라는 남았지만 투자한 회사들은 망했다" → 지금 투자자는 현금흐름이 탄탄한 빅테크라는 차이

### 선택지 3: 조건부 입장 (차별화하기 좋음)
- 예시: "인프라 확보 자체는 필요하지만, 현재의 속도와 자금 조달 방식에는 거품 요소가 있다"
- 구분 기준을 세우면 논리가 깔끔해짐
  - 자산 수명: 장기 자산(부지, 전력, 건물)과 단기 자산(GPU)
  - 투자 주체: 현금이 많은 빅테크와 부채 의존 기업 및 신생 업체
  - 수요 성격: 이미 확인된 수요(클라우드, 코딩 보조)와 기대 수요(AGI, 에이전트)
- 마지막에 본인이 생각하는 대안 제시 (단계적 투자, 전력 확보 우선 등)

→ **어느 쪽이든 괜찮습니다. 루브릭은 입장보다 '근거와 논리적 일관성'을 봅니다.**

---

## B. 섹션별 개요 (주장 + 근거 짝짓기)

### 1. 서론
| 쓸 내용 | 붙일 근거 |
|---|---|
| 전통 DC(CPU, 범용)와 AI DC(GPU, 고밀도 전력·냉각)의 차이 | McKinsey "Beyond compute" 또는 IEA 보고서 |
| 투자 규모가 역사상 유례없음 | 빅테크 4사 2026 CAPEX 약 7,300억 달러 (각 사 IR 확인) |
| 그런데 매출이 따라오는지가 논쟁거리 | Sequoia, Goldman Sachs |
| 그래서 이 보고서는 ~를 분석한다 | (본인 문장) |

### 2-1. 비즈니스 패러다임
- 비용 센터 → 생산 설비 (연산 능력 = 상품)
- 판매 모델 변화: 서버 임대 → GPU 임대(GPUaaS), API 과금, 구독형(Copilot 등)
- 장치산업화: 대규모 선투자 + 긴 회수 기간 → 반도체 팹, 통신망과 비교
- 근거: McKinsey(2025) 6.7조 달러 중 AI용 5.2조 달러

### 2-2. 가치 시스템 (Porter의 value system 개념을 쓰면 경영학적으로 좋음)
- 상류: 칩·하드웨어(NVIDIA, SK하이닉스 HBM) → McKinsey는 투자의 60%(3.1조 달러)가 이 단계로 간다고 봄
- 중류: 전력·냉각·건설 → IEA는 2030년 데이터센터 전력이 약 945TWh로 두 배 늘 것으로 전망
- 데이터센터 운영: 하이퍼스케일러, 코로케이션, 네오클라우드(CoreWeave 등)
- 하류: 모델 개발사(OpenAI 등) → 기업 고객 → 최종 소비자
- **분석 포인트**: 현재 확실하게 돈을 버는 곳은 상류(칩)이고, 하류(서비스)의 수익성은 불확실함 → 이 구조 자체가 거품 논쟁의 핵심

### 2-3. 사례 (2~3개 고르기)
| 사례 | 핵심 내용 | 출처 |
|---|---|---|
| Stargate (미국) | 5,000억 달러 규모로 OpenAI·Oracle·SoftBank 합작. 애빌린 8개 동 중 약 4개 가동, 0.3GW 이하. 2029년 9GW 이상 목표 | OpenAI 블로그, Epoch AI(2026) |
| Microsoft | Azure 1,000억 달러 돌파, 분기 CAPEX 410억 달러(+69%) → 투자와 매출이 함께 늘어나는 사례 | Fortune(2026.7.29), GeekWire |
| SK·AWS 울산 (국내) | 103MW, GPU 약 6만 장, 2027년 가동 목표. 투자액은 보도마다 다름(3.4조/5.5조/7조원) → 공식 보도자료 확인 필요 | SK텔레콤 뉴스룸, 한국경제 |
| 네이버 각 세종 (국내) | 엔비디아와 기가와트급 AI 팩토리 추진(각 세종의 4배). '소버린 AI' 논리. 글로벌 대비 규모가 작다는 한계도 지적됨 | 뉴시스(2026.6.8), 네이버 보도자료 |

→ 해외 1~2개와 국내 1개를 섞으면 "한국 기업은 어떻게 해야 하나"까지 연결할 수 있어 좋습니다.

### 2-4. 대립 쟁점 (Trade-off)
| 쟁점 | A쪽 | B쪽 |
|---|---|---|
| 투자 타이밍 | 과잉투자 → 유휴 자산, 감가상각 부담 | 과소투자 → 경쟁에서 밀려 시장 상실 |
| 회수 구조 | 단기 ROI 불확실 (Bain 8,000억 달러 부족) | 장기 플랫폼 지배력 확보 |
| 자산 수명 | GPU는 2~3년이면 구형 (Burry) | 4~6년 사용 가능, 하위 업무로 재배치 (Nvidia, CoreWeave) |
| 외부 비용 | 전력·환경 부담 (IEA: 미국 전력 수요 증가분의 약 절반) | 지역 일자리와 산업 효과 (울산 사례) |

### 2-5. 비판적 의견
- A에서 고른 입장 + 근거 3개 이상 + 예상 반론에 대한 재반박
- **비판적 의견 점수를 올리는 팁**: 자료 자체의 한계를 짚기
  - MIT 95%는 표본이 작음
  - 빅테크 CAPEX는 회사마다 리스 포함 여부와 회계연도가 다름
  - Bain이나 McKinsey의 수치는 '전망'이지 확정치가 아님

### 3. 결론 (느낀 점)
- 본인 경험만 쓰면 됨
- 예: 처음 생각과 달라진 점, 자료마다 수치가 달라서 고민한 점, 경영학 수업 개념과 연결된 부분

---

## C. 참고문헌 (APA 7판 형식 예시)

> 본문 인용 예시: "...연 6,000억 달러의 매출이 필요하다(Cahn, 2024)."
> 직접 열어서 확인한 자료만 목록에 남기세요.

- Bain & Company. (2025, September 23). *$2 trillion in new revenue needed to fund AI's scaling trend* [Press release]. https://www.bain.com/about/media-center/press-releases/20252/$2-trillion-in-new-revenue-needed-to-fund-ais-scaling-trend---bain--companys-6th-annual-global-technology-report/
- Cahn, D. (2024, June 20). *AI's $600B question*. Sequoia Capital. https://www.sequoiacap.com/article/ais-600b-question/
- Epoch AI. (2026). *OpenAI Stargate: Where the US sites stand*. https://epoch.ai/publications/openai-stargate-where-the-us-sites-stand
- Gartner. (2026, September 16). *Gartner forecasts worldwide AI spending to grow 49.5% in 2026* [Press release]. https://gartner.com/en/newsroom/press-releases/2026-09-16-gartner-forecasts-worldwide-ai-spending-to-grow-49-point-5-percent-in-2026
- Goldman Sachs. (2024, June). *Gen AI: Too much spend, too little benefit?* (Top of Mind, Issue 129). https://www.goldmansachs.com/insights/top-of-mind/gen-ai-too-much-spend-too-little-benefit
- International Energy Agency. (2025). *Energy and AI*. https://www.iea.org/reports/energy-and-ai/executive-summary
- McKinsey & Company. (2025, April 28). *The cost of compute: A $7 trillion race to scale data centers*. https://www.mckinsey.com/industries/technology-media-and-telecommunications/our-insights/the-cost-of-compute-a-7-trillion-dollar-race-to-scale-data-centers
- MIT NANDA. (2025). *The GenAI divide: State of AI in business 2025*. (원문 링크 직접 확인 필요. 보도 기사: https://www.theregister.com/2025/08/18/generative_ai_zero_return_95_percent)
- OpenAI. (2025). *Building the compute infrastructure for the intelligence age*. https://openai.com/index/building-the-compute-infrastructure-for-the-intelligence-age/
- Fortune. (2026, July 29). *Microsoft Azure tops $100 billion in annual revenue*. https://fortune.com/2026/07/29/microsoft-azure-100-billion-annual-revenue-earnings-revenue-cloud-ai/
- Tom's Hardware. (2025). *GPU depreciation could be the next big crisis coming for AI hyperscalers*. https://www.tomshardware.com/tech-industry/gpu-depreciation-could-be-the-next-big-crisis-coming-for-ai-hyperscalers-after-spending-billions-on-buildouts-next-gen-upgrades-may-amplify-cashflow-quirks
- 뉴시스. (2026, 6월 8일). *네이버-엔비디아, 국내 최초 기가와트급 AI팩토리 짓는다*. https://www.newsis.com/view/NISX20260608_0003659640
- 한국경제. (2025, 8월 29일). *SK·AWS, 울산에 AI센터 착공… 비수도권 최대*. https://www.hankyung.com/article/202508290952i
- SK텔레콤 뉴스룸. *울산 AI 데이터센터 관련 보도자료*. https://news.sktelecom.com/214708

추가로 확인하면 좋은 원자료:
- Microsoft, Alphabet, Amazon, Meta 각 사 IR 페이지의 최신 실적 발표 (CAPEX 수치는 여기서 직접 인용)
- McKinsey, *Beyond compute: Infrastructure that powers and cools AI data centers* (전통 DC와 AI DC의 차이를 설명할 때)

---

## D. 제출 전 루브릭 자가 점검

- [ ] **주제 이해**: 서론에서 "거품론 vs 선제 투자론"이라는 쟁점이 명확하게 드러나는가?
- [ ] **근거 제시**: 주장마다 출처가 달려 있는가? 공지에 나온 Gartner, IDC, McKinsey, IB 보고서를 최소 3개 이상 썼는가?
- [ ] **논리 일관성**: 본론의 Trade-off 분석과 비판적 의견이 같은 방향인가? 반론을 다뤘는가?
- [ ] **전달력**: 표나 그림 1~2개(예: 가치 시스템 도식, 쟁점 비교표)를 넣었는가?
- [ ] 분량: 5~10쪽 (표지, 목차, 참고문헌 제외), 본문 11pt, 줄 간격 160%, 여백 상하 20mm·좌우 30mm, PDF
- [ ] 마감: 2026년 12월 7일(월) 23:59
