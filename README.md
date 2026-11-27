# Python 기초와 Streamlit 실습

Python 데이터 타입과 제어 흐름부터 객체지향, 파일 처리, 간단한 웹 UI까지 다룬 학습 저장소입니다.

## 대표 실습

- [운전 콘솔 앱](_06_oop/06_homework/_01_car_answer.ipynb)에서 차량 상태를 관리하는 `Car`, 운전자 동작을 맡는 `Driver`, 입력을 처리하는 `Menu`로 역할을 나눴습니다.
- [엑셀·PDF 읽기](_08_io/_03_excel_pdf_io.ipynb)에서 `openpyxl`과 `pypdf`로 문서 데이터를 읽습니다.
- [Streamlit 상태 관리](_10_streamlit/01_basics/_05_session_state.py)에서 버튼을 눌러 스크립트가 다시 실행되어도 `st.session_state`에 카운터 값을 유지합니다.

## 실행

기초 스크립트는 저장소 루트에서 `python _01_variable/_01_hello_python.py`로 실행합니다. 노트북은 Jupyter에서 열고, Streamlit 예제는 `python -m pip install streamlit` 후 아래 명령으로 실행합니다.

```bash
python -m streamlit run _10_streamlit/01_basics/_05_session_state.py
```
