# 리눅스 쉘 프로그래밍

2026-12-29

## 가상화 소프트웨어

1. VMware
2. VirtualBox (VBox)
3. Parallels Desktop (macOS에서 가상화할 때 사용)

## 커널과 쉘

![커널과 쉘의 관계](img/shell.png)

- **커널**은 OS의 핵심이다. 프로그램에 CPU 시간과 메모리를 할당한다.
- **쉘**은 사용자와 상호작용하는 OS의 외부 계층이다. 사용자가 입력한 명령을 해석하고, 필요한 작업을 커널에 요청하거나 외부 프로그램을 실행한다.

이번 수업에서는 **Bash**를 사용함.

| 쉘 | 이름 |
|---|---|
| `sh` | Bourne Shell |
| `csh` | C Shell |
| `zsh` | Z Shell |
| `bash` | Bourne-Again Shell |

## 터미널에서 자주 사용하는 단축키

> [지난 선배님 깃에서 가져온 리눅스 단축키](https://github.com/tndhksl/TheSSEN_TIL/blob/master/Embedded_SW/4_Embedded_Linux_basic/1_Shell_Programming.md)

터미널과 입력기 설정에 따라 단축키가 다를 수 있다.

### 명령 기록과 자동 완성

| 단축키 | 동작 |
|---|---|
| `↑` 또는 `Ctrl + P` | 이전 명령 보기 |
| `↓` 또는 `Ctrl + N` | 다음 명령 보기 |
| `Ctrl + R` | 명령 기록 검색 |
| `Tab` | 명령어나 파일 이름 자동 완성 |
| `Tab` 두 번 | 자동 완성 후보가 여러 개면 목록 표시 |

> `cd` 입력하고 한 칸 띄운 다음 `Tab` 두 번 치면 이동할 디렉터리 목록이 나옴. 자동 완성을 쓰면 오타를 줄일 수 있음.

### 커서 이동과 입력 내용 편집

| 단축키 | 동작 |
|---|---|
| `Ctrl + A` / `Ctrl + E` | 줄 맨 앞 / 맨 뒤로 이동 |
| `Alt + ←` / `Alt + →` | 단어 단위로 이동 |
| `Ctrl + U` | 커서 앞부터 줄 시작까지 지우기 |
| `Ctrl + K` | 커서부터 줄 끝까지 지우기 |
| `Ctrl + W` | 커서 앞 단어 지우기 |
| `Ctrl + Y` | 방금 지운 텍스트 붙여넣기 |

### 터미널 화면과 창

| 단축키 | 동작 |
|---|---|
| `Ctrl + +` / `Ctrl + -` | 터미널 확대 / 축소 |
| `Ctrl + L` | 화면 지우기 (`clear`) |
| `Ctrl + Shift + N` | 새 터미널 창 열기 |
| `Ctrl + Shift + T` | 새 탭 열기 |
| `Ctrl + Shift + C` / `Ctrl + Shift + V` | 복사 / 붙여넣기 |
| `Shift + Space` | 한영 전환 (실습 환경) |

## 리눅스 시작하기

### 커맨드 모음집

```bash
whoami   # 현재 사용자 이름 확인
pwd      # 현재 작업 디렉터리 출력 (print working directory)
ls -l    # 파일 종류, 권한, 소유자, 그룹 등 상세 정보 확인
cd /     # 최상위 디렉터리로 이동
```

> 현재 위치 알고 싶으면 `pwd` 치셈.

### 디렉터리 이동하기

| 구분 | 기준 | 예시 |
|---|---|---|
| 상대 경로 | 현재 디렉터리 | `cd ../../../../var/log` |
| 절대 경로 | 최상위 디렉터리 `/` | `cd /var/log` |

```console
user@ubuntu:~$ cd ../../../../var/log
user@ubuntu:/var/log$
```

`..`은 한 단계 위의 디렉터리이다. 예를 들어 홈 디렉터리(`~`)가 `/home/user`라면 두 번만 올라가도 `/`에 도달한다. 여기서 더 올라가도 `/`이므로 최종 위치는 `/var/log`이다.

### 리눅스 파일명과 공백

파일명은 보통 대소문자를 구별한다. 영문자(`A-Z`, `a-z`), 숫자(`0-9`), 마침표(`.`), 밑줄(`_`), 하이픈(`-`)을 쓰면 편하다.

쉘은 따옴표 밖의 공백을 인자 구분자로 처리한다. 이름에 공백이 들어가면 공백 앞에 `\`를 붙이거나 이름 전체를 따옴표로 감싼다.

```bash
mkdir program\ File    # 'program File' 디렉터리 하나 생성
cd "program File"      # 공백이 들어간 디렉터리로 이동
```

### 디렉터리 생성, 복사, 삭제

```bash
mkdir images         # 디렉터리 생성
cp -r images/ IMAGES # images와 그 안의 내용을 복사 (IMAGES가 없을 때)
rm -r IMAGES/        # 복사한 디렉터리와 그 안의 내용 삭제
rmdir images         # images가 비어 있을 때만 삭제 가능
```

디렉터리를 복사할 때는 `-r` 또는 `-R`(recursive) 옵션을 준다. 원본 `images/`와 대상 `IMAGES` 사이에 공백을 넣어야 한다.

> **삭제할 땐 신중하게 해야 함.** `rm`으로 지우면 휴지통을 거치지 않아 복구가 어려움.

## 파일 종류와 권한 읽기

### `ls -l` 실습 결과

```console
-rw-rw-r-- 1 user user    30 Dec 29 11:09 steven.txt
```

첫 번째 `user`는 파일 소유자이고 두 번째 `user`는 소유 그룹이다. 그 앞의 `1`은 하드 링크 수이고, `30`은 파일 크기(30바이트)이다.

```text
-  rw-  rw-  r--
│   │    │    └─ 기타 사용자(o) → 읽기만 가능
│   │    └────── 소유 그룹(g)   → 읽기, 쓰기 가능
│   └─────────── 소유자(u)     → 읽기, 쓰기 가능
└─────────────── 파일 종류      → 일반 파일
```

> 그 외 놈들(other)은 읽기만 가능하다. 실행 권한(`x`)은 셋 다 없음.

### 파일 종류 (Filesystem Object Types)

맨 처음 글자가 `-`이면 `steven.txt`처럼 일반 파일이고, `drwxr-xr-x`처럼 `d`로 시작하면 디렉터리이다. 그 뒤의 아홉 글자가 권한이다.

| 기호 | 종류 |
|:---:|---|
| `-` | Regular file (일반 파일) |
| `d` | Directory (디렉터리) |
| `l` | Symbolic link (심볼릭 링크) |
| `c` | Character special device (문자 장치 파일) |
| `b` | Block special device (블록 장치 파일) |
| `p` | FIFO (Named Pipe) |
| `s` | Socket (소켓) |

### 일반 파일과 디렉터리의 권한 차이

| 권한 | 일반 파일 | 디렉터리 |
|---|---|---|
| `r` (read) | 내용 읽기 | 안에 있는 파일 이름 목록 보기 |
| `w` (write) | 내용 수정 | 항목 생성, 삭제, 이름 변경 (`x`도 필요) |
| `x` (execute) | 프로그램이나 스크립트 직접 실행 | `cd`로 들어가거나 이름으로 내부 항목에 접근 |

## 쉘 스크립트 권한 변경하기 (`chmod`)

### 기호 모드

권한을 부여하거나 특정 대상의 권한을 뺏을 때 사용한다.

- 대상은 `u`(소유자), `g`(소유 그룹), `o`(기타 사용자), `a`(전체, `ugo`)로 표시한다.
- `+`는 권한 추가, `-`는 제거, `=`는 지정한 권한으로 설정한다.

```bash
chmod u+r ./mydate.sh    # 소유자에게 읽기 권한 추가
chmod o+rx mydata.sh     # other한테도 읽기, 실행 권한 추가
chmod ug+rwx mydate.sh   # 소유자와 그룹에 읽기, 쓰기, 실행 권한 추가

chmod -x mydate.sh       # 실행 권한 제거
chmod -rwx mydate.sh     # 읽기, 쓰기, 실행 권한 제거
```

`chmod -x`처럼 대상을 생략하면 `umask`로 보호된 권한은 변경되지 않는다. 모두의 실행 권한을 빼려면 `chmod a-x mydate.sh`, 읽기·쓰기·실행 권한을 모두 빼려면 `chmod a-rwx mydate.sh`로 대상을 명시한다.

```bash
chmod ugo=rwx filename       # 전체 권한을 rwx로 설정
chmod u=rwx,g=rw,o=r filename # 대상별로 각각 rwx, rw-, r-- 설정
chmod ug+w filename          # 소유자와 그룹에 쓰기 권한 추가
chmod o-w filename           # 기타 사용자의 쓰기 권한 제거
chmod ugo+rw filename        # 모두에게 읽기, 쓰기 권한 추가
chmod a+rw filename          # 바로 위와 같은 의미
```

### 전부한테 권한 주고 바로 확인하려면?

```bash
chmod a+rwx mydate.sh ; ll mydate.sh
```

> 이 `ll`은 뭔지 모르겠다.

`ll`은 보통 `ls -l`이나 `ls -alF`에 붙여 둔 별칭(alias)이다. `ll mydate.sh`로 파일 상세 정보를 보고, 소유자·그룹·기타 사용자 자리에 `x`가 모두 생겼는지 확인한다.

`;`로 명령을 구분하면 앞 명령의 성공 여부와 관계없이 다음 명령을 실행한다.

```bash
alias ll         # 내 환경에서 ll이 어떤 명령으로 설정돼 있는지 확인
ls -l mydate.sh  # ll이 설정되어 있지 않아도 권한 확인 가능
```

### 파일 권한을 기호에서 8진수로 변환하기 (ALPHA → OCTAL)

> 일괄 수정할 때 숫자 모드로 하면 편함.

소유자, 그룹, 기타 사용자 순서로 세 자리 숫자를 쓴다. 각 자리에서 `r = 4`, `w = 2`, `x = 1`을 더하고, 없는 권한은 0으로 계산한다.

```text
rw- = 4 + 2 + 0 = 6
r-- = 4 + 0 + 0 = 4
rwx = 4 + 2 + 1 = 7

steven.txt  → rw- rw- r-- → 664
mydate.sh   → rwx rwx rwx → 777 (아래 명령이 성공한 경우)
```

```bash
chmod 777 mydate.sh
```

> `rwx rwx rwx` ㅇㅋ?

`777`은 기타 사용자도 스크립트를 수정하고 실행할 수 있는 설정이다. 소유자에게 실행 권한만 추가하려면 `chmod u+x mydate.sh`를 사용한다.
