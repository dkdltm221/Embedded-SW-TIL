# 리눅스 쉘 프로그래밍

2026-12-30

## 실행 파일과 PATH

### 전체 경로로 실행해야 한다는데, 절대 경로 말하는 거 아닌가?

전체 경로(full path)는 보통 절대 경로를 뜻한다. 리눅스에서는 상대 경로로도 실행할 수 있다.

현재 위치가 `/home/user/Desktop/shell_cmd`이고 여기에 실행 권한이 있는 `helloworld.sh`가 있다고 가정한다.

| 명령어 | 실행 방법 |
|---|---|
| `/home/user/Desktop/shell_cmd/helloworld.sh` | 최상위 디렉터리(`/`)부터 절대 경로로 지정 |
| `./helloworld.sh` | 현재 디렉터리(`.`)를 기준으로 상대 경로로 지정 |
| `helloworld.sh` | 쉘이 `PATH`에 등록된 디렉터리에서 실행 파일을 검색 |

> 그러면 왜 현재 디렉터리에 있는 파일도 `./`를 붙여서 실행할까?

보통 현재 디렉터리는 `PATH`에 포함되어 있지 않다. `./`를 붙이면 명령어에 `/`가 들어가므로 쉘은 `PATH`를 검색하지 않고 지정한 위치의 파일을 실행한다.

### 실습 1. /usr/bin에 복사해서 실행하기

```console
$ echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:/tools/Xilinx/Vitis/2022.1/gnu/aarch32/lin/gcc-arm-linux-gnueabi/bin/
```

`PATH`는 실행 파일을 찾을 디렉터리를 `:`으로 구분해 나열한 환경 변수이다. 위 실습 결과를 보면 `/usr/bin`이 이미 들어 있다.

```bash
sudo cp helloworld.sh /usr/bin
helloworld.sh
```

> 이렇게 하면 그냥 `helloworld.sh`만 쳐도 `/usr/bin`에 복사한 파일이 실행됨.

같은 이름의 실행 파일이 여러 곳에 있으면 `PATH`에서 앞쪽에 있는 파일이 우선이다. `command -v helloworld.sh`로 어떤 파일이 실행되는지 확인할 수 있다.

### 실습 2. 그럼 PATH에 새로운 경로를 어떻게 추가할까?

```bash
PATH=$PATH:/home/user/Desktop/shell_cmd
echo "$PATH"
```

기존 `PATH` 맨 뒤에 `/home/user/Desktop/shell_cmd`를 추가한다. 이렇게 하면 스크립트를 매번 `/usr/bin`에 복사할 필요가 없다.

**실습 중에 나온 오류**

```text
bash: /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:/tools/Xilinx/Vitis/2022.1/gnu/aarch32/lin/gcc-arm-linux-gnueabi/bin/:/home/user/Desktop/shell_cmd: No such file or directory
```

위의 `PATH=...` 대입문은 정상적으로 실행되면 아무것도 출력하지 않는다. 오류 메시지를 보면 Bash가 경로 목록 전체를 하나의 파일명으로 해석했다. 예를 들어 `$PATH`만 입력하면 이 오류가 날 수 있다. 값을 확인할 때는 `echo "$PATH"`를 사용한다.

### 실습 3. 새 터미널에서도 계속 쓰려면?

> 새로운 터미널에서 실행해 보니까 초기화되어 있다. 그럼 모든 세션에 적용하고 싶다면?

터미널에서 바꾼 `PATH`는 현재 쉘과 그 값을 상속받은 자식 프로세스에 적용된다. 별도로 연 터미널에서도 같은 경로를 쓰려면 Bash 시작 설정 파일에 추가한다.

1. `nano ~/.bashrc`로 파일을 연다. 이름이 `.`으로 시작하는 숨김 파일이라 홈 디렉터리에서 그냥 `ls`를 치면 안 보임. `ls -a ~`로 확인할 수 있다.
2. `~/.bashrc` 끝에 아래 한 줄을 추가하고 저장한다.

   ```bash
   PATH=$PATH:/home/user/Desktop/shell_cmd
   ```

