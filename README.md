# RAG 실습

RAG(Retrieval-Augmented Generation) 강의 실습과 정리 자료를 모아둔 저장소입니다.

## 폴더 구조

```
rag/
├─ lecture-notes/     강의별 정리 자료 (Markdown)
├─ notebooks/         실습 노트북 (.ipynb)
│   ├─ practice.ipynb
│   ├─ 1장1강 RAG의 개념과 구조 실습문제.ipynb
│   └─ 1장2강 문서 전처리와 청킹 실습문제.ipynb
├─ data/
│   ├─ raw/           원본 문서
│   │   ├─ sample_company_policy.pdf
│   │   ├─ 2026_국민취업지원제도_참여자수첩.pdf             (git 제외)
│   │   └─ 한국산업인력공단_NCS_능력단위별_훈련정보_20241024.csv (git 제외)
│   └─ processed/     파싱·전처리 결과 (노트북 실행 시 생성)
├─ originals/         수정 전 원본 보관 (README.md에 변경 내역)
├─ main.py            uv 기본 엔트리 파일
├─ pyproject.toml     프로젝트 의존성 (uv)
└─ .env               API 키 (git에 올리지 않음)
```

## 실행 환경

```bash
uv sync
```

`.env`에 `OPENAI_API_KEY`를 설정한 뒤 `notebooks/`의 노트북을 실행합니다.
노트북은 `notebooks/` 폴더 기준 상대경로(`../data/...`)로 데이터를 불러옵니다.

> 용량이 큰 원본(참여자수첩 PDF, NCS CSV)은 `.gitignore`에 올라가 있어 저장소에 포함되지 않습니다.
> 새로 받은 환경에서는 두 파일을 `data/raw/`에 직접 넣어야 합니다.

> 강의자료(`lecture-notes/`)의 코드는 원문 그대로 작업 폴더에 파일이 있다고 가정합니다.
> 노트북에 옮겨 쓸 때는 경로를 `../data/raw/...`, `../data/processed/...`로 바꿔야 합니다.
