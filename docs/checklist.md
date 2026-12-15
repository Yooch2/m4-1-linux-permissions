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
# apt-get update -qq
# apt-get install -y -qq sudo procps util-linux less
# useradd -m -s /bin/bash -G sudo ych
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
| 지금 명령을 실행하는 주체 | `whoami` / `id` | `ych` / `uid=1000(ych) gid=1000(ych) groups=1000(ych),27(sudo)` |
| 실습 디렉토리 소유자 | `ls -ld /srv/practice` | `drwxr-xr-x 2 ych ych` — `root` 소유인 `/srv` 아래지만 소유자를 내 계정으로 바꿔 둠 |
| 팀 그룹 생성 여부 | `getent group devteam` | `devteam:x:1001:devuser` — 구성원은 `devuser` 하나 |
| 그룹 안 계정의 소속 | `id devuser` | `gid=1002(devuser) groups=1002(devuser),1001(devteam)` — 추가 그룹에 `devteam` 있음 |
| 그룹 밖 계정의 소속 | `id guestuser` | `gid=1003(guestuser) groups=1003(guestuser)` — `devteam` 없음 |
| 계정 전환이 됐는지 | `su - devuser` 뒤 `whoami` | `devuser` (프롬프트도 `devuser@devbox:~$`로 바뀜) |
| 읽기 전용 파일의 권한 | `ls -l readonly.txt` | `-r--r--r-- 1 ych ych` (444) |
| 디렉토리에 쓰기 권한이 있을 때 삭제 | `rm readonly.txt` | 확인 물음(`remove write-protected ...?`) 후 `y` → 삭제됨 |
| 디렉토리에서 쓰기 권한을 뺐을 때 삭제 | `chmod 555 /srv/practice` 뒤 `rm -f readonly.txt` | `rm: cannot remove 'readonly.txt': Permission denied` (종료 코드 1), 파일 남음 |
| `root`로 삭제했을 때 | `sudo rm -f rootcheck.txt` | 디렉토리에 쓰기 권한이 없어도 삭제됨 (종료 코드 0) |
| 공유 디렉토리 권한·소유 | `ls -ld shared` | `drwxrws--- 2 devuser devteam` (2770, setgid) |
| 그룹 안 계정의 쓰기 | `devuser`로 `echo "team memo" > memo.txt` | 생성됨. `-rw-rw-r-- 1 devuser devteam memo.txt` (그룹이 `devteam`으로 붙음) |
| 그룹 밖 계정의 목록 읽기 | `guestuser`로 `ls -l /srv/practice/shared` | `ls: cannot open directory ...: Permission denied` (종료 코드 2) |
| 그룹 밖 계정의 파일 만들기 | `guestuser`로 `touch .../shared/memo2.txt` | `touch: cannot touch ...: Permission denied` |
| 그룹 밖 계정의 진입 | `guestuser`로 `cd /srv/practice/shared` | `-bash: cd: ...: Permission denied` |
| 거부당한 파일이 실제로 안 생겼는지 | `devuser`로 `ls -l /srv/practice/shared` | `memo.txt` 하나뿐 (`memo2.txt` 없음) |
| 셸 파일 실행 권한 | `ls -l run.sh` 뒤 `./run.sh` | `-rwxr-xr-x` → `ych` 출력, 종료 코드 `0` |
| 실행 권한을 뺀 뒤 실행 | `chmod a-x run.sh` 뒤 `./run.sh` | `bash: ./run.sh: Permission denied`, 종료 코드 `126` |
| 프로세스의 실행 계정 | `ps -eo user:20,pid,comm \| grep sleep` | `ych 740 sleep` / `root 743 sleep` / `guestuser 746 sleep` |
| 일반 계정으로 `root` 프로세스 종료 | `kill 743` | `bash: kill: (743) - Operation not permitted`, 종료 코드 1, 프로세스 살아 있음 |
| 거부 원인을 경로 단계별로 확인 | `namei -l /srv/practice/locked/inside.txt` | 각 단계 권한을 차례로 보여 줌 — `drw-r--r-- ych ych locked` 에서 막힌 것이 드러남 |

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