3. 지금 열어 둔 터미널에도 바로 적용하고 확인한다.

   ```bash
   source ~/.bashrc
   command -v helloworld.sh
   ```

새 대화형 비로그인 Bash는 시작할 때 기본적으로 `~/.bashrc`를 읽는다. `source`는 **현재 쉘에서** 지정한 파일의 명령을 바로 실행한다.

> 쉘을 열 때마다 실행되니까 `.bashrc`에 오래 걸리는 작업을 너무 많이 넣는 건 피하자. 아, 그리고 파일을 직접 실행하려면 당연히 실행 권한이 있어야 함.

앞 실습에서 `/usr/bin/helloworld.sh`를 그대로 뒀다면 그 파일이 먼저 검색된다. 지금 수정한 파일을 바로 실행하려면 해당 디렉터리에서 `./helloworld.sh`를 사용한다.

## 쉘 스크립트

쉘 스크립트는 명령어를 순서대로 적어 둔 파일이다. Bash는 기본적으로 앞 명령이 끝나면 다음 명령을 실행한다.

### sleep으로 실행 순서 확인하기

```bash
echo hello world123
sleep 3
echo hello world345
```

```text
hello world123
(3초 대기)
hello world345
```

`sleep`은 지정한 시간만큼 대기한다. 단위를 생략하면 초(s) 단위이다.

**단! 백그라운드로 실행하면 바로 다음 명령을 실행한다.**

```bash
echo hello world123
sleep 30 &
echo hello world345
```

> 30초를 기다리지 않고 두 줄이 바로 출력되는 걸 확인할 수 있음.

`&`는 바로 앞의 `sleep 30`을 백그라운드에서 실행한다. 두 번째 `echo`가 실행된 뒤에도 `sleep`은 남은 시간 동안 계속 대기한다.

### 첫 줄의 #!은 뭘까?

```bash
#!/bin/bash
```

> 이 파일을 Bash 쉘에서 실행해라, 이거다.

`#!`은 해시뱅(hashbang) 또는 셔뱅(shebang)이라고 부른다. 스크립트를 `./helloworld.sh`처럼 직접 실행하면 리눅스 커널은 파일 첫 줄의 인터프리터 지시문을 보고 어떤 프로그램으로 실행할지 결정한다.

| 첫 줄 | 실행할 인터프리터 |
|---|---|
| `#!/bin/bash` | `/bin/bash`에 있는 Bash |
| `#!/bin/sh` | 시스템의 `/bin/sh`가 가리키는 쉘. Ubuntu에서는 보통 Dash이다. |
| `#!/usr/bin/env bash` | `/usr/bin/env`가 `PATH`에서 찾은 첫 번째 `bash` 실행 파일 |

> 수업에서는 `#!/usr/bin/env bash`를 추천함. 왜 이렇게 해야 할까?

다른 컴퓨터에서 Bash가 설치된 위치가 달라도 `/usr/bin/env`가 있고 `PATH`에서 `bash`를 찾을 수 있으면 같은 스크립트를 실행할 수 있다. 이 점에서 이식성이 좋다.

## Windows에서 쉘 스크립트를 작성할 때 주의할 점

### hexdump로 줄바꿈 문자 확인하기

```console
user@ubuntu:~/Desktop/shell_cmd$ hexdump -C hello_ms.txt
00000000  68 65 6c 6c 6f 0a 0d                              |hello..|
00000007
user@ubuntu:~/Desktop/shell_cmd$ hexdump -C hello.txt
00000000  68 65 6c 6c 6f 0a                                 |hello.|
00000006
```

`hello` 뒤의 바이트를 보면 두 파일의 차이가 보인다. `0a`는 LF(줄 바꿈), `0d`는 CR(캐리지 리턴)이다.

| 구분 | `hello` 뒤의 바이트 | 순서 |
|---|---|---|
| 실습 파일 `hello.txt` | `0a` | LF (일반적인 리눅스 줄바꿈) |
| 실습 파일 `hello_ms.txt` | `0a 0d` | LF → CR |
| 일반적인 Windows 줄바꿈 | `0d 0a` | CR → LF |

