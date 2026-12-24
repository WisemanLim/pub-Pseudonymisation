# Pseudonymisation

개인정보 가명화/익명화 도구입니다.

## 개요

결합키 생성 및 일련번호 부여를 통한 개인정보 가명화 처리 도구입니다. 결합키관리기관 전달용과 결합전문기관 전달용 파일을 별도로 생성합니다.

## 주요 기능

- SHA-256 해시 기반 결합키 생성
- Hexa 인코딩 또는 Base64 인코딩 지원
- 일련번호 자동 부여
- Salt 값 사용 가능
- 결합키관리기관/결합전문기관 전달용 파일 분리 생성

## 사용 방법

```bash
python pseudonymisation.py --filename <입력파일.csv> --columns "컬럼1,컬럼2,컬럼3" [--salt <salt값>]
```

### 예제

```bash
# 기본 사용 (Salt를 임의로 생성)
python pseudonymisation.py --filename sample_small_1000_utf8.csv --columns "이름,성별,나이"

# Salt 값 지정
python pseudonymisation.py --filename sample_small_1000_utf8.csv --columns "이름,성별,나이" --salt "custom_salt_value"
```

## 요구사항

- Python 3.12
- pandas

## 설치

### uv 설치

#### Windows
```powershell
# PowerShell에서 실행
irm https://astral.sh/uv/install.ps1 | iex
```

#### macOS / Linux
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

설치 후 터미널을 재시작하거나 다음 명령어로 PATH에 추가:
```bash
export PATH="$HOME/.cargo/bin:$PATH"
```

### 가상환경 설정

```bash
# Python 3.12 가상환경 생성
uv venv --python 3.12

# 가상환경 활성화
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

### 패키지 설치

```bash
# uv를 사용한 패키지 설치
uv pip install -r requirements.txt
```

## 파일 구조

- `pseudonymisation.py`: 메인 스크립트
- `salt.salt`: Salt 값 저장 파일 (자동 생성)

## 출력 파일

- `결합키관리기관_전달용.csv`: 결합키와 일련번호만 포함
- `결합전문기관_전달용.csv`: 일련번호와 결합대상정보 포함

## 알고리즘

1. 지정된 컬럼들을 결합하여 문자열 생성
2. Salt 값 추가
3. SHA-256 해시 생성
4. Hexa 인코딩 (또는 Base64 인코딩)
5. 일련번호 부여

## 보안 고려사항

- `--salt`를 생략하면 실행할 때마다 임의의 Salt를 생성합니다. 같은 결합키를 다시 만들거나 다른 기관과 결합하려면 같은 Salt를 `--salt`로 지정하세요.
- 사용한 Salt는 `salt.salt`에 평문으로 저장되며 실행할 때마다 덮어씁니다. 안전하게 관리하고 커밋하지 마세요.
- `결합전문기관_전달용.csv`에는 이름, 휴대폰번호 등 원본 컬럼이 그대로 포함됩니다. 실제 데이터라면 전달 전에 직접 식별정보를 제거하세요.
- 저장소에 포함된 `*_전달용*.csv`는 이전 버전의 고정 기본 Salt로 생성한 예제이므로 현재 스크립트의 결과와 결합키가 다릅니다.
- 원본 데이터는 별도로 보관하세요.
- 결합키는 원래 데이터로 역변환할 수 없습니다.

---

해당 프로젝트는 Examples-Python의 Private Repository에서 공개 가능한 수준의 소스를 Public Repository로 변환한 것입니다.

