# Bash 스크립트 작성 및 리팩토링 규칙 (Bash Script Rules)

## 1. 개요 및 목적 (Context & Purpose)
`shellscripts` 저장소 내 모든 CLI 도구의 일관된 인터페이스 품질을 보장하고, 쉘 스크립트 실행 시 발생할 수 있는 런타임 오류(단어 분리, 미인용 변수, 호환성 결여 등)를 원천 차단하기 위한 개발 및 리팩토링 표준을 정의합니다.

## 2. 핵심 준수 사항 (Core Constraints)

### 2.1 스크립트 및 자동완성(.completion) 파일 쌍 동시 생성
- 실행 가능한 Bash 스크립트(확장자 없음 또는 `.sh`)를 신규 작성하거나 구조를 변경할 때는 반드시 대응하는 Bash 자동완성 파일(`<스크립트명>.completion`)을 1:1 쌍으로 동시에 생성 및 현행화하십시오.

### 2.2 상단 헤더 메타데이터 및 섹션 분리 규격
- **사용자 정보 및 사용법 (User Information & Usage)**:
  - 실행 스크립트와 `.completion` 파일 최상단에는 반드시 동일한 포맷의 메타데이터 헤더를 포함하십시오.
  - `@author`, `@title`, `@license`, `@since`, `@desc`(지원 OS 명시), `@installation` 항목을 누락 없이 작성하십시오.
  - `@title`은 기본 템플릿 문구(`search files` 등)를 지양하고 실제 스크립트의 기능과 역할을 정확히 반영하십시오.
- **Bash 자동완성 파라미터 설명 (Bash Completion Parameter Description)**:
  - `COMP_WORDS`, `COMP_CWORD`, `COMP_LINE`, `COMPREPLY` 및 `$1`, `$2`, `$3`에 대한 설명 섹션은 **오직 Bash 자동완성(`.completion`) 파일에만 작성**하십시오.
  - **실행 스크립트 파일(`.sh` 등)에는 자동완성 파라미터 설명 섹션을 절대 포함하지 마십시오**.

### 2.3 파라미터 및 옵션 명명 규칙 (Long Option 전용, 엄격 준수)
- **Long Option 전용**: 모든 파라미터와 옵션은 반드시 이중 하이픈 기반의 **Long Option**(`--option`, `--file`, `--help`, `--target` 등)만 사용하십시오.
- **Short Option 절대 사용 금지**: 단일 하이픈 기반의 **Short Option(`-o`, `-f`, `-h` 등)은 일절 허용하지 않습니다**.
- **적용 범위 (예외 없음)**:
  - `help()` 함수 내 Usage 출력문 (`--help`만 허용, `-h` 배제)
  - CLI 인자 파싱 루프 (`while [[ $# -gt 0 ]]` 및 `case "$1" in`)
  - Bash 자동완성 스크립트(`.completion`) 후보 단어 목록
  - `README.md` 파라미터 명세 표 및 사용 예시

### 2.4 단계적 리팩토링 진행 원칙 (Phased Refactoring)
대형 또는 복잡한 스크립트를 리팩토링할 때는 문맥 유실과 회귀 버그를 방지하기 위해 다음 3단계를 순차적으로 진행하십시오:
1. **1단계: 함수 분리 및 인터페이스 정의**:
   - 모놀리식 코드를 단일 책임 원칙에 따라 개별 함수로 분리하고, 함수별 표준 API 헤더 주석(`@param`, `@return`)을 선언하십시오.
2. **2단계: 핵심 비즈니스 로직 리팩토링**:
   - 메인 로직의 흐름을 구조화하고, 데이터 처리 및 명령어 실행부를 안전하게 개선하십시오.
3. **3단계: 공통 예외 및 도움말 처리 결합**:
   - Long Option 전용 파싱 루프, `--help` 호출 분기, 표준 `help()` 함수 연동 및 에러 핸들링을 결합하십시오.

### 2.5 쉘 안정성 핵심 검증 기준 (Verification Criteria)
코드 작성 및 리뷰 시 다음 3가지 관점을 최우선으로 분석·검증하십시오:
1. **POSIX / Bash 호환성**:
   - `#!/usr/bin/env bash` 선언을 준수하고, 특정 배포판 전용 비표준 기능에 의존하지 않도록 이식성을 확보하십시오.
2. **단어 분리(Word Splitting) 방지 및 따옴표 인용 부호 누락 점검**:
   - 공백이나 특수문자가 포함된 경로 처리를 위해 모든 변수 확장과 배열 참조는 반드시 큰따옴표로 감싸십시오 (`"$var"`, `"${array[@]}"`).
   - 대괄호 조건문은 단어 분리 및 글롭 확장을 방지하는 `[[ ... ]]` 구문을 사용하십시오.
