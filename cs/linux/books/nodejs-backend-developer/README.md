# 꼭 알아야 하는 리눅스 명령어 21개

> 박승규, 『Node.js 백엔드 개발자 되기』(한빛미디어)에서 소개하는 리눅스 명령어를 정리한 학습 노트다.

## 목차

| 분류 | 명령어 |
| --- | --- |
| 디렉터리 이동 | [pwd](#01-pwd), [ls](#02-ls), [cd](#03-cd) |
| 파일·디렉터리 조작 | [mkdir](#04-mkdir), [cp](#05-cp), [mv](#06-mv), [rm](#07-rm), [cat](#08-cat), [touch](#09-touch), [echo](#10-echo) |
| 네트워크 | [ip addr / ifconfig](#11-ip-addr--ifconfig), [ss](#12-ss), [nc](#13-nc) |
| 검색 | [which, whereis, locate](#14-which-whereis-locate), [tail](#15-tail), [find](#16-find), [grep](#18-grep) |
| 프로세스 | [ps](#17-ps), [kill](#19-kill) |
| 기타 | [alias](#20-alias), [vi / vim](#21-vi--vim) |

---

## 01. pwd

- 현재 위치 출력
- `pwd` 는 `print working directory`의 약자로 작업 중인 디렉터리를 보여준다.

```bash
$ pwd
/home/a4336
```

## 02. ls

- 현재 디렉터리 내의 파일과 디렉터리 출력
- `list`의 약자로 현재 디렉터리의 파일과 디렉터리를 보여준다.
- 보통 단독으로 잘 사용하지 않고 `a`, `l` 등의 옵션을 함께 사용한다.
  - `ls -l`: 파일들의 상세 정보를 보여줌
  - `ls -a`: 숨김 파일 표시
  - `ls -t`: 최신 파일부터 표시
  - `ls -rt`: 오래된 파일부터 표시
  - `ls -F`: 파일을 표시할 때 파일의 타입을 나타내는 문자열을 표시 (/ 디렉터리, * 실행 파일, @ 심볼릭 링크)
  - `ls -R`: 하위 디렉터리의 내용까지 표시
- 보통 위 옵션들을 조합해 `ls -al`, `ls -alt`, `ls -altF` 등으로 사용한다.

## 03. cd

- 디렉터리 이동
- `change directory`의 약자로 디렉터리 이동 시 사용하는 명령이다.
  - `cd ~`: 홈디렉터리로 이동
  - `cd ..`: 상위 디렉터리로 이동. `cd ../../` 같은 식으로 여러 단계를 한 번에 이동 가능
  - `cd /dir`: 절대 경로를 지정해 이동 가능
  - `cd -`: 바로 전의 디렉터리로 이동

## 04. mkdir

- 디렉터리 생성
- `make directory`의 약자로 디렉터리를 만들 때 사용한다.

```bash
# <이름>의 디렉터리를 현재 디렉터리에 만든다.
$ mkdir <이름>

# -p 옵션으로 하위 디렉터리까지 한 번에 생성할 수 있다.
$ mkdir -p <디렉터리명>/<하위 디렉터리명>
```

## 05. cp

- 파일 또는 디렉터리 복사
- `copy`의 약자이다. 파일 또는 디렉터리를 복사할 때 사용한다.

```bash
# source를 target으로 복사하기
$ cp source target

# target 파일이 이미 있는 경우 덮어쓰기
$ cp -f source target

# 디렉터리를 복사할 때 사용, 하위 디렉터리도 모두 복사하기
$ cp -R sourceDir targetDir
```

## 06. mv

- 파일 또는 디렉터리 이동
- `move`의 약자이다. 파일 또는 디렉터리의 위치를 옮길 때 사용한다. 혹은 이름을 변경할 때도 사용한다.

```bash
# afile 이름을 bfile로 변경
$ mv afile bfile

# afile을 상위 디렉터리로 옮김
$ mv afile ../

# afile을 /opt 이하 디렉터리로 옮김
$ mv afile /opt/
```

## 07. rm

- 파일 또는 디렉터리 삭제
- `remove`의 약자이다. 파일 또는 디렉터리를 삭제할 때 사용한다.

```bash
# afile을 삭제
$ rm afile

# 디렉터리 adir을 하위 내용까지 삭제. 쓰기 금지 파일이 있으면 확인을 함
$ rm -r adir

# 디렉터리 adir을 삭제. 확인 없이 강제로 삭제
$ rm -rf adir

# txt로 끝나는 모든 파일을 삭제할지 물어보면서 삭제
$ rm -i *.txt
```

## 08. cat

- 파일 내용을 확인
- `catenate (잇다 연결하다)`의 약자이다. 파일의 내용을 확인할 때 사용한다.

```bash
# test.txt 파일의 내용을 확인
$ cat test.txt
```

## 09. touch

- 빈 파일을 생성
- `touch`는 빈 파일을 생성한다. 혹은 파일의 날짜와 시간을 수정할 때 사용한다.

```bash
# afile을 생성
$ touch afile

# afile이 있으면 시간을 현재 시간으로 갱신하고, 없으면 새로 만들지 않음
$ touch -c afile

# bfile의 날짜 정보를 afile의 정보와 동일하게 변경
$ touch -r afile bfile
```

## 10. echo

- 문자열 화면에 표시
- `echo`는 어떤 문자열을 화면에 보여줄 때 사용한다.
- `echo`와 리다이렉션을 사용해 파일을 생성, 추가하는 작업을 많이 한다.

```bash
# helloworld 출력
$ echo 'helloworld'

# PATH 환경 변수의 값을 출력
$ echo $PATH

# 이스케이프 문자열을 해석
$ echo -e 문자열

# 개행을 표시할 수 있음
$ echo -e "안녕하세요\n이렇게 하면\n새 줄이 생겨요"

# ls와 유사하게 현재 디렉터리의 파일과 폴더를 출력
$ echo *

# 리다이렉션 '>'을 사용해 hello.txt 파일 생성. 파일 내용에는 echo로 표시되는 내용이 들어감
$ echo hello redirection > hello.txt

# 추가 연산자 >>를 사용해 기존 파일에 문자열 추가
$ echo hello2 >> hello.txt
```

## 11. ip addr / ifconfig

- IP 정보 확인
- 접속한 리눅스의 `IP` 정보를 알아낼 때 사용한다.
- `ip addr`이 설치되어 있지 않은 경우 `ifconfig`를 사용하면 된다.

```bash
$ ip addr

1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet 10.255.255.254/32 brd 10.255.255.254 scope global lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:15:5d:ac:3a:bc brd ff:ff:ff:ff:ff:ff
    inet 172.23.249.183/20 brd 172.23.255.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::215:5dff:feac:3abc/64 scope link
       valid_lft forever preferred_lft forever
```

## 12. ss

- 네트워크 상태 확인
- `socket statistics`의 약자이다. 네트워크 상태를 확인하는 데 사용한다.
- 이전에는 `netstat`를 사용했는데, 최근에는 `ss`를 주로 사용한다.
- 옵션으로 `a`, `t`, `u`, `l`, `p`, `n` 등이 있다.
  - `ss -a`: 모든 포트 확인
  - `ss -t`: TCP 포트 확인
  - `ss -u`: UDP 포트 확인
  - `ss -l`: LISTEN 상태 포트 확인
  - `ss -p`: 프로세스 표시
  - `ss -n`: 호스트, 포트, 사용자명을 숫자로 표시

```bash
# TCP 포트 중 LISTEN 상태인 포트의 번호를 알고 싶을 때 다음과 같이 한다.
$ ss -tln

State             Recv-Q            Send-Q                        Local Address:Port                         Peer Address:Port            Process
LISTEN            0                 1000                         10.255.255.254:53                                0.0.0.0:*
LISTEN            0                 511                                 0.0.0.0:80                                0.0.0.0:*
LISTEN            0                 4096                             127.0.0.54:53                                0.0.0.0:*
LISTEN            0                 4096                          127.0.0.53%lo:53                                0.0.0.0:*
```

## 13. nc

- 서버의 포트 확인
- `netcat`의 약자이다. 예전에는 포트가 열렸는지 확인하는 데 `telnet` 명령어를 사용했지만 요즘은 주로 `nc`를 사용한다.

```bash
# 포트가 오픈됐는지 확인
$ nc IP주소 포트

# 더 자세한 정보가 남음
$ nc -v IP주소 포트

# 현재 서버에서 해당 포트로 연결을 기다림(LISTEN). 방화벽 설정은 바꾸지 않는다
$ nc -l 포트
```

## 14. which, whereis, locate

- 명령어 위치 확인
- `which`는 특정 명령어의 위치를 찾아준다.

```bash
$ which git
/usr/bin/git

# which -a : 검색 가능한 모든 경로에서 명령어를 찾아준다.
$ which -a git
/usr/bin/git
/bin/git

# where : zsh 내장 명령으로 which -a와 같다. (bash에는 없음)
$ where git
/usr/bin/git
/bin/git

# whereis는 실행 파일, 소스, man 페이지의 파일을 찾아준다.
$ whereis ssh
ssh: /usr/bin/ssh /etc/ssh /usr/share/man/man1/ssh.1.gz

# locate는 파일명을 패턴으로 빠르게 찾아준다.
# 아래 예제는 .java 파일을 찾아주는 명령이다.
$ locate '*.java'
```

## 15. tail

- 파일의 마지막 부분 확인하기
- `tail`은 꼬리라는 의미처럼 파일의 마지막 부분을 보여준다. 반대로 `head`도 있으며, 사용법은 같다.
- 서버의 로그를 실시간으로 보고 싶을 때 `tail -f {파일경로}`를 사용할 수 있다.

```bash
# 파일의 마지막 라인부터 숫자만큼의 파일의 라인 수를 보여주기
$ tail -n {숫자} {파일경로}

# 숫자로 지정한 라인부터 보여주기
$ tail -n +{숫자} {파일경로}

# 파일의 마지막 라인부터 숫자로 지정한 바이트 수 만큼 보여주기
$ tail -c {숫자} {파일경로}

# Ctrl + C로 중단하기 전까지 지정한 파일의 마지막에 라인이 추가되면 계속 출력하기
$ tail -f {파일경로}

# 파일의 마지막 라인부터 지정한 숫자만큼을 {초}로 지정한 시간이 지날 때마다 리프레시해서 보여주기
$ tail -n {숫자} -s {초} -f {파일경로}
```

## 16. find

- 파일이나 디렉터리 찾기
- `find`는 명령어의 뜻 그대로 파일이나 디렉터리를 찾는 데 사용하는 명령어이다.

```bash
# 확장자 명으로 찾기
$ find {디렉터리} -name '*.bak'

# 디렉터리를 지정해 찾기
$ find {디렉터리} -path '*/검색 시 사용하는 디렉터리명/*.js'

# 파일명을 패턴으로 찾기
$ find {디렉터리} -name '*패턴*'

# 파일명을 패턴으로 찾되 특정 경로는 제외하기
$ find {디렉터리} -name '*.py' -not -path '*/site-packages/*'

# 파일을 찾은 다음 명령어 실행하기
$ find {디렉터리} -name '*.ext' -exec wc -l {} \;

# 최근 7일간 수정된 파일을 찾고 삭제하기
$ find {디렉터리} -daystart -mtime -7 -delete

# 0바이트인 파일을 찾고 삭제하기
$ find {디렉터리} -type f -empty -delete
```

## 17. ps

- 현재 실행 중인 프로세스 목록과 상태를 보여준다.

```bash
# 실행 중인 모든 프로세스를 보여주기
$ ps aux

# 실행 중인 모든 프로세스를 전체 커맨드를 포함해 보여주기
$ ps auxww

# 특정 문자열과 매칭되는 프로세스 찾기
$ ps aux | grep {패턴}

# 메모리 사용량에 따라 정렬하기
$ ps --sort size
```

## 18. grep

- 주어진 입력값에서 패턴에 맞는 값 출력
- `grep`은 입력에서 패턴에 매칭되는 내용을 찾는 명령어이다.
- 이름은 `ed`의 명령어인 `g/re/p(내용 전체를 정규식으로 찾은 다음 프린트하라: globally search for a regular expression and print matching lines)`에서 왔다.
- 보통 `find`, `ps` 등과 조합해 사용한다.

```bash
# 파일에서 특정 패턴을 만족하는 부분 찾기
$ grep "패턴" 파일경로

# 파일명과 라인을 함께 표시하기
$ grep --with-filename --line-number "패턴" 파일경로

# 매칭하지 않는 부분 표시하기
$ grep --invert-match "패턴"

# cat과 함께 사용하기
$ cat 파일경로 | grep "패턴"
```

## 19. kill

- 프로세스 종료
- 프로세스를 죽이는(중지하라는 시그널을 보내는) 명령어이다.
- `SIGKILL`(강제 종료)과 `SIGSTOP`(일시 정지)은 프로세스가 무시할 수 없고, `SIGTERM` 등 나머지는 프로세스가 정리 작업 후 종료할 수 있다.
- 프로세스 아이디는 `ps` 명령어로 알아낼 수 있다.

```bash
# kill에서 사용할 수 있는 시그널 표시하기
$ kill -l

# 프로세스 죽이기 SIGTERM(terminate)
$ kill 프로세스ID

# 백그라운드 잡 종료시키기
$ kill %{잡ID}

# 프로세스 강제 종료
$ kill -9 프로세스ID
$ kill -KILL 프로세스ID
```

## 20. alias

- 명령어 별칭 만들기
- 자주 사용하는 명령어가 길면 `alias`를 사용하여 줄여서 사용할 수 있다.

```bash
# 모든 alias 표시하기
$ alias

# alias 만들기
# 예) alias ll="ls -al"
$ alias 단어="명령"

# cd ../..을 ...으로 줄여 쓰기
# cd ../../..은 ....으로 가능
$ alias ...='cd ../..'
$ alias ....='cd ../../..'
$ alias .....='cd ../../../..'
$ alias ......='cd ../../../../..'

# alias 삭제하기
$ unalias 단어
```

## 21. vi / vim

- 편집기
- `vi` 혹은 `vim`은 대부분의 리눅스에 기본적으로 설치되어 있는 텍스트 에디터이다.
- `vi {파일명 혹은 디렉터리명}`을 사용해 진입할 수 있다.
- `i` 혹은 `a`를 눌러서 편집 모드로 들어갈 수 있다.
- 편집 모드에서 `esc`를 누르면 편집 모드가 종료되고 명령 모드로 변경된다.
- 명령 모드에서 `:wq` 또는 `:x`를 입력하고 `enter`를 누르면 저장하고 `vim`을 빠져나온다.
- 명령 모드에서 커서 이동은 `h(왼쪽)`, `j(아래)`, `k(위)`, `l(오른쪽)` 키로 한다.

```bash
# test.txt 파일이 있다면 test.txt 파일을 읽어서 화면에 보여준다.
# test.txt 파일이 없다면 빈 화면을 보여준다.
$ vi test.txt
```
