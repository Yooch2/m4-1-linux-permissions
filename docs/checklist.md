# 계정과 권한 점검 체크리스트

리눅스 서버 한 대에 계정 두 개와 그룹 하나를 만들고, 파일·디렉토리 권한을 바꿔 가며
"같은 파일이라도 어떤 계정으로 접근하느냐에 따라 결과가 어떻게 달라지는지" 확인한 기록이다.
아래 출력은 전부 내 실습 환경에서 직접 실행해 복사한 것이다.

## 실습 환경

| 항목 | 값 |
|---|---|
| OS | Ubuntu 22.04.5 LTS (`PRETTY_NAME` 확인) |
| 실행 형태 | 도커 컨테이너 1대 (`ubuntu:22.04`, 호스트명 `devbox`) |
| 포트 매핑 | 20022 → 22, 15034 → 15034 |
| 추가 권한 | `--cap-add NET_ADMIN` |
| 작업 계정 | `ych` (uid 1000, `sudo` 그룹 소속) |
| 실습 디렉토리 | `/srv/practice` |

컨테이너는 다음 미션에서도 이어 쓰기 때문에 지우지 않았다.

```
$ docker run -d --name codyssey-linux --init --hostname devbox \
    -p 20022:22 -p 15034:15034 --cap-add NET_ADMIN \
    ubuntu:22.04 tail -f /dev/null
```

컨테이너는 첫 계정이 `root`라서 `sudo`와 `procps`를 먼저 설치하고,
일반 계정 `ych`를 만든 뒤 그 계정으로 실습을 진행했다.
`systemctl`은 컨테이너에서 동작하지 않지만 이번 미션에는 쓸 일이 없었다.

```
# apt-get install -y sudo procps util-linux less
# useradd -m -s /bin/bash -G sudo ych
# passwd ych
```

컨테이너를 만들 때 `--init`을 붙인 이유는 아래 「알게 된 것」에 적었다.
계정 암호는 실습용으로 따로 정했고 저장소에는 적지 않는다.

## 목차