3. **함수별 반환값 및 입출력 규격 준수**:
   - 성공 시 `return 0`, 실패 시 명시적인 에러 코드(`return 1` 등)를 반환하십시오.
   - 데이터 반환용 표준 출력(`stdout`)과 진단/오류 메시지용 표준 에러(`stderr`, `>&2 echo ...`)를 명확히 분리하십시오.
   - 스크립트의 정상 종료 지점은 항상 `exit 0`을 명시하십시오.
4. **버전 메타데이터 현행화 확인**:
   - 스크립트 파일 수정 후 커밋 전 `git diff` 단계에서 `SCRIPT_FILE_VERSION` 및 연관 매뉴얼(`.1`) `.TH` 헤더의 버전이 당일 수정 횟수에 맞게 갱신되었는지 반드시 검증하십시오.

### 2.6 스크립트 파일 버전 변수 선언 (SCRIPT_FILE_VERSION)
- **필수 선언**: Bash 스크립트를 작성할 때는 `readonly SCRIPT_FILE_VERSION="..."` 변수를 반드시 지정하십시오.
- **버전 형식**: 값은 `'년(4).월(2).일(2).순서'` (예: `2026.11.25.1`) 형태를 따릅니다.
- **순서 산정 기준**: `'순서'`는 동일한 파일에 대해 같은 날(`YYYY.MM.DD`)에 `commit`한 번호를 의미합니다 (당일 첫 번째 커밋이면 `1`, 두 번째 커밋이면 `2`).
- **수정 시 필수 점검 (재발방지)**:
  - 버그 수정·기능 개선 등 부분 편집 시에도 작업 계획 및 커밋 전 `git diff` 확인 단계에서 `SCRIPT_FILE_VERSION` 변경 포함 여부를 반드시 대조하며, 동일 날짜 내 재수정 커밋 시 순서(`N`)를 증가시키지 않은 상태의 커밋을 금지합니다.
  - **동반 파일(`.completion`, `man` 등) 수정 시에도 본체 버전 상승 필수**: 본체 실행 스크립트 코드 변경 없이 자동완성(`.completion`) 등 동반 파일의 내용만 갱신하는 경우에도, 배포·자가 업데이트·동반 파일 동기화가 정상 트리거될 수 있도록 본체 스크립트의 `SCRIPT_FILE_VERSION`과 연관 매뉴얼(`.1`) `.TH` 버전을 **반드시 함께 상승**시키십시오.
  - **`.completion` 파일 버전 동기화 필수**: 도구가 변경될 때 `bash completion`의 `SCRIPT_FILE_VERSION` 값도 동일한 값으로 변경되어야 합니다. 단, `.completion` 파일은 현재 쉘에 `source`되므로 `readonly` 변수 충돌을 방지하기 위해 상단 헤더 주석 형태로 `# readonly SCRIPT_FILE_VERSION="..."`와 같이 본체와 동일한 값을 기록하십시오.

### 2.7 장시간 작업 및 원격 통신 실시간 진행 시각화 (필수)
- **필수 적용 대상**: 원격 API/네트워크 통신(`curl`, `wget` 등), 패키지 매니저 원격 조회, 대용량 파일 처리 등 처리에 시간이 소요되는 모든 기능에는 **반드시** 회전 스피너(`⠋ ⠙ ⠹ ⠸ ⠼ ⠴ ⠦ ⠧ ⠇ ⠏`)와 경과 시간(`(Ns)`)을 실시간으로 갱신하여 진행 중임을 직관적으로 시각화하십시오.
- **표준 에러(`stderr`) TTY 분리**: 표준 출력(`stdout`) 파이프나 `--output` 보고서 파일이 제어문자로 오염되지 않도록, 반드시 `[[ -t 2 ]]` (대화형 터미널 `stderr`) 환경에서만 스피너를 출력하고 `--verbose` 디버그 로그와 충돌하지 않도록 제어하십시오.
- **단계별 상태 유지 및 안전 종료**:
  - 다단계/폴백 작업 시 각 단계의 진행 상태를 `진행 중...` → `✓ 완료` / `✗ 실패`로 구분 표시하고, 전체 항목 출력 전 임시 진행 줄을 깨끗이 정리(`clear_progress`)하십시오.
  - `INT` / `TERM` 시그널 핸들러(`trap`)에서 실행 중인 스피너 백그라운드 프로세스(`SPINNER_PID`)를 반드시 안전 종료하여 좀비 프로세스나 잔여 출력을 방지하십시오.