---

## 4. 읽기 전용 파일 삭제 실험

권한 `444`짜리 파일 하나를 두고 **똑같은 삭제 명령을 두 번** 실행했다.
두 번째 시도 전에 바꾼 것은 파일이 아니라 **파일이 들어 있는 디렉토리의 쓰기 권한**뿐이다.
두 시도 모두 일반 계정 `ych`로 수행했다.

| 시도 | 결과 |
|---|---|
| 실습 디렉토리에 읽기 전용 파일을 만들고 삭제해 본다 | 쓰기 권한이 없는 파일이라 `rm: remove write-protected regular empty file 'readonly.txt'?` 확인 물음이 떴다. `n`을 넣으면 파일이 그대로 남고, `y`를 넣으면 **삭제됐다**(`ls`에서 `No such file or directory`). |
| 같은 이름의 읽기 전용 파일을 다시 만들고, 그 파일이 들어 있는 디렉토리의 쓰기 권한을 제거한 뒤 삭제해 본다 | `rm: cannot remove 'readonly.txt': Permission denied`, 종료 코드 `1`. **파일은 그대로 남았다** (`-r--r--r-- 1 ych ych 0 ... readonly.txt`). |

전체 출력:

```
ych@devbox:/srv/practice$ sudo -v
[sudo] password for ych: 
ych@devbox:/srv/practice$ whoami
ych
ych@devbox:/srv/practice$ touch readonly.txt
ych@devbox:/srv/practice$ chmod 444 readonly.txt
ych@devbox:/srv/practice$ ls -l readonly.txt
-r--r--r-- 1 ych ych 0 Dec 15 17:27 readonly.txt
ych@devbox:/srv/practice$ ls -ld /srv/practice
drwxr-xr-x 2 ych ych 4096 Dec 15 17:27 /srv/practice
ych@devbox:/srv/practice$ rm readonly.txt
rm: remove write-protected regular empty file 'readonly.txt'? n
ych@devbox:/srv/practice$ ls -l readonly.txt
-r--r--r-- 1 ych ych 0 Dec 15 17:27 readonly.txt
ych@devbox:/srv/practice$ rm readonly.txt
rm: remove write-protected regular empty file 'readonly.txt'? y
ych@devbox:/srv/practice$ ls -l readonly.txt
ls: cannot access 'readonly.txt': No such file or directory
ych@devbox:/srv/practice$ touch readonly.txt
ych@devbox:/srv/practice$ chmod 444 readonly.txt
ych@devbox:/srv/practice$ ls -l readonly.txt
-r--r--r-- 1 ych ych 0 Dec 15 17:28 readonly.txt
ych@devbox:/srv/practice$ chmod 555 /srv/practice
ych@devbox:/srv/practice$ ls -ld /srv/practice
dr-xr-xr-x 2 ych ych 4096 Dec 15 17:28 /srv/practice
ych@devbox:/srv/practice$ rm -f readonly.txt
rm: cannot remove 'readonly.txt': Permission denied
ych@devbox:/srv/practice$ echo $?
1
ych@devbox:/srv/practice$ ls -l readonly.txt
-r--r--r-- 1 ych ych 0 Dec 15 17:28 readonly.txt
ych@devbox:/srv/practice$ sudo touch rootcheck.txt
ych@devbox:/srv/practice$ sudo chmod 444 rootcheck.txt
ych@devbox:/srv/practice$ ls -l
total 0
-r--r--r-- 1 ych  ych  0 Dec 15 17:28 readonly.txt
-r--r--r-- 1 root root 0 Dec 15 17:28 rootcheck.txt
ych@devbox:/srv/practice$ sudo rm -f rootcheck.txt
ych@devbox:/srv/practice$ echo $?
0
ych@devbox:/srv/practice$ ls -l
total 0
-r--r--r-- 1 ych ych 0 Dec 15 17:28 readonly.txt
ych@devbox:/srv/practice$ chmod 755 /srv/practice
ych@devbox:/srv/practice$ ls -ld /srv/practice
drwxr-xr-x 2 ych ych 4096 Dec 15 17:28 /srv/practice
ych@devbox:/srv/practice$ rm -f readonly.txt
ych@devbox:/srv/practice$ echo $?
0
ych@devbox:/srv/practice$ ls -l
total 0
ych@devbox:/srv/practice$ exit
exit
```

