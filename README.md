# RAG 실습

RAG(Retrieval-Augmented Generation) 강의 실습과 정리 자료를 모아둔 저장소입니다.

## 폴더 구조

```
rag/
├─ 1장1강 RAG의 개념과 구조 실습문제.ipynb
├─ 1장2강 문서 전처리와 청킹 실습문제.ipynb
├─ practice.ipynb / practice_parsing.ipynb   개인 작업 노트북 (git 제외)
├─ sample_company_policy.pdf
├─ 2026_국민취업지원제도_참여자수첩.pdf             (git 제외)
├─ 한국산업인력공단_NCS_능력단위별_훈련정보_20241024.csv (git 제외)
├─ parsed_document.* / cleaned_document.json  파싱·전처리 결과
├─ lecture-notes/     강의별 정리 자료 (Markdown)
├─ originals/         수정 전 원본 보관 (README.md에 변경 내역)
├─ main.py            uv 기본 엔트리 파일
├─ pyproject.toml     프로젝트 의존성 (uv)
└─ .env               API 키 (git에 올리지 않음)
```

실습 노트북과 데이터는 모두 루트(실행 폴더)에 둡니다. 수업 코드가 같은 폴더에 파일이 있다고 가정하기 때문입니다.

## 실행 환경

```bash
uv sync
```

`.env`에 `OPENAI_API_KEY`를 설정한 뒤 루트의 노트북을 실행합니다.
데이터는 노트북과 같은 폴더에서 파일 이름만으로 불러옵니다.

> 용량이 큰 원본(참여자수첩 PDF, NCS CSV)은 `.gitignore`에 올라가 있어 저장소에 포함되지 않습니다.
> 새로 받은 환경에서는 두 파일을 루트에 직접 넣어야 합니다.