> 실습에서는 줄바꿈 후에 `0d`가 들어갔음. 이거 때문에 어떤 문제가 발생할까?

실습에서 본 `0a 0d`는 일반적인 Windows 줄바꿈인 CRLF와 순서가 반대이다. Bash는 LF를 줄 끝으로 인식하므로 CR이 명령어나 인자에 남을 수 있다. 예를 들어 첫 줄이 `#!/bin/bash` 뒤에 CRLF로 끝나면 커널이 CR까지 인터프리터 경로로 읽어 실행에 실패할 수 있다.

**리눅스용 쉘 스크립트는 줄 끝을 LF로 저장하자.** Windows 메모장도 LF를 지원하므로 편집기에서 실제 줄 끝 형식을 확인하는 게 중요하다.


## 변수

### 변수에 값을 넣을 때는 = 양옆에 공백 없이!

```console
admin$ varname = vardata ### This is wrong!
admin$ varname=vardata ### This is good!
```

Bash는 공백으로 단어를 구분한다. 첫 줄에서는 `varname`을 명령어로 보고 `=`와 `vardata`를 인수로 전달하려고 한다.

### 변수 사용 시 따옴표 까먹지 말기!!

```console
admin$ song="My song.mp3"
admin$ rm $song
rm: My: No such file or directory
rm: song.mp3: No such file or directory
```

`rm $song`은 공백 때문에 `My`와 `song.mp3` 두 파일을 지우려고 한다. 실습에서는 둘 다 없어서 오류가 났지만, 실제로 있었다면 엉뚱한 파일이 지워질 수 있다. 파일명 하나로 전달하려면 `rm -- "$song"`처럼 큰따옴표로 감싼다.

```console
user@ubuntu:~/Desktop/shell_cmd$ GAME="star craft"
user@ubuntu:~/Desktop/shell_cmd$ echo "${GAME}s"
star crafts
```

`"${GAME}s"`에서 중괄호는 변수 이름이 어디까지인지 표시한다. `"$GAMEs"`라고 쓰면 `GAMEs`라는 다른 변수를 찾는다.

## 특수 매개변수와 위치 매개변수

### $?로 직전 명령의 종료 상태 확인하기

```console
user@ubuntu:~/Desktop/shell_cmd$ true;echo $?
0
user@ubuntu:~/Desktop/shell_cmd$ false;echo $?
1
```

> 주의! 리눅스에서는 true가 0이고 false가 1이다?

여기서 보는 값은 **명령의 종료 상태**이다. 성공은 `0`, 실패는 `0` 이외의 값이다. `true`는 `0`, `false`는 `1`로 종료한다. `;`는 앞 명령의 성공 여부와 관계없이 다음 명령을 실행한다.

### $$와 $!로 프로세스 ID(PID) 확인하기

```console
echo $$
3569
user@ubuntu:~/Desktop/shell_cmd$ ps
    PID TTY          TIME CMD
   3569 pts/0    00:00:00 bash
   3911 pts/0    00:00:00 ps
```

`$$`로 확인한 `3569`가 `ps`에 나온 `bash`의 PID와 같다.

```console
user@ubuntu:~/Desktop/shell_cmd$ sleep 10 &
[1] 3924
user@ubuntu:~/Desktop/shell_cmd$ echo $!
3924
user@ubuntu:~/Desktop/shell_cmd$ ps
    PID TTY          TIME CMD
   3569 pts/0    00:00:00 bash
   3924 pts/0    00:00:00 sleep
   3925 pts/0    00:00:00 ps
```

`$!`는 가장 최근에 백그라운드로 실행한 작업의 PID이다. 위에서 `[1]`은 작업 번호이고 `3924`는 `sleep`의 PID이다.

### param1.sh에 인수 전달하기

> 참고로 실행 속성 안 줘도 `bash param1.sh`로 실행 가능함.

`bash param1.sh`는 Bash가 스크립트를 읽어 실행하므로 파일에 읽기 권한이 있으면 된다. `./param1.sh`처럼 직접 실행할 때는 실행 권한도 필요하다.

```console
user@ubuntu:~/Desktop/shell_cmd$ bash param1.sh 111 222 333
$1 = 111
$2 = 222
$3 = 333
$# = 3
$* = 111 222 333
```