### 두 시도의 결과가 달랐던 이유

파일을 지우는 일은 **파일 내용을 건드리는 작업이 아니라, 그 파일이 들어 있는 디렉토리에서
이름 항목 하나를 빼는 작업**이다. 디렉토리는 "이름 → 파일"을 적어 둔 목록이고,
삭제는 그 목록에서 한 줄을 지우는 것이다. 그래서 커널이 확인하는 것은
**지우려는 파일의 권한이 아니라 그 파일이 들어 있는 디렉토리의 쓰기 권한(`w`)**이다.

- 1차 시도에서 파일은 `444`로 쓰기 권한이 없었지만, 상위 디렉토리 `/srv/practice`는 `755`라 쓰기가 가능했다. 그래서 삭제됐다.
- 2차 시도에서 파일 권한은 1차와 똑같은 `444`다. 바뀐 건 디렉토리를 `555`로 만들어 `w`를 뺀 것뿐인데 거부됐다.
- 즉 **파일 삭제 가능 여부를 결정한 것은 파일 자체의 권한이 아니라 상위 디렉토리의 쓰기 권한**이다.

1차에서 뜬 확인 물음은 권한 검사 결과가 아니다. `rm`이 "쓰기 권한이 없는 파일인데 정말 지울 거냐"고
사용자에게 한 번 물어보는 것일 뿐이고, `y`를 넣으면 그대로 지워진다 (`rm -f`를 쓰면 묻지 않는다).
**물어보는 것과 막는 것은 다르다**는 걸 1차와 2차를 비교하면서 확실히 알았다.

### root로 하면 왜 실험이 안 되는지

같은 상태(디렉토리 `555`)에서 `root` 권한으로는 삭제가 됐다. 위 출력의 `rootcheck.txt` 부분이다.

```
$ ls -ld /srv/practice
dr-xr-xr-x 2 ych ych 4096 Dec 15 17:28 /srv/practice
$ sudo rm -f rootcheck.txt
$ echo $?
0
```

`root`는 일반적인 권한 검사를 건너뛰기 때문에 디렉토리에 쓰기 권한이 없어도 지울 수 있다.
그래서 두 시도를 `root`로 했다면 둘 다 삭제에 성공해서 **차이가 사라지고 실험 자체가 성립하지 않는다**.
요구사항이 "두 시도는 모두 일반 계정으로 수행한다"고 못 박은 이유가 이것이라고 이해했다.
실험을 마치고 `chmod 755`로 디렉토리 쓰기 권한을 되돌린 뒤 남은 파일을 지웠다.

---

## 5. 공유 디렉토리 그룹 경계

`/srv/practice/shared`를 **`devteam` 그룹 구성원만** 읽고 쓸 수 있게 설정했다.

```
$ sudo chown devuser:devteam shared
$ sudo chmod 2770 shared
$ ls -ld shared
drwxrws--- 2 devuser devteam 4096 Dec 15 17:29 shared
```

권한 `2770`을 세 자리로 끊어 읽으면 이렇다.

| 자리 | 값 | 대상 | 할 수 있는 것 |
|---|---|---|---|
| 소유자 | `rwx` (7) | `devuser` | 목록 읽기, 파일 만들기, 진입 전부 |
| 그룹 | `rws` (7 + setgid) | `devteam` 구성원 | 소유자와 동일 |
| 기타 | `---` (0) | 그 외 **모든 계정** | 아무것도 못 한다 |

