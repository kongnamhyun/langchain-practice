# LangChain 실습

2024년 12월 ~ 2025년 1월 AI 교육 과정에서 LangChain을 배우며 작성한 실습 노트북입니다. 프롬프트 작성부터 문서 로딩과 분할까지, RAG를 만들기 전에 필요한 기초를 다룹니다.

| 폴더 | 내용 |
|---|---|
| [`01_prompt`](01_prompt) | LCEL 체인, PromptTemplate, ChatPromptTemplate, Few-shot, 유사도 기반 예시 선택 |
| [`02_output_parser`](02_output_parser) | Pydantic, 쉼표 구분 목록, Structured, JSON 출력 파서 |
| [`03_document_loader`](03_document_loader) | PDF, CSV, Excel, Word, PowerPoint, 웹, 디렉터리, Upstage, LlamaParse 로더와 파일 형식별 로더 선택 |
| [`04_text_splitter`](04_text_splitter) | 문자, 재귀, 토큰, 의미 기반, 코드, Markdown·HTML 제목 기준 분할 |
| [`05_exercise`](05_exercise) | 국가별 현재 시간 출력 과제, LangSmith 연결 설정 |

## 참고

- Google Colab에서 작성했습니다. 수업 예제를 따라 하며 작성한 코드가 포함되어 있습니다.
- 실행하려면 노트북의 빈 API 키 자리에 본인 키를 넣어야 합니다. **키를 넣은 파일은 커밋하지 마세요.**
- 수업에서 쓴 PDF, CSV 등 데이터 파일은 포함하지 않았습니다.
- 당시 라이브러리 버전으로 작성해 최신 LangChain에서는 일부 코드가 동작하지 않을 수 있습니다.
