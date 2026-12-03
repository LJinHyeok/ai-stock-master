# AI Stock Master

주식 분석 전문가용 프로그램입니다. Python과 Streamlit을 기반으로 구축되었습니다.

## 특징

- **실시간 데이터**: Yahoo Finance API를 통한 주식 데이터 수집
- **전문가 분석**: 다양한 기술적 보조지표 (MA, RSI, MACD 등) 제공
- **시각화**: Plotly를 이용한 인터랙티브 차트

## 설치 방법

1. 가상환경 생성 및 활성화 (권장):

    ```bash
    python -m venv venv
    # Windows
    .\venv\Scripts\activate
    # Mac/Linux
    source venv/bin/activate
    ```

2. 의존성 설치:

    ```bash
    pip install -r requirements.txt
    ```

## Gemini API 키 설정

로컬에서 프로젝트 루트에 `.streamlit/secrets.toml`을 만들고 다음 형식으로 설정합니다. Streamlit Community Cloud에서는 앱의 **Settings → Secrets**에 같은 TOML을 입력합니다.

```toml
GEMINI_API_KEY = "여기에_새_키_입력"
```

WSL/Bash에서는 앱을 실행할 셸에서 키를 숨김 입력해 환경변수로 전달할 수도 있습니다.

```bash
read -rsp 'Gemini API 키: ' GEMINI_API_KEY
printf '\n'
export GEMINI_API_KEY
```

`.streamlit/secrets.toml`과 실제 키를 Git에 커밋하지 마세요.

## 실행 방법

```bash
streamlit run app.py
```