앞의 `2`는 setgid다. 이게 붙어 있으면 그 디렉토리 안에 새로 만든 파일의 그룹이
만든 사람의 기본 그룹이 아니라 **디렉토리의 그룹(`devteam`)**으로 정해진다.
아래 출력에서 `devuser`가 만든 `memo.txt`의 그룹이 `devuser`가 아니라 `devteam`인 것이 그 효과다.
공유 디렉토리에서는 이게 없으면 팀원이 만든 파일마다 그룹이 제각각이 돼서 서로 못 읽는 일이 생긴다.

### 그룹 안 계정(`devuser`)으로 접근

```
ych@devbox:/srv/practice$ sudo -v
[sudo] password for ych: 
ych@devbox:/srv/practice$ sudo mkdir shared
ych@devbox:/srv/practice$ sudo chown devuser:devteam shared
ych@devbox:/srv/practice$ sudo chmod 2770 shared
ych@devbox:/srv/practice$ ls -ld shared
drwxrws--- 2 devuser devteam 4096 Dec 15 17:29 shared
ych@devbox:/srv/practice$ stat -c "%n %a %U %G" shared
shared 2770 devuser devteam
ych@devbox:/srv/practice$ su - devuser
Password: 
devuser@devbox:~$ id
uid=1001(devuser) gid=1002(devuser) groups=1002(devuser),1001(devteam)
devuser@devbox:~$ cd /srv/practice/shared
devuser@devbox:/srv/practice/shared$ ls -la
total 8
drwxrws--- 2 devuser devteam 4096 Dec 15 17:29 .
drwxr-xr-x 3 ych     ych     4096 Dec 15 17:29 ..
devuser@devbox:/srv/practice/shared$ echo "team memo" > memo.txt
devuser@devbox:/srv/practice/shared$ cat memo.txt
team memo
devuser@devbox:/srv/practice/shared$ ls -l
total 4
-rw-rw-r-- 1 devuser devteam 10 Dec 15 17:29 memo.txt
devuser@devbox:/srv/practice/shared$ exit
logout
ych@devbox:/srv/practice$ whoami
ych
ych@devbox:/srv/practice$ exit
exit
```

목록 읽기, 파일 만들기, 내용 읽기가 전부 됐다.

### 그룹 밖 계정(`guestuser`)으로 접근

```
ych@devbox:/srv/practice$ su - guestuser
Password: 
guestuser@devbox:~$ id
uid=1002(guestuser) gid=1003(guestuser) groups=1003(guestuser)
guestuser@devbox:~$ ls -l /srv/practice/shared
ls: cannot open directory '/srv/practice/shared': Permission denied
guestuser@devbox:~$ echo $?
2
guestuser@devbox:~$ cat /srv/practice/shared/memo.txt
cat: /srv/practice/shared/memo.txt: Permission denied
guestuser@devbox:~$ echo $?
1
guestuser@devbox:~$ touch /srv/practice/shared/memo2.txt
touch: cannot touch '/srv/practice/shared/memo2.txt': Permission denied
guestuser@devbox:~$ echo $?
1
guestuser@devbox:~$ cd /srv/practice/shared
-bash: cd: /srv/practice/shared: Permission denied
guestuser@devbox:~$ echo $?
1
guestuser@devbox:~$ exit
logout
ych@devbox:/srv/practice$ id
uid=1000(ych) gid=1000(ych) groups=1000(ych),27(sudo)
ych@devbox:/srv/practice$ ls -l shared
ls: cannot open directory 'shared': Permission denied
ych@devbox:/srv/practice$ echo $?
2
ych@devbox:/srv/practice$ cat shared/memo.txt
cat: shared/memo.txt: Permission denied
ych@devbox:/srv/practice$ su - devuser
Password: 
devuser@devbox:~$ ls -l /srv/practice/shared
total 4
-rw-rw-r-- 1 devuser devteam 10 Dec 15 17:29 memo.txt
devuser@devbox:~$ exit
logout
ych@devbox:/srv/practice$ exit
exit
```

