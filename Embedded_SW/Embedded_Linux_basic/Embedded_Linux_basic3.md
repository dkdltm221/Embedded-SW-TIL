# 리눅스 쉘 프로그래밍

2026-12-31

## 정규표현식과 sed

`sed`는 입력을 한 줄씩 읽어 편집한 결과를 기본적으로 화면에 출력한다. 치환할 때는 `s/찾을 패턴/바꿀 내용/플래그` 형식으로 쓴다.

### 실습 파일 확인하기

```console
user@ubuntu:~/Desktop/shell_cmd$ cat thegeekstuff.txt
# Instruction Guides
1. Linux Sysadmin, Linux Scripting etc.
2. Databases - Oracle, mySQL etc.
3. Security (Firewall, Network, Online Security etc)
4. Storage in Linux
5. Productivity (Too many technologies to explore, not much time available)
#  Additional FAQS
6. Windows- Sysadmin, reboot etc.
```

### Linux를 Linux-Unix로 치환하기

```bash
sed 's/Linux/Linux-Unix/' thegeekstuff.txt  # 각 줄에서 첫 번째만
sed 's/Linux/Linux-Unix/g' thegeekstuff.txt  # 각 줄에서 전부
sed 's/Linux/Linux-Unix/2' thegeekstuff.txt  # 각 줄에서 두 번째만
```

실습 파일의 `1. Linux Sysadmin, Linux Scripting etc.` 줄에는 `Linux`가 두 번 나온다.

| 플래그 | 치환 결과 |
|---|---|
| 생략 | `1. Linux-Unix Sysadmin, Linux Scripting etc.` |
| `g` | `1. Linux-Unix Sysadmin, Linux-Unix Scripting etc.` |
| `2` | `1. Linux Sysadmin, Linux-Unix Scripting etc.` |

`2`는 각 줄 안에서 두 번째로 일치한 부분을 뜻한다. `4. Storage in Linux`처럼 한 번만 나오는 줄은 그대로이다.

### 치환한 줄만 화면에 출력하고 output 파일에 저장하기

```console
admin$ sed -n 's/Linux/Linux-Unix/gpw output' thegeekstuff.txt
```

> `-n` 옵션의 유무에 따라서 수정된 게 두 번 출력된다. `sed`가 기본적으로 한 번 출력해 주기 때문이란다.

| 옵션·플래그 | 역할 |
|---|---|
| `-n` | 각 줄의 기본 출력을 끈다. |
| `g` | 한 줄에서 일치하는 부분을 모두 바꾼다. |
| `p` | 치환이 일어난 줄을 출력한다. |
| `w output` | 치환이 일어난 줄을 `output` 파일에 쓴다. |

여기서 `-n`을 빼면 치환된 줄은 `p`와 기본 출력으로 두 번, 나머지 줄은 기본 출력으로 한 번 나온다. `-n`을 붙이면 아래 두 줄만 한 번씩 나온다.

```text
1. Linux-Unix Sysadmin, Linux-Unix Scripting etc.
4. Storage in Linux-Unix
```

**원본 파일 자체를 바꾸고 싶다면** GNU `sed`의 `-i`를 쓴다. 아래처럼 `-i.bak`을 쓰면 수정 전 원본도 `thegeekstuff.txt.bak`으로 남긴다.

```bash
sed -i.bak 's/Linux/Linux-Unix/g' thegeekstuff.txt
```

### 하이픈(-)부터 줄 끝까지 삭제하기

```console
user@ubuntu:~/Desktop/shell_cmd$ sed '/\-/s/\-.*//g' thegeekstuff.txt
# Instruction Guides
1. Linux Sysadmin, Linux Scripting etc.
2. Databases
3. Security (Firewall, Network, Online Security etc)
4. Storage in Linux
5. Productivity (Too many technologies to explore, not much time available)
#  Additional FAQS
6. Windows
```

- 앞의 `/\-/`는 하이픈이 있는 줄만 골라 뒤의 치환을 적용하는 **주소**이다.
- `s/\-.*//g`는 하이픈과 그 뒤의 내용을 빈 문자열로 바꾼다. `2. Databases - Oracle...`에서 하이픈 앞의 공백은 남는다.

대괄호 밖의 `-`는 그대로 써도 된다. 첫 하이픈부터 끝까지 한 번에 일치하므로 이 예제에서는 주소와 `g`를 생략해도 결과가 같다.

```bash
sed 's/-.*//' thegeekstuff.txt
```

### 마지막 세 글자를 지우거나 ???로 바꾸기

```bash
sed 's/...$//' thegeekstuff.txt      # 마지막 세 글자 삭제
sed 's/...$/???/' thegeekstuff.txt   # 마지막 세 글자를 ???로 치환
sed '4s/...$/???/' thegeekstuff.txt  # 네 번째 줄에만 적용
```

> 세 글자 제거한 자리에 `???` 넣어 버림.

`.` 세 개는 문자 세 개, `$`는 줄 끝이다. 세 글자보다 짧은 줄은 일치하지 않는다. **`4s`의 4는 실제 파일의 줄 번호**이므로 첫 줄 제목까지 세면 `3. Security ...`가 네 번째 줄이다.

## 중괄호 확장(Brace Expansion)

중괄호 확장은 단어 목록을 만든다. 파일이 실제로 있는지는 그다음 파일 이름 확장(glob) 단계에서 확인한다.