1. [점검 체크리스트 한 장](#1-점검-체크리스트-한-장)
2. [계정과 그룹 만들기](#2-계정과-그룹-만들기)
3. [파일과 디렉토리의 rwx 대응표](#3-파일과-디렉토리의-rwx-대응표)
4. [읽기 전용 파일 삭제 실험](#4-읽기-전용-파일-삭제-실험)
5. [공유 디렉토리 그룹 경계](#5-공유-디렉토리-그룹-경계)
6. [프로세스 실행 계정 확인](#6-프로세스-실행-계정-확인)
7. [알게 된 것](#7-알게-된-것)

---

## 1. 점검 체크리스트 한 장

(요구사항 6 — 아래 2~6절의 근거 출력을 요약한 표다. 각 항목의 전체 출력은 해당 절에 있다.)

| 항목 | 확인 명령어 | 결과 |
|---|---|---|
| (채워 넣는 중) | | |

---

## 2. 계정과 그룹 만들기

요구사항대로 그룹은 `devteam` 하나, 계정은 그룹 안의 `devuser`와 그룹 밖의 `guestuser`로 만들었다.
`/srv`는 `root` 소유라서 실습 디렉토리는 `sudo mkdir`로 만든 뒤 `sudo chown`으로 소유자를 내 계정으로 바꿨다.

```
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

ych@devbox:~$ sudo -v
[sudo] password for ych: 
ych@devbox:~$ sudo mkdir -p /srv/practice
ych@devbox:~$ sudo chown ych:ych /srv/practice
ych@devbox:~$ ls -ld /srv /srv/practice
drwxr-xr-x 1 root root 4096 Dec 15 17:27 /srv
drwxr-xr-x 2 ych  ych  4096 Dec 15 17:27 /srv/practice
ych@devbox:~$ sudo groupadd devteam
ych@devbox:~$ sudo useradd -m -s /bin/bash -G devteam devuser
ych@devbox:~$ sudo useradd -m -s /bin/bash guestuser
ych@devbox:~$ sudo passwd devuser
New password: 
Retype new password: 
passwd: password updated successfully
ych@devbox:~$ sudo passwd guestuser
New password: 
Retype new password: 
passwd: password updated successfully
ych@devbox:~$ id devuser
uid=1001(devuser) gid=1002(devuser) groups=1002(devuser),1001(devteam)
ych@devbox:~$ id guestuser
uid=1002(guestuser) gid=1003(guestuser) groups=1003(guestuser)
ych@devbox:~$ getent group devteam
devteam:x:1001:devuser
ych@devbox:~$ exit
exit
```

맨 위 두 줄은 이 계정에서 `sudo`를 처음 써서 나온 안내문이다.
암호를 한 번 입력하면 같은 터미널에서는 일정 시간 다시 묻지 않기 때문에,
이후 `sudo` 명령에는 암호 프롬프트가 보이지 않는다.

`id` 출력을 읽는 방법:

- `gid=1002(devuser)` — 계정을 만들 때 자동으로 생긴 같은 이름의 **기본 그룹**이다.
- `groups=1002(devuser),1001(devteam)` — 여기에 팀 그룹 `devteam`이 **추가 그룹**으로 들어가 있다.
- `guestuser`에는 `devteam`이 없다. `getent group devteam`의 마지막 칸에도 `devuser`만 있다.

| 계정 | uid | 기본 그룹 | 추가 그룹 | devteam 소속 |
|---|---|---|---|---|
| `ych` (내 계정) | 1000 | `ych` | `sudo` | 아니오 |
| `devuser` | 1001 | `devuser` | `devteam` | 예 |
| `guestuser` | 1002 | `guestuser` | 없음 | 아니오 |

### 지금 명령을 실행하는 주체 확인하기

`su - <계정>`으로 전환하면 프롬프트 앞부분이 바뀌고 `whoami` 결과도 따라 바뀐다.
`exit`로 빠져나오면 원래 계정으로 돌아온다.

```
ych@devbox:/srv/practice$ whoami
ych
ych@devbox:/srv/practice$ su - devuser
Password: 
devuser@devbox:~$ whoami
devuser
devuser@devbox:~$ id
uid=1001(devuser) gid=1002(devuser) groups=1002(devuser),1001(devteam)
devuser@devbox:~$ pwd
/home/devuser
devuser@devbox:~$ exit
logout
ych@devbox:/srv/practice$ whoami
ych
ych@devbox:/srv/practice$ su - guestuser
Password: 
guestuser@devbox:~$ whoami
guestuser
guestuser@devbox:~$ id
uid=1002(guestuser) gid=1003(guestuser) groups=1003(guestuser)
guestuser@devbox:~$ exit
logout
ych@devbox:/srv/practice$ whoami
ych
ych@devbox:/srv/practice$ exit
exit
```

`su -`는 로그인 셸로 전환하기 때문에 작업 디렉토리까지 그 계정의 홈(`/home/devuser`)으로 바뀐다.
그래서 "내가 지금 누구로 무엇을 하고 있는지"를 프롬프트만 봐도 구분할 수 있다.
전환하려면 대상 계정에 암호가 설정돼 있어야 해서 `sudo passwd`로 먼저 암호를 정했다.

---

## 3. 파일과 디렉토리의 rwx 대응표

같은 글자 `r`, `w`, `x`라도 파일에 붙었을 때와 디렉토리에 붙었을 때 허용하는 동작이 다르다.
아래 표는 실습에서 직접 확인한 결과만 적었다.

| 대상 | `r`로 할 수 있던 것 | `w`로 할 수 있던 것 | `x`로 할 수 있던 것 | 숫자 표기 |
|---|---|---|---|---|
| 파일 | 내용을 읽는다 (`cat`) | 내용을 바꾸거나 덧붙인다 (`>>`) | 프로그램으로 실행한다 (`./run.sh`) | **444** (`-r--r--r--`) |
| 디렉토리 | 안에 든 **이름** 목록을 읽는다 (`ls`) | 안에 파일을 만들거나 지운다 (`touch`, `rm`) | 안으로 들어가고(`cd`) 안쪽 파일에 접근한다 | **555** (`dr-xr-xr-x`) |

- 파일 `444`는 소유자·그룹·기타 세 자리가 모두 `r--`이다. 읽기만 되고 쓰기와 실행은 아무도 못 한다.
- 디렉토리 `555`는 세 자리가 모두 `r-x`다. 목록을 읽고 들어갈 수는 있지만 **안에 뭘 만들거나 지울 수는 없다**.

### 파일 쪽 근거

`444`로 만든 파일에 읽기·쓰기·실행을 차례로 시도했다.

```
ych@devbox:/srv/practice$ sudo -v
[sudo] password for ych: 
ych@devbox:/srv/practice$ rm -f probe-ych.txt
ych@devbox:/srv/practice$ sudo rm -f shared/probe-dev.txt
ych@devbox:/srv/practice$ echo "첫 줄" > rwtest.txt
ych@devbox:/srv/practice$ chmod 444 rwtest.txt
ych@devbox:/srv/practice$ ls -l rwtest.txt
-r--r--r-- 1 ych ych 8 Dec 15 17:32 rwtest.txt
ych@devbox:/srv/practice$ cat rwtest.txt
첫 줄
ych@devbox:/srv/practice$ echo "둘째 줄" >> rwtest.txt
bash: rwtest.txt: Permission denied
ych@devbox:/srv/practice$ echo $?
1
ych@devbox:/srv/practice$ ./rwtest.txt
bash: ./rwtest.txt: Permission denied
ych@devbox:/srv/practice$ echo $?
126
ych@devbox:/srv/practice$ chmod 644 rwtest.txt
ych@devbox:/srv/practice$ echo "둘째 줄" >> rwtest.txt
ych@devbox:/srv/practice$ cat rwtest.txt
첫 줄
둘째 줄
ych@devbox:/srv/practice$ rm -f rwtest.txt
ych@devbox:/srv/practice$ ls -l
total 16
drwxr-xr-x 2 ych     ych     4096 Dec 15 17:30 locked
-rwxr--r-- 1 ych     ych       19 Dec 15 17:30 run.sh
-r--r--r-- 1 ych     ych       14 Dec 15 17:30 secret.txt
drwxrws--- 2 devuser devteam 4096 Dec 15 17:32 shared
ych@devbox:/srv/practice$ exit
exit
```

- `cat`은 됐다 → `r`이 있으니 내용은 읽힌다.
- `>>`는 `bash: rwtest.txt: Permission denied`로 막혔다 → `w`가 없으니 내용을 못 바꾼다.
- `./rwtest.txt`는 `Permission denied`에 종료 코드 `126`이었다 → `x`가 없으니 실행이 안 된다.
- `chmod 644`로 `w`를 붙이자마자 `>>`가 통과했고 줄이 하나 늘었다.

### 디렉토리 쪽 근거

- `w`: `dr-xr-xr-x`(555)로 만든 `/srv/practice` 안의 파일을 지우려 하자 `rm: cannot remove ...: Permission denied`가 났다 (4절).
- `r`과 `x`의 차이: `drw-r--r--`(644)로 만든 `locked/`는 `ls locked`로 **이름은 보였지만**,
  `cd locked`는 막혔고 `ls -l locked`는 상세 정보를 못 읽어 `-????????? ? ? ?`로 나왔다
  (`docs/failure-recovery.md`의 진입 거부 항목).
  즉 이름 목록은 `r`이, 안쪽 파일의 정보에 닿는 것은 `x`가 결정한다.