### 어느 자리가 거부를 만들었나

`guestuser`는 이 디렉토리의 **소유자도 아니고(`devuser`가 아니다) `devteam` 구성원도 아니다**.
그래서 권한 세 자리 중 **기타(other) 자리**가 적용되는데, 그 값이 `---`(0)이라서
목록 읽기·파일 만들기·진입이 모두 `Permission denied`로 막혔다.
거부를 만든 것은 소유자 자리나 그룹 자리가 아니라 **세 번째 자리인 기타 자리**다.

같은 이유로 **내 계정 `ych`도 거부된다**. `ych`는 `sudo`를 쓸 수 있는 계정이지만
`devteam`에 속하지 않으므로 여기서는 `guestuser`와 똑같이 기타 자리가 적용된다.
`sudo`를 붙이지 않는 한 `ls`도 `cat`도 안 된다. 그래서 요구사항에서
"공유 디렉토리 확인은 `devuser`로 전환한 뒤 수행"하라고 한 것이다.

`guestuser`가 `touch`로 만들려던 `memo2.txt`가 정말 안 생겼는지는
그룹 안 계정으로 목록을 다시 읽어 확인했다. `memo.txt` 하나뿐이다.

```
devuser@devbox:~$ ls -l /srv/practice/shared
total 4
-rw-rw-r-- 1 devuser devteam 10 Dec 15 17:29 memo.txt
```

---

## 6. 프로세스 실행 계정 확인

프로세스는 **실행한 계정의 권한으로 동작한다**. 그래서 어떤 프로세스가 무엇을 읽고 쓸 수 있는지
판단하려면 먼저 그게 누구로 떠 있는지를 봐야 한다.
일정 시간 유지되는 `sleep 300`을 내 계정과 `sudo`로 하나씩 띄우고 나란히 확인했다.

```
ych@devbox:/srv/practice$ sudo -v
[sudo] password for ych: 
ych@devbox:/srv/practice$ whoami
ych
ych@devbox:/srv/practice$ sleep 300 &
[1] 740
ych@devbox:/srv/practice$ sudo sleep 300 &
[2] 741
ych@devbox:/srv/practice$ sudo -u guestuser sleep 300 &
[3] 744
ych@devbox:/srv/practice$ ps -eo user:20,pid,comm | grep sleep
ych                      740 sleep
root                     743 sleep
guestuser                746 sleep
ych@devbox:/srv/practice$ kill $(pgrep -u root -x sleep)
bash: kill: (743) - Operation not permitted
ych@devbox:/srv/practice$ echo $?
1
ych@devbox:/srv/practice$ ps -eo user:20,pid,comm | grep sleep
ych                      740 sleep
root                     743 sleep
guestuser                746 sleep
ych@devbox:/srv/practice$ sudo kill $(pgrep -u root -x sleep)
ych@devbox:/srv/practice$ echo $?
0
[2]-  Terminated              sudo sleep 300
ych@devbox:/srv/practice$ ps -eo user:20,pid,comm | grep sleep
ych                      740 sleep
guestuser                746 sleep
ych@devbox:/srv/practice$ sudo pkill -u guestuser -x sleep
[3]+  Terminated              sudo -u guestuser sleep 300
ych@devbox:/srv/practice$ kill %1
ych@devbox:/srv/practice$ ps -eo user:20,pid,comm | grep sleep
[1]+  Terminated              sleep 300
ych@devbox:/srv/practice$ exit
exit
```

`ps -eo user:20,pid,comm`에서 `user:20`은 계정 이름 열의 너비를 20자로 늘린 것이다.
기본값은 8자라서 `guestuser`(9자)가 `guestus+`처럼 잘린다. 잘린 이름으로는 계정을 구분할 수 없어서 넓혔다.