| 매개변수 | 의미 | 실습 값 |
|---|---|---|
| `$0` | 스크립트를 호출할 때 사용한 이름 또는 경로 | `param1.sh` |
| `$1`, `$2`, `$3` | 첫 번째부터 세 번째 인수 | `111`, `222`, `333` |
| `$#` | 인수 개수 (`$0` 제외) | `3` |
| `"$*"` | 기본 설정에서 모든 인수를 공백으로 이어 붙인 문자열 하나 | `"111 222 333"` |
| `"$@"` | 각 인수를 원래대로 구분해서 전달 | `"111" "222" "333"` |

## 명령어 옵션과 스크립트 경로

### mkdir -Q에서 -는 뭐임?

보통 `-`로 시작하는 인자는 명령의 동작을 바꾸는 **옵션**이다. 어떤 옵션을 쓸 수 있는지는 명령마다 다르다.

| 명령어 | 의미 |
|---|---|
| `mkdir -p a/b` | 없는 부모 디렉터리까지 생성 |
| `mkdir --parents a/b` | `-p`를 긴 옵션으로 쓴 것 |
| `mkdir -pv a/b` | `-p`와 `-v`를 함께 사용해 새로 만든 디렉터리도 출력 |
| `mkdir -Q` | GNU `mkdir`에는 `-Q` 옵션이 없어 오류 발생 |
| `mkdir -- -Q` | 옵션 해석을 끝내고 `-Q`라는 이름의 디렉터리 생성 |
| `touch -- -Q` | 같은 이름의 항목이 없다면 `-Q`라는 빈 파일 생성 |

> `--`는 안전장치로 넣어 둔 듯하다. 파일 이름이 `-Q`이면 그걸 옵션으로 취급해 버리면 안 되니까.

`--parents`처럼 이름이 붙으면 긴 옵션이고, **`--`만 따로 쓰면 옵션 해석을 끝낸다.** 지원하는 옵션은 `mkdir --help`로 확인할 수 있다.

### 스크립트가 있는 디렉터리 구하기

```bash
#!/bin/bash
DIRECTORY=`dirname $0`
echo $DIRECTORY
```

> 해당 파일의 현재 경로를 표시함. 즉 `.`이 나올 거임.

`dirname`은 입력한 경로에서 마지막 이름을 떼어 낸다. `./dir2.sh`로 실행하면 `dirname ./dir2.sh`의 결과는 `.`이고, `./scripts/dir2.sh`라면 `./scripts`이다. 공백이 있는 경로까지 처리하려면 `DIRECTORY=$(dirname -- "$0")`처럼 쓴다.

### dir2.sh에서 실제 절대 경로 구하기

```bash
#!/bin/bash
DIRECTORY=$(cd -P -- "$(dirname -- "$0")" && pwd -P)
echo "$DIRECTORY"
```

```console
admin$ ./dir2.sh
/home/user/Desktop/shell_cmd
```

> 저기서 생소한 게 많이 나오는데, 일단 이 두 개념을 알고 있어야 함.

| 문법 | 의미 | 예시 |
|---|---|---|
| 매개변수 확장(parameter expansion) | 변수나 매개변수를 그 값으로 바꾼다. | `$var`, `${var}`, `$0` |
| 명령 대체(command substitution) | 명령의 표준 출력을 가져온다. 끝의 줄바꿈은 제거한다. | `$(command)`, `$(dirname -- "$0")` |

안쪽부터 풀어 보면 다음과 같다.

```text
$0                   → ./dir2.sh
dirname -- "$0"      → .
cd -P -- "."         → 물리 경로를 기준으로 해당 디렉터리로 이동
&& pwd -P            → cd가 성공하면 심볼릭 링크를 해소한 절대 경로 출력
DIRECTORY=$(...)     → /home/user/Desktop/shell_cmd 저장
```

`&&`는 앞 명령이 성공했을 때만 다음 명령을 실행한다. 바깥쪽 `$(...)` 안에서 실행한 `cd`는 서브쉘의 작업 디렉터리만 바꾼다. `pwd -P`의 **P는 대문자**이다.

## Bash 변수와 환경 변수 모음집

쉘 변수 중 `export`한 값은 자식 프로세스에도 환경 변수로 전달된다. 아래에는 Bash에서 자체적으로 관리하는 변수도 포함되어 있다.

| 변수 | 의미 |
|---|---|
| `BASH_VERSION` | Bash 버전 |
| `HOSTNAME` | 컴퓨터의 호스트 이름 |
| `PPID` | 부모 프로세스의 PID |
| `PWD` | 현재 작업 디렉터리 |
| `RANDOM` | 참조할 때마다 0~32767 사이의 의사 난수 생성 |
| `UID` | 현재 사용자의 실제 사용자 ID |
| `COLUMNS`, `LINES` | 터미널의 열 수와 행 수 |
| `HOME` | 현재 사용자의 홈 디렉터리 |
| `PATH` | 외부 명령을 찾을 디렉터리 목록. `:`으로 구분한다. |
| `PS1` | 기본 쉘 프롬프트의 형식 |
| `TMPDIR` | 설정된 경우 임시 파일을 만들 때 사용하는 디렉터리 |

## 매개변수 확장과 글로브(glob)

### 문자열 길이와 일부 문자열 구하기

```console
user@ubuntu:~/Desktop/shell_cmd/text/picture_text$ stringZ=abcABC123ABCabc
user@ubuntu:~/Desktop/shell_cmd/text/picture_text$ echo ${#stringZ}
15
user@ubuntu:~/Desktop/shell_cmd/text/picture_text$ echo `expr length $stringZ`
15
user@ubuntu:~/Desktop/shell_cmd/text/picture_text$ echo `expr "$stringZ" : '.*'`
15

user@ubuntu:~/Desktop/shell_cmd/text/picture_text$ echo ${stringz:1}

user@ubuntu:~/Desktop/shell_cmd/text/picture_text$ nums=01234567
user@ubuntu:~/Desktop/shell_cmd/text/picture_text$ echo ${nums:1}
1234567
user@ubuntu:~/Desktop/shell_cmd/text/picture_text$
```

- `${#stringZ}`는 문자열 길이이다. 실습에서는 세 방법 모두 `15`가 나왔다.
- `${stringz:1}`에서 아무것도 안 나온 이유는 위에서 선언한 변수가 대문자 `Z`인 `stringZ`이기 때문이다. `stringz`가 비어 있거나 미설정인 경우 위처럼 빈 줄이 나온다.
- `${nums:1}`은 인덱스 1부터 끝까지 가져온다. 인덱스는 0부터 시작하므로 맨 앞의 `0`이 빠진다.

### 글로브 패턴

> `*`, `?` 말고 하나 더 있는데 못 들었땅.

| 패턴 | 일치하는 내용 | 예시 |
|---|---|---|
| `*` | 0글자 이상 | `*.txt` |
| `?` | 딱 한 글자 | `IMG_?.jpg` |
| `[...]` | 괄호 안의 문자 중 한 글자 | `[0-9]`는 숫자 한 자리, `[!0-9]`는 숫자가 아닌 한 글자 |

### #은 앞부분, %는 뒷부분 제거

> 즉 변수, `#`, 패턴 ㅇㅋ?

`f=photo.backup.jpeg`처럼 점이 두 개 있으면 차이가 잘 보인다.

| 표현식 | 제거하는 부분 | 결과 |
|---|---|---|
| `${f#*.}` | 일치하는 가장 짧은 앞부분 | `backup.jpeg` |
| `${f##*.}` | 일치하는 가장 긴 앞부분 | `jpeg` |
| `${f%.*}` | 일치하는 가장 짧은 뒷부분 | `photo.backup` |
| `${f%%.*}` | 일치하는 가장 긴 뒷부분 | `photo` |

`##`는 패턴과 일치하는 가장 긴 접두사를 한 번 제거한다. `num=xxx123`일 때 `${num##x}`는 패턴 `x`가 한 글자만 일치하므로 `xx123`이 된다.

### 실습 1. 파일 확장자를 .jpg로 통일하기