```bash
echo /{home/*,root}/.*profile
# 중괄호 확장 직후
echo /home/*/.*profile /root/.*profile
```

두 명령에서 최종적으로 같은 글로브를 사용한다. Bash 기본 설정에서는 일치하는 파일이 없는 패턴이 그대로 남는다.

### 실습 1. 디렉터리 계층 구조 한 번에 만들기

```console
admin$ cd ~/Desktop
admin$ mkdir -p project/{lib/ext,bin,src,doc/{html,info,pdf},demo/stat/a}
admin$ ls
project     shell_cmd
admin$ cd project/
admin$ tree
.
├── bin
├── demo
│   └── stat
│       └── a
├── doc
│   ├── html
│   ├── info
│   └── pdf
├── lib
│   └── ext
└── src
11 directories, 0 files
```

중괄호를 펼치면 `mkdir`에 전달되는 경로는 7개이다. `-p`가 중간 디렉터리인 `lib`, `doc`, `demo`, `demo/stat`까지 만들어서 `project` 아래에는 총 11개가 생긴다.

### 실습 2. eval로 길이 40인 선 그리기

```console
admin$ length=40
admin$ echo {1..$length}
{1..40}
admin$ eval printf -v line '%.0s-' {1..$length}
admin$ echo "$line"
----------------------------------------
```

> `length`에 40을 넣었는데 왜 바로 1부터 40까지 안 나올까?

중괄호 확장이 변수 확장보다 먼저 일어난다. 처음에는 `$length`가 아직 숫자가 아니므로 범위가 펼쳐지지 않는다.

```text
{1..$length} → 변수 확장 후 {1..40} → eval로 다시 해석 → 1 2 3 ... 40
```

- `eval`은 전달된 문자열을 쉘 명령으로 다시 해석하고 실행한다.
- `printf -v line`은 출력 결과를 `line` 변수에 저장한다. 출력할 때도 `$lin`이 아니라 `$line`을 쓴다.
- `%.0s-`는 인수 하나를 받아 문자열은 0글자만 출력하고 `-`만 남긴다. 인수 40개에 형식이 반복되어 하이픈 40개가 만들어진다.

**주의!** `eval`은 문자열을 명령으로 실행하므로 외부 입력을 그대로 넣지 않는다.

## 명령 대체(Command Substitution)

명령 대체는 명령의 표준 출력에서 끝의 줄바꿈을 제거한 뒤 그 자리에 넣는다. `$(date)`와 백틱으로 감싼 `date`는 같은 동작을 한다.

```console
admin$ LANG=C; echo $(date) ### Command Substitution
Tue Aug 21 09:05:04 KST 2018
admin$
admin$ LANG=C; echo `date` ### Backticks
Tue Aug 21 09:05:04 KST 2018
admin$
admin$ true ### Command
admin$
admin$ echo $(true) ### Command Substitution

## 산술 확장
```

`true`는 성공하지만 화면에 출력하는 내용이 없다. 따라서 `echo $(true)`는 빈 줄만 출력한다. 성공 여부는 아래의 `$?`로 확인한다.

## 산술 확장

```console
admin$ a=$(( 4 + 5 )) ### used white space
admin$ echo $a
9
admin$ a=$((3+5))  ### not used white space
admin$ echo $a
8
admin$ b=$(( a + 3 )) ### naked variable 'a'
admin$ echo $b
11
admin$ b=$(( $a + 4 )) ### with dollar sign($)
admin$ echo $b
12
admin$ (( b++ )) ### increment operator
admin$ echo $b
13
admin$ (( b += 3 )) ### compound assignment operators
admin$ echo $b
16
```

- `$(( ... ))`는 정수 계산 결과로 확장된다. 괄호 안에서는 공백을 넣어도 되고 변수 이름 앞의 `$`를 생략해도 된다.
- `(( ... ))`는 산술식을 실행한다. 실습에서 `b`는 `12`에서 `b++`로 `13`이 되고, `b += 3`으로 `16`이 된다.

## 종료 상태와 조건문(Tests and Conditionals)

Bash에서 명령의 종료 상태는 함수의 반환값처럼 다음 동작을 결정할 때 쓰는 0~255 사이의 정수이다. `0`은 성공, `1~255`는 실패나 명령별로 정해진 다른 상태를 뜻한다.

### $?는 뭘까?

`$?`는 **직전에 실행한 명령이나 파이프라인의 종료 상태**이다. 앞에서 본 `true`로 확인해 보자.

```console
admin$ true
admin$ echo $?
0
admin$ false
admin$ echo $?
1
admin$ echo $?
0
```

> 방금 `1`이었는데 한 번 더 찍으니까 왜 `0`이 나옴?

두 번째로 확인한 건 바로 앞의 `echo`가 성공한 결과이다. 나중에도 필요하면 다른 명령을 실행하기 전에 `status=$?`로 저장한다.

### 조건문에서 종료 상태 사용하기

```bash
if grep -q 'Linux' thegeekstuff.txt; then
    echo "Linux를 찾음"
else
    echo "일치하는 줄이 없거나 검색 중 오류가 발생함"
fi
```

`grep -q`는 일치한 줄을 화면에 출력하지 않는다. `if`는 명령의 종료 상태가 `0`이면 `then`을 실행한다. 실습 원본에는 `Linux`가 있으므로 `Linux를 찾음`이 출력된다.


IF 명령; THEN 문장 ; FI
FOR IN ; DO ; DONE
WHILE 명령; DO 문장; DONE