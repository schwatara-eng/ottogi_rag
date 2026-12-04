<div align="center">

<sub>SLIDE 01 / 07</sub>

# 🏢 오뚜기 기업 규정 Q&A

### 공개된 규정을 근거로, 출처가 붙은 답을.

오뚜기가 공개한 기업 규정·방침·보고서 PDF를 근거로 질문에 답하는 Streamlit 앱

`Python` · `Streamlit` · `pypdf` · `OpenAI API` · `RAG`

</div>

<br>

---

<sub>SLIDE 02 / 07</sub>

## 🔎 무엇을 하나

> **키워드로 근거를 먼저 찾고, 찾은 근거만 OpenAI 모델에 넘겨 출처(파일명·쪽수)가 붙은 답변을 만든다.**

수록 PDF **13개** · 핵심 근거 **28개** · 조항별 본문 **284개**.

```
검색어 입력 → 근거 찾기 → 질문 입력 → 답변 받기
키워드 매칭    PDF·CSV·안내서   궁금한 점      gpt-4.1-mini · 파일명·쪽수 출처
```

<br>

---

<sub>SLIDE 03 / 07</sub>

## 🧰 주요 기능

| 기능 | 내용 |
| :--- | :--- |
| **주제별 핵심 근거** | `ottogi_facts.csv`의 대표 근거를 분야별로 골라 보고, 원문 파일·쪽·조항을 함께 확인 |
| **키워드 검색** | PDF 본문, 인덱스 CSV, 안내서(MD)를 통틀어 검색어가 들어간 부분을 앞뒤 문맥과 함께 보여 준다 (띄어쓰기가 달라도 찾음) |
| **근거 기반 답변** | 검색으로 찾은 근거만 모아 `gpt-4.1-mini`에 전달하고, 판단마다 원문 PDF 파일명과 쪽수를 출처로 붙인다 |

**답변 원칙**

- 행위의 **정의 / 금지 조건 / 승인 예외**를 구분해 설명한다
- OCR로 읽은 자료가 불명확하면 **원문 확인이 필요하다**고 안내한다
- 근거가 부족하면 **"제공된 자료로는 확인할 수 없습니다."** 라고 답한다

<br>

---

<sub>SLIDE 04 / 07</sub>

## ⚙️ 동작 방식 — 키워드 검색 RAG

```
data/ 폴더 자료 읽기 ──▶ 검색 단위로 쪼개기 ──▶ 키워드 매칭 ──▶ 매칭된 근거 + 질문 ──▶ LLM 답변(출처 포함)
```

| 자료 | 검색 단위 |
| :--- | :--- |
| PDF | 쪽 |
| `ottogi_policy_index.csv` | 행 (조항별 정리본) |
| `ottogi_facts.csv` | 근거ID |
| `ottogi_policy_guide.md` | `##` 섹션 |

> 💡 임베딩·벡터 DB 없이 **키워드 검색으로 근거를 고르는(retrieval) 간단한 RAG 구조**다.

<br>

---

<sub>SLIDE 05 / 07</sub>

## 📂 수록 자료 (`data/`)

| 구분 | 파일 |
| :--- | :--- |
| 이사회·지배구조 | 이사회규정, 감사위원회 규정, ESG위원회 규정, 기업지배구조헌장, 2025 기업지배구조보고서 |
| 윤리·인권 | 임직원 윤리규정, 인권경영 이행지침, 협력사 행동규범 |
| 경영방침 | 환경경영 실천 방침, 안전보건환경 경영방침, 정보보호 경영방침, 지속가능한 원재료 조달 정책 |
| 보고서 | 2026 오뚜기 지속가능경영보고서 |
| 정리 자료 | `ottogi_facts.csv` (핵심 근거 28개), `ottogi_policy_index.csv` (조항별 본문 284개, PDF 텍스트/OCR 추출), `ottogi_policy_guide.md` (규정 읽기 안내서) |

<sub>쪽수는 PDF 뷰어에서 첫 페이지를 1쪽으로 센 번호다.</sub>

<br>

---

<sub>SLIDE 06 / 07</sub>

## 💻 실행 방법

**1. 설치**

```bash
git clone https://github.com/schwatara-eng/ottogi_rag.git
cd ottogi_rag
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install streamlit openai pypdf
```

**2. API 키 설정** — `.streamlit/secrets.toml`을 만들고 OpenAI API 키를 넣는다

```toml
OPENAI_API_KEY = "sk-..."
```

<sub>이 파일은 `.gitignore`에 포함돼 있어 커밋되지 않는다.</sub>

**3. 실행**

```bash
streamlit run app.py
```

| 기술 | 쓰임 |
| :--- | :--- |
| Python, Streamlit | 앱 화면 |
| pypdf | PDF 텍스트 추출 |
| OpenAI Responses API (`gpt-4.1-mini`) | 근거 기반 답변 생성 |

<br>

---

<sub>SLIDE 07 / 07</sub>

## 💬 사용 예시

**1.** **검색할 단어**에 `접대` 입력 → 관련 근거 목록 확인

**2.** **궁금한 점**에 `규정에서 접대에 해당하는 행위는 무엇인가요?` 입력

**3.** **답변 받기** 클릭 → 출처가 붙은 답변 확인

> 🔎 답변은 검색어로 찾은 근거만 쓴다. 질문과 관련된 핵심 단어를 검색어로 넣어야 정확하다.
>
> ⚠️ 수록된 PDF는 오뚜기가 공개한 자료이며, 앱 답변은 참고용이다. 정확한 판단은 반드시 원문 조항을 확인한다.

<div align="center">

<br>

**찾은 근거만큼만, 답한다.**

</div>