> 아래 예시에서 `echo`를 사용한 이유는 파일명을 바꾸기 전에 우리가 원하는 대로 변경되는지 확인하고자 넣은 거임. 사전 오류 방지!

```console
user@ubuntu:~/Desktop/shell_cmd/text/picture_text$ mv IMG_5091.jpg  IMG_5091.JPEG
user@ubuntu:~/Desktop/shell_cmd/text/picture_text$ mv IMG_5091.JPEG IMG_5091.jpeg
user@ubuntu:~/Desktop/shell_cmd/text/picture_text$ mv IMG_6744.jpg IMG_6744.png
user@ubuntu:~/Desktop/shell_cmd/text/picture_text$ for f in *.jpeg *.png; do echo $f; done
IMG_5091.jpeg
IMG_6744.png
user@ubuntu:~/Desktop/shell_cmd/text/picture_text$ for f in *.jpeg *.png; do echo mv $f ${f%%.*}; done
mv IMG_5091.jpeg IMG_5091
mv IMG_6744.png IMG_6744
user@ubuntu:~/Desktop/shell_cmd/text/picture_text$ for f in *.jpeg *.png; do echo mv $f ${f%%.*}.jpg; done
mv IMG_5091.jpeg IMG_5091.jpg
mv IMG_6744.png IMG_6744.jpg
user@ubuntu:~/Desktop/shell_cmd/text/picture_text$ for f in *.jpeg *.png; do mv $f ${f%%.*}.jpg; done
```

`echo mv ...`는 바꿀 내용을 출력만 하고, 마지막 줄에서 실제로 이름을 바꾼다. `mv`로 확장자를 바꿔도 이미지 형식은 변환되지 않는다.

실습 파일은 점이 하나라서 `%%.*`와 `%.*`의 결과가 같다. 마지막 확장자만 바꾸고 공백이 있는 파일명도 처리하려면 다음처럼 쓴다.

```bash
for f in *.jpeg *.png; do
    [ -f "$f" ] || continue
    echo mv -i -- "$f" "${f%.*}.jpg"
done
```

출력을 확인한 다음 `echo`를 빼면 실행된다. `-i`는 같은 이름의 파일을 덮어쓰기 전에 묻는 옵션이다.

### 실습 2. 숫자로 시작하면 전부 숫자일까?

```console
admin$ [ -z "${num##[0-9]*}" ] && echo "is a number" || echo "is not a number";
```

1. `[0-9]*`는 첫 글자가 숫자이고 뒤에는 뭐가 와도 되는 패턴이다.
2. `${num##[0-9]*}`는 숫자로 시작하면 문자열 전체를 제거한다.
3. `-z`는 남은 문자열의 길이가 0이면 참이다.

따라서 `123abc`도 통과하고, 처음부터 비어 있는 문자열도 통과한다. **한 자리 이상의 숫자로만 구성됐는지** 확인하려면 다음처럼 쓴다.

```bash
if [[ -n $num && $num != *[!0-9]* ]]; then
    echo "is a number"
else
    echo "is not a number"
fi
```

`-n`은 문자열이 비어 있지 않은지 확인한다. `*[!0-9]*`는 숫자가 아닌 글자가 하나라도 있는 문자열과 일치하므로 `!=`로 제외한다.

| 입력 | 원래 식 | 수정한 식 |
|---|---|---|
| `123`, `0` | 참 | 참 |
| `123abc` | 참 | 거짓 |
| 빈 문자열 | 참 | 거짓 |
| `abc` | 거짓 | 거짓 |

### 파일 경로에서 슬래시(/) 주의

파일 이름을 찾을 때 `*`와 `?`는 경로 구분자 `/`를 넘어가지 못한다.

```console
admin$ cd /
admin$ echo */bin
usr/bin
admin$ echo */*/bin
usr/local/bin
```

`*/bin`은 한 단계 아래에서, `*/*/bin`은 두 단계 아래에서 `bin`을 찾는다. 출력은 실제 디렉터리 구조에 따라 달라진다.

### 반복문과 세미콜론 주의

한 줄로 쓸 때는 `do`와 `done` 앞에서 명령을 구분한다.