| 띄운 방법 | `ps`에 찍힌 실행 계정 | 그 프로세스가 할 수 있는 일 |
|---|---|---|
| `sleep 300 &` | `ych` | 내 계정이 접근할 수 있는 범위까지만 |
| `sudo sleep 300 &` | `root` | 권한 검사를 건너뛰므로 사실상 전부 |
| `sudo -u guestuser sleep 300 &` | `guestuser` | `guestuser`의 범위까지만 |

같은 `sleep`인데 `ps`의 계정 열이 다르다. `sudo`를 붙였다는 사실은 명령이 끝난 뒤에도
**프로세스에 계속 남아 있다**는 뜻이다.

### 일반 계정으로 root 프로세스를 kill 해 보기

```
$ kill $(pgrep -u root -x sleep)
bash: kill: (743) - Operation not permitted
$ echo $?
1
```

거부된 뒤 `ps`로 다시 보면 PID 743은 그대로 살아 있다.
신호를 보내려면 보내는 쪽과 받는 쪽의 **계정이 같거나 보내는 쪽이 `root`**여야 하기 때문이다.
`sudo kill`로 바꾸자 종료 코드 `0`과 함께 `[2]- Terminated` 가 찍히며 정리됐다.

신호의 종류를 바꾸면 되는지도 따로 확인했다. 아래는 `sleep`을 다시 띄워서 해본 것이라 PID가 다르다.

```
ych@devbox:/srv/practice$ ps -eo user:20,pid,comm | grep sleep
root                     927 sleep
ych@devbox:/srv/practice$ kill $(pgrep -u root -x sleep)
bash: kill: (927) - Operation not permitted
ych@devbox:/srv/practice$ echo $?
1
ych@devbox:/srv/practice$ kill -9 $(pgrep -u root -x sleep)
bash: kill: (927) - Operation not permitted
ych@devbox:/srv/practice$ echo $?
1
ych@devbox:/srv/practice$ ps -eo user:20,pid,comm | grep sleep
root                     927 sleep
```

`kill -9`도 똑같이 거부됐고 프로세스는 살아 있다.
`-9`는 "받는 쪽이 무시할 수 없는 신호"라는 뜻이지 권한을 뚫는 옵션이 아니다.
애초에 신호를 **보낼 자격**이 없으면 종류와 상관없이 막힌다.

### 실행 계정을 확인해야 하는 이유와 sudo를 쓰는 범위

서비스가 "파일을 못 읽는다"는 문제를 만나면 파일 권한만 봐서는 답이 안 나온다.
그 서비스를 **어느 계정으로 띄웠는지**에 따라 권한 세 자리 중 어느 자리가 적용되는지가 달라지기 때문이다.
그래서 `ps`로 실행 계정을 먼저 확인하고, 그 계정 기준으로 `ls -l`과 `id`를 맞춰 봐야 원인을 찾을 수 있다.

`sudo`는 **관리자 권한이 꼭 필요한 작업에만** 썼다. 이번 실습에서는
① `root` 소유인 `/srv` 아래에 디렉토리 만들기, ② 계정·그룹 생성과 암호 설정,
③ 다른 계정 소유의 파일·프로세스 정리, ④ 다른 계정으로 바꿔 실행해 보기(`sudo -u`) 네 가지였다.

나머지를 전부 `sudo`로 했다면 거부가 아예 발생하지 않아서 이번 미션의 실험이 성립하지 않는다.
실제로 요구사항 2의 두 시도를 `root`로 했을 때 결과가 같아진 것이 그 예다.
또 `sudo`로 띄운 프로세스는 작업이 끝날 때까지 `root` 권한을 그대로 유지하므로,
오래 떠 있는 프로그램일수록 꼭 필요한 게 아니면 일반 계정으로 띄우는 편이 안전하다.

---