## 3. 코드 패턴 및 사례 (Good vs Bad Examples)

### 3.1 CLI 옵션 파싱 루프 (Option Parsing)

#### 올바른 패턴 (Good - Long Option 전용)
```bash
while [[ $# -gt 0 ]]; do
    case "$1" in
        --file)
            TARGET_FILE="$2"
            shift 2
            ;;
        --verbose)
            VERBOSE=true
            shift 1
            ;;
        --help)
            help
            exit 0
            ;;
        *)
            help "알 수 없는 옵션입니다: $1" "$LINENO"
            exit 1
            ;;
    esac
done
```

#### 지양해야 할 패턴 (Bad - Short Option 혼용 및 부실한 인용)
```bash
# 위반: getopts 사용으로 인한 Short Option 강제 및 Long Option 누락
while getopts "f:vh" opt; do
    case $opt in
        f) TARGET_FILE=$OPTARG ;; # 위반: 변수 할당 시 따옴표 누락
        v) VERBOSE=true ;;
        h) help ;;               # 위반: -h Short Option 제공
    esac
done
```

### 3.2 헤더 구조 차이 (Script vs Completion)

#### 실행 스크립트 헤더 (`<tool-name>`) 예시

`./templates/script-file-header.sh` 파일을 사용합니다.

#### 자동완성 스크립트 헤더 (`<tool-name>.completion`) 예시

`./templates/completion-file-header.sh` 파일을 사용합니다.

### 3.3 단어 분리 방지 및 함수 규격

#### 올바른 패턴 (Good)
```bash
##
# 파일을 대상 경로로 안전하게 복사합니다.
#
# @param $1 {String} 소스 파일 경로
# @param $2 {String} 타겟 디렉토리 경로
#
# @return 0: 성공, 1: 실패
##
copy_target_file() {
    local src_file="$1"
    local dest_dir="$2"

    if [[ ! -f "$src_file" ]]; then
        printf "[ERROR] 소스 파일이 존재하지 않습니다: %s\n" "$src_file" >&2
        return 1
    fi

    cp "$src_file" "$dest_dir/" || return 1
    return 0
}
```

### 3.4 장시간 작업 진행 시각화 패턴 (Progress Spinner)

#### 올바른 패턴 (Good)
```bash
SPINNER_PID=""
SPINNER_LABEL=""
SPINNER_START_TS=0

start_step_spinner() {
    local label="$1"
    SPINNER_LABEL="$label"
    SPINNER_START_TS="$(date +%s)"
    if [[ -t 2 && "${VERBOSE:-false}" != "true" ]]; then
        (
            frames=('⠋' '⠙' '⠹' '⠸' '⠼' '⠴' '⠦' '⠧' '⠇' '⠏')
            idx=0
            while true; do
                elapsed=$(( $(date +%s) - SPINNER_START_TS ))
                printf "\r\033[K  \033[36m%s\033[0m %s: \033[2m진행 중... (%ds)\033[0m" "${frames[$idx]}" "$label" "$elapsed" >&2
                idx=$(( (idx + 1) % ${#frames[@]} ))
                sleep 0.15
            done
        ) &
        SPINNER_PID=$!
    fi
}

stop_step_spinner() {
    local result_text="${1:-완료}"
    if [[ -n "$SPINNER_PID" ]]; then
        kill "$SPINNER_PID" 2>/dev/null || true
        wait "$SPINNER_PID" 2>/dev/null || true
        SPINNER_PID=""
    fi
    if [[ -t 2 && "${VERBOSE:-false}" != "true" ]]; then
        local elapsed=$(( $(date +%s) - SPINNER_START_TS ))
        printf "\r\033[K  ✓ %s: %s (%ds)\n" "$SPINNER_LABEL" "$result_text" "$elapsed" >&2
    fi
}
```

## 4. 예외 및 주의사항 (Exceptions & Edge Cases)
- **외부 유틸리티 내부 호출**: 스크립트 내부에서 호출하는 외부 표준 명령어(예: `grep -q`, `sed -i`, `awk -F`) 고유의 인수는 해당 도구의 기본 CLI 문법을 준수하되, 작성하는 스크립트 자체의 인터페이스는 반드시 Long Option만을 제공해야 합니다.
- **자동완성 등록 경로**: 수동 등록 명령어를 문서화하지 말고, 시스템 표준 자동완성 설치는 항상 `scriptctl`에 위임하십시오.