```bash
for f in *.txt; do echo "$f"; done
while 조건명령; do 실행명령; done
until 조건명령; do 실행명령; done
```

```bash
for f in `ls *.txt`; do echo "$f"; done
```

> `ls *.txt`를 먼저 실행하고 거기서 나온 값들로 이제 for문을 돌리는 거임.

이 방식은 `My song.txt`처럼 공백이 있는 파일명이 여러 단어로 나뉠 수 있다. `for f in *.txt`처럼 글로브를 직접 쓰면 파일명 하나가 한 번에 전달된다.

### 확장 글로브(extglob)

```bash
shopt -s extglob
```

위 명령을 먼저 실행한 다음 별도 줄에서 패턴을 사용한다. `!(...)`은 괄호 안의 패턴 중 어느 것과도 일치하지 않는 이름을 고른다.

```bash
printf '%s\n' !(*.sh|*.txt)  # 먼저 대상 확인
# rm -fr !(*.sh|*.txt)       # 실습에서 본 삭제 명령
```

**주의!** 기본 설정에서는 숨김 항목을 제외하고 현재 디렉터리에서 이름이 `.sh`나 `.txt`로 끝나지 않는 항목이 대상이다. `-f`는 확인 없이 삭제하고 `-r`은 디렉터리 안까지 재귀적으로 삭제한다. 대상 디렉터리 안에 있는 `.sh`나 `.txt` 파일도 같이 지워진다.


## 정규표현식(Regular Expression)과 grep

`grep`은 입력에서 패턴과 일치하는 **줄 전체**를 출력한다.

### golf와 [Gg]olf는 뭐가 다를까?

```console
$ printf '%s\n' golf Golf GOLF | grep 'golf'
golf
$ printf '%s\n' golf Golf GOLF | grep '[Gg]olf'
golf
Golf
```

`[Gg]`는 대문자 `G` 또는 소문자 `g` 한 글자와 일치한다. 뒤의 `olf`는 소문자 그대로여야 하므로 `GOLF`는 빠진다. 전부 대소문자를 구분하지 않으려면 `grep -i 'golf'`를 쓴다.

### 실습 1. lines.*empty에서 .*는 뭐임?

```console
user@ubuntu:~/Desktop/shell_cmd$ grep "lines.*empty" demo_file
Two lines above this line is empty.
```

정규표현식에서 `.`은 임의의 문자 한 개, `*`는 바로 앞의 항목을 0번 이상 반복한다는 뜻이다. 따라서 `.*` 자리에는 아무것도 없어도 된다.

```text
lines  → "lines"
.*     → " above this line is "
empty  → "empty"
```

> 즉 같은 줄에서 `lines` 뒤에 뭐가 오든 그다음에 `empty`가 나오면 됨. `linesempty`도 가능!

| 기호 | Bash 글로브 | 기본 `grep` 정규표현식 |
|---|---|---|
| `.` | 마침표 자체 | 임의의 문자 한 개 |
| `?` | 임의의 문자 한 개 | 물음표 자체 |
| `*` | 임의의 문자 0개 이상 | 바로 앞 항목을 0번 이상 반복 |
| `.*` | 마침표 뒤에 임의의 문자 0개 이상 | 임의의 문자 0개 이상 |

파일명 패턴 `*.jpg`를 정규표현식으로 옮기면 `.*\.jpg$`이다. `\.`은 실제 마침표이고 `$`는 줄 끝이다.

### 실습 2. grep -c는 뭘 세는 걸까?

```console
user@ubuntu:~/Desktop/shell_cmd$ grep -c "line" demo_file
3
```

**중요!** `-c`는 일치한 줄의 개수를 센다. 위에서 본 `Two lines above this line is empty.`에는 `lines` 안에 한 번, `line`에 한 번으로 총 두 번 등장하지만 한 줄로 센다. `3`은 파일 전체에서 `line`이 포함된 줄이 세 줄이라는 뜻이다.

### 실습 3. grep -rniI

> `grep -rniI` 이거 꼭 적는다네. 이게 뭔데요?

```bash
grep -rniI "line" .
```