## 7. 알게 된 것

**파일을 지킬지 말지는 그 파일이 아니라 디렉토리가 정한다.**
`444`로 잠가 둔 파일이 그대로 지워지는 걸 보고 제일 놀랐다.
"아무나 내 문서를 삭제하지 못하게" 하려면 파일을 읽기 전용으로 만드는 게 아니라
**그 문서가 들어 있는 디렉토리의 쓰기 권한**을 손봐야 한다.
미션 제목이 가리키는 게 이거였다.

**권한 검사는 소유자 → 그룹 → 기타 중 처음 맞는 한 부류에서 끝난다.**
`044`(`----r--r--`)짜리 파일을 만들었더니 **소유자인 내가 못 읽는데 `guestuser`는 읽혔다**.
소유자인 내게는 소유자 자리 `---`만 적용되고, 뒤에 붙은 `r--r--`는 아예 보지 않기 때문이다.
"권한이 하나라도 있으면 되겠지"라고 생각하면 틀린다. 자세한 출력은 `docs/failure-recovery.md`에 있다.

**`Permission denied`는 원인을 알려 주지 않는다.**
파일 권한 때문인지, 중간 디렉토리의 `x` 때문인지, 계정이 그룹에 없어서인지 메시지가 똑같다.
`namei -l`로 경로를 단계별로 펼쳐 보는 습관을 들였다.

**컨테이너를 `--init` 없이 띄우면 좀비 프로세스가 쌓인다.**
처음엔 `sleep infinity`를 PID 1로 두고 컨테이너를 만들었는데,
백그라운드로 띄운 `sleep`을 정리한 뒤 `ps`에 `sleep <defunct>`가 남아서 사라지지 않았다.
PID 1이 된 프로세스가 끝난 자식을 거둬들이는 일(reaping)을 하지 않으면 좀비가 그대로 남는다.
`sleep infinity`는 그걸 안 해 준다. `--init`을 붙이면 PID 1이 `docker-init`이 되고 그 일을 대신한다.

```
$ docker exec codyssey-linux ps -eo pid,comm --no-headers
      1 docker-init
      7 tail
    882 ps
```

마지막 줄의 `ps`는 목록을 뽑으려고 방금 실행한 명령 자신이다.
PID 1이 `docker-init`으로 바뀐 뒤로는 백그라운드 프로세스를 정리해도 `<defunct>`가 남지 않는다.

**`su -`는 환경 변수까지 그 계정 기준으로 초기화한다.**
`su - devuser`로 전환하면 작업 디렉토리가 `/home/devuser`로 바뀔 뿐 아니라
`LANG` 같은 환경 변수도 원래 계정 것을 물려받지 않는다.
전환 전 터미널에서는 한글이 잘 보이다가 전환 후에 깨지는 걸 보고 알았다.
"전환했다"는 게 단순히 이름표만 바꾸는 게 아니라는 뜻이다.

**`rm`의 확인 물음은 터미널에서 실행할 때만 뜬다.**
읽기 전용 파일을 `rm`하면 "정말 지우냐"고 묻지만, 파이프로 입력을 넣으면 아예 묻지 않는다.
아래는 지우지 말라는 뜻으로 `n`을 넣었는데도 파일이 사라진 경우다.

```
ych@devbox:/srv/practice$ ls -l ro.txt
-r--r--r-- 1 ych ych 0 Dec 15 17:45 ro.txt
ych@devbox:/srv/practice$ printf "n\n" | rm ro.txt
ych@devbox:/srv/practice$ ls -l ro.txt
ls: cannot access 'ro.txt': No such file or directory
```

`rm`은 입력이 터미널이 아니면 물어볼 상대가 없다고 보고 그냥 진행한다.
확인 물음은 권한 검사가 아니라 사람에게 주는 경고일 뿐이라서,
스크립트 안에 `rm`을 쓸 때는 그 경고가 없다고 보고 짜야 한다.
