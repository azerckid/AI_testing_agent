# AI Agent Workflow Testing

LangGraph와 Gemini를 활용한 이메일 처리 워크플로우 및 테스트 프로젝트입니다.

## 프로젝트 소개

이 프로젝트는 수신된 이메일을 분석하여 자동으로 분류하고, 우선순위를 매기며, 적절한 응답 초안을 작성하는 AI 에이전트 워크플로우를 구현합니다. 또한, **LLM-as-a-Judge** 패턴을 도입하여 AI가 생성한 응답을 또 다른 AI가 평가하는 자동화된 테스트 환경을 구축했습니다.

### 주요 기능

1.  **이메일 분류 (Categorize Email)**: 이메일 내용을 분석하여 `urgent`, `normal`, `spam` 중 하나로 분류합니다.
2.  **우선순위 할당 (Assign Priority)**: 분류된 카테고리와 내용을 바탕으로 1~10점 사이의 우선순위 점수를 부여합니다.
3.  **응답 초안 작성 (Draft Response)**: 카테고리에 맞춰 적절한 톤앤매너로 답장 초안을 생성합니다.
4.  **자동화 테스트 (Automated Testing)**: `pytest`를 사용하여 전체 워크플로우 및 개별 노드를 테스트합니다.
    *   **LLM-as-a-Judge**: 생성된 응답이 모범 답안과 얼마나 유사한지 AI가 채점하여 테스트 통과 여부를 결정합니다.

## 설치 및 설정

### 1. 의존성 설치

`uv`를 사용하여 의존성을 설치합니다.

```bash
uv sync
```

### 2. 환경 변수 설정

`.env` 파일을 생성하고 Google Gemini API 키를 설정해야 합니다.

```bash
GOOGLE_API_KEY=your_api_key_here
```

## 사용 방법

### 테스트 실행

이 프로젝트의 핵심은 테스트 코드에 있습니다. 다음 명령어로 테스트를 실행하세요.

```bash
uv run pytest tests.py
```

### 테스트 구성 (`tests.py`)

*   `test_full_graph`: 전체 워크플로우가 예상대로 동작하는지 검증합니다. (점수 범위 검증 포함)
*   `test_individual_nodes`: 각 노드(함수)가 독립적으로 올바른 출력을 내는지 검증합니다.
    *   `draft_response` 테스트 시 `judge_response` 함수를 통해 AI 응답 품질을 평가합니다.
*   `test_partial_execution`: 그래프의 중간 상태를 수정하고 부분적으로 실행하는 기능을 검증합니다.

## 기술 스택

*   **Language**: Python 3.13+
*   **Framework**: LangGraph, LangChain
*   **AI Model**: Google Gemini (gemini-2.5-flash)
*   **Testing**: Pytest
*   **Package Manager**: uv