현재 디렉터리(`.`)부터 하위 디렉터리까지 텍스트 파일에서 `line`을 찾아 파일명과 줄 번호를 함께 출력한다.

| 옵션 | 역할 |
|---|---|
| `-r` | 하위 디렉터리까지 재귀적으로 검색 |
| `-n` | 일치한 줄의 번호 표시 (1부터 시작) |
| `-i` (소문자 아이) | 대소문자 구분 없이 검색. `line`, `Line`, `LINE` 모두 일치 |
| `-I` (대문자 아이) | 바이너리로 판단한 파일은 일치하는 내용이 없는 것으로 처리 |

여기서 마지막 `.`은 검색할 디렉터리이다. 따옴표 안의 패턴에 들어가는 `.`과 역할이 다르다.

## Bash에서 정규표현식 비교하기

### 정규식 비교할 때는 따옴표 금지?

`grep`은 기본 정규표현식(BRE)을 사용한다. Bash의 `[[ ... =~ ... ]]`는 `grep -E`처럼 확장 정규표현식(ERE)을 사용한다.

```bash
var='* test.diff'
re='^\*( >| *Applying |.*\.diff|.*\.patch)'

[[ $var =~ $re ]]     # 정규표현식으로 비교 → 성공
[[ $var =~ "$re" ]]   # 패턴 전체를 문자 그대로 비교 → 실패
```

Bash 3.1과 3.2 사이에 `=~` 오른쪽의 따옴표 처리 방식이 바뀌었다. Bash 3.2 이후 기본 설정에서는 **패턴을 변수에 저장할 때는 따옴표로 감싸고, `=~` 오른쪽에서 패턴으로 쓸 때는 `$re`로 풀어 쓴다.**

- `^`는 문자열 시작, `\*`는 별표 자체이다. 따라서 위 패턴은 `*`로 시작하는 문자열을 찾는다.
- 괄호 안의 `|`는 여러 패턴 중 하나를 고른다. 예시의 ` test.diff` 부분은 `.*\.diff`와 일치한다.
- `grep 'lines.*empty' demo_file`에서는 따옴표가 쉘의 파일명 확장을 막는다. 따옴표를 제거한 패턴을 `grep`이 정규표현식으로 해석한다.

### 실습. 파일명에서 2015 뒤의 확장자 뽑기

```bash
#!/bin/bash
# REGEX
myFiles=*
year="2015"
pat="(.*)($year)(\.png|\.jpg)"

for f in $myFiles
do
    if [[ $f =~ $pat ]]
    then
        ext="${BASH_REMATCH[3]}"  # 확장자 .png 또는 .jpg
        echo "$f" "$ext"
    fi
done
```

`for f in $myFiles`에서 `*`가 현재 디렉터리의 이름 목록으로 확장된다. 그중 `[[ $f =~ $pat ]]` 비교에 성공하면 Bash가 일치한 부분을 `BASH_REMATCH` 배열에 저장한다.

`trip_2015.jpg`를 넣어 보면 왜 확장자가 `[3]`에 들어가는지 알 수 있다.

| 배열 | 일치한 부분 | 값 |
|---|---|---|
| `${BASH_REMATCH[0]}` | 패턴 전체에 일치한 부분 | `trip_2015.jpg` |
| `${BASH_REMATCH[1]}` | 첫 번째 괄호 `(.*)` | `trip_` |
| `${BASH_REMATCH[2]}` | 두 번째 괄호 `($year)` | `2015` |
| `${BASH_REMATCH[3]}` | 세 번째 괄호 `(\.png\|\.jpg)` | `.jpg` |

> `(.*)`는 0개 이상, 즉 앞에 아무것도 없어도 된다는 뜻. `2015.png`라면 첫 번째 괄호에 빈 문자열이 들어감.

**주의!** 원래 패턴은 `trip_2015.jpg.bak`에서도 `trip_2015.jpg` 부분이 일치한다. 실제 파일명이 `.png`나 `.jpg`로 끝나는 경우만 찾으려면 패턴 끝에 `$`를 붙인다.

```bash
pat="(.*)($year)(\.png|\.jpg)$"
```
