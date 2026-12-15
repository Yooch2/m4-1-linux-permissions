# 권한 거부 3종의 재현과 복구

읽기 거부·실행 거부·디렉토리 진입 거부를 일부러 만들고, 원인을 확인한 뒤 복구한 기록이다.
대상은 전부 `/srv/practice` 안으로 한정했고, 세 시도 모두 일반 계정 `ych`로 수행했다.
`root`나 `sudo`로는 읽기 거부와 진입 거부가 애초에 발생하지 않기 때문이다.

## 한눈에 보기

| 거부 종류 | 만든 방법 | 오류 메시지 원문 | 종료 코드 | 복구 명령어 |
|---|---|---|---|---|
| 읽기 거부 | `chmod 044 secret.txt` (소유자 자리에서 `r` 제거) | `cat: secret.txt: Permission denied` | 1 | `chmod u+r secret.txt` |
| 실행 거부 | `chmod a-x run.sh` | `bash: ./run.sh: Permission denied` | 126 | `chmod u+x run.sh` |
| 디렉토리 진입 거부 | `chmod 644 locked` (디렉토리에서 `x` 제거) | `bash: cd: locked: Permission denied` | 1 | `chmod 755 locked` |

## 목차

1. [읽기 거부](#1-읽기-거부)
2. [실행 거부](#2-실행-거부)
3. [디렉토리 진입 거부](#3-디렉토리-진입-거부)
4. [같은 메시지, 다른 원인을 구분한 절차](#4-같은-메시지-다른-원인을-구분한-절차)

---

## 1. 읽기 거부

소유자 자리에서만 `r`을 뺀 `044`(`----r--r--`)로 만들었다.
일부러 그룹과 기타 자리에는 읽기 권한을 남겨 뒀다.

```
ych@devbox:/srv/practice$ sudo -v
[sudo] password for ych: 
ych@devbox:/srv/practice$ id
uid=1000(ych) gid=1000(ych) groups=1000(ych),27(sudo)
ych@devbox:/srv/practice$ echo "비밀 메모" > secret.txt
ych@devbox:/srv/practice$ chmod 044 secret.txt
ych@devbox:/srv/practice$ ls -l secret.txt
----r--r-- 1 ych ych 14 Dec 15 17:30 secret.txt
ych@devbox:/srv/practice$ cat secret.txt
cat: secret.txt: Permission denied
ych@devbox:/srv/practice$ echo $?
1
ych@devbox:/srv/practice$ stat -c "%n %A(%a) %U %G" secret.txt
secret.txt ----r--r--(44) ych ych
ych@devbox:/srv/practice$ namei -l /srv/practice/secret.txt
f: /srv/practice/secret.txt
drwxr-xr-x root root /
drwxr-xr-x root root srv
drwxr-xr-x ych  ych  practice
----r--r-- ych  ych  secret.txt
ych@devbox:/srv/practice$ sudo -u guestuser cat /srv/practice/secret.txt
비밀 메모
ych@devbox:/srv/practice$ echo $?
0
ych@devbox:/srv/practice$ chmod u+r secret.txt
ych@devbox:/srv/practice$ ls -l secret.txt
-r--r--r-- 1 ych ych 14 Dec 15 17:30 secret.txt
ych@devbox:/srv/practice$ cat secret.txt
비밀 메모
ych@devbox:/srv/practice$ echo $?
0
ych@devbox:/srv/practice$ exit
exit
```

### 원인

`ls -l`과 `id`를 같이 보면 답이 나온다.

```
$ ls -l secret.txt
----r--r-- 1 ych ych 14 Dec 15 17:30 secret.txt
$ id
uid=1000(ych) gid=1000(ych) groups=1000(ych),27(sudo)
```

파일의 소유자가 `ych`이고 지금 실행 주체도 `ych`다.
그래서 **소유자 자리(`---`)만 적용**되고, 뒤에 붙은 `r--r--`는 검사 대상이 아니다.

이걸 확실히 보여 주는 게 다음 두 줄이다. 같은 파일을, 아무 권한도 없어 보이는
`guestuser`가 읽으면 **읽힌다**.

```
$ sudo -u guestuser cat /srv/practice/secret.txt
비밀 메모
$ echo $?
0
```

`guestuser`는 소유자도 아니고 `ych` 그룹도 아니므로 **기타 자리(`r--`)**가 적용돼서 읽을 수 있다.
권한 검사는 소유자 → 그룹 → 기타 순으로 보다가 **처음 맞는 한 부류에서 끝나고,
그 자리에 권한이 없으면 뒤를 보지 않고 거부**한다는 뜻이다.
소유자라고 해서 항상 유리한 게 아니다.

### 복구

```
$ chmod u+r secret.txt
$ ls -l secret.txt
-r--r--r-- 1 ych ych 14 Dec 15 17:30 secret.txt
$ cat secret.txt
비밀 메모
```

---

## 2. 실행 거부

자기 계정 이름을 출력하는 두 줄짜리 셸 파일을 두고, 실행 권한을 줬다 뺐다 하며 확인했다.

```
ych@devbox:/srv/practice$ sudo -v
[sudo] password for ych: 
ych@devbox:/srv/practice$ echo '#!/bin/bash' > run.sh
ych@devbox:/srv/practice$ echo 'whoami' >> run.sh
ych@devbox:/srv/practice$ cat run.sh
#!/bin/bash
whoami
ych@devbox:/srv/practice$ chmod 755 run.sh
ych@devbox:/srv/practice$ ls -l run.sh
-rwxr-xr-x 1 ych ych 19 Dec 15 17:30 run.sh
ych@devbox:/srv/practice$ ./run.sh
ych
ych@devbox:/srv/practice$ echo $?
0
ych@devbox:/srv/practice$ chmod a-x run.sh
ych@devbox:/srv/practice$ ls -l run.sh
-rw-r--r-- 1 ych ych 19 Dec 15 17:30 run.sh
ych@devbox:/srv/practice$ ./run.sh
bash: ./run.sh: Permission denied
ych@devbox:/srv/practice$ echo $?
126
ych@devbox:/srv/practice$ sudo -u devuser /srv/practice/run.sh
sudo: /srv/practice/run.sh: command not found
ych@devbox:/srv/practice$ echo $?
1
ych@devbox:/srv/practice$ stat -c "%n %A(%a)" run.sh
run.sh -rw-r--r--(644)
ych@devbox:/srv/practice$ chmod u+x run.sh
ych@devbox:/srv/practice$ ls -l run.sh
-rwxr--r-- 1 ych ych 19 Dec 15 17:30 run.sh
ych@devbox:/srv/practice$ ./run.sh
ych
ych@devbox:/srv/practice$ echo $?
0
ych@devbox:/srv/practice$ exit
exit
```

### 원인

```
$ stat -c "%n %A(%a)" run.sh
run.sh -rw-r--r--(644)
```

`x`가 소유자·그룹·기타 어느 자리에도 없다. 파일 내용은 멀쩡한 셸 스크립트지만
커널이 "실행해도 되는 파일"로 인정하지 않는다.
읽기는 되기 때문에 `cat run.sh`로 내용은 그대로 볼 수 있다. **읽을 수 있다고 실행할 수 있는 게 아니다.**

종료 코드도 원인을 좁히는 단서다.

| 상황 | 메시지 | 종료 코드 |
|---|---|---|
| 실행 권한이 없음 | `bash: ./run.sh: Permission denied` | 126 |
| 파일이 아예 없음 | `bash: ./run.sh: No such file or directory` | 127 |

`126`은 "파일은 찾았는데 실행할 수 없었다"는 뜻이라서, 이 숫자만 봐도 오타가 아니라 권한 문제임을 알 수 있다.
없는 파일로 직접 확인해 봤다.

```
ych@devbox:/srv/practice$ ls -l nosuch.sh
ls: cannot access 'nosuch.sh': No such file or directory
ych@devbox:/srv/practice$ ./nosuch.sh
bash: ./nosuch.sh: No such file or directory
ych@devbox:/srv/practice$ echo $?
127
```

### 같은 원인인데 메시지가 전혀 다른 경우

같은 파일을 `sudo -u`로 다른 계정에게 실행시키면 메시지가 완전히 달라진다.

```
$ sudo -u devuser /srv/practice/run.sh
sudo: /srv/practice/run.sh: command not found
$ echo $?
1
```

원인은 똑같이 "실행 권한이 없음"인데 `Permission denied`가 아니라 `command not found`가 나왔다.
`sudo`는 실행할 명령을 먼저 찾는데, 실행 권한이 없는 파일은 **실행 가능한 명령으로 쳐주지 않아서
"그런 명령이 없다"고 답하기 때문**이다. 종료 코드도 126이 아니라 1이다.
메시지만 보고 "경로를 잘못 썼나" 하고 엉뚱한 데를 뒤질 뻔했다.
**메시지가 다르다고 원인이 다른 것도 아니다.**

### 복구

```
$ chmod u+x run.sh
$ ls -l run.sh
-rwxr--r-- 1 ych ych 19 Dec 15 17:30 run.sh
$ ./run.sh
ych
$ echo $?
0
```

복구할 때 `chmod 755`가 아니라 `chmod u+x`를 쓴 이유는, 실행이 필요한 건 내 계정뿐이라
남에게까지 실행 권한을 줄 이유가 없어서다. 그래서 결과가 `-rwxr--r--`가 됐다.

---

## 3. 디렉토리 진입 거부

디렉토리에서 `x`만 빼고 `r`은 남겨 뒀다(`644`, `drw-r--r--`).
안에 든 파일 `inside.txt`는 `644`로 **권한을 전혀 건드리지 않았다**.

```
ych@devbox:/srv/practice$ mkdir locked
ych@devbox:/srv/practice$ cd locked
ych@devbox:/srv/practice/locked$ echo "안쪽 내용" > inside.txt
ych@devbox:/srv/practice/locked$ chmod 644 inside.txt
ych@devbox:/srv/practice/locked$ cd ..
ych@devbox:/srv/practice$ ls -ld locked
drwxr-xr-x 2 ych ych 4096 Dec 15 17:30 locked
ych@devbox:/srv/practice$ ls -l locked
total 4
-rw-r--r-- 1 ych ych 14 Dec 15 17:30 inside.txt
ych@devbox:/srv/practice$ chmod 644 locked
ych@devbox:/srv/practice$ ls -ld locked
drw-r--r-- 2 ych ych 4096 Dec 15 17:30 locked
ych@devbox:/srv/practice$ cd locked
bash: cd: locked: Permission denied
ych@devbox:/srv/practice$ echo $?
1
ych@devbox:/srv/practice$ ls locked
inside.txt
ych@devbox:/srv/practice$ ls -l locked
ls: cannot access 'locked/inside.txt': Permission denied
total 0
-????????? ? ? ? ?            ? inside.txt
ych@devbox:/srv/practice$ cat locked/inside.txt
cat: locked/inside.txt: Permission denied
ych@devbox:/srv/practice$ echo $?
1
ych@devbox:/srv/practice$ namei -l /srv/practice/locked/inside.txt
f: /srv/practice/locked/inside.txt
drwxr-xr-x root root /
drwxr-xr-x root root srv
drwxr-xr-x ych  ych  practice
drw-r--r-- ych  ych  locked
                     inside.txt - Permission denied
ych@devbox:/srv/practice$ chmod 755 locked
ych@devbox:/srv/practice$ ls -ld locked
drwxr-xr-x 2 ych ych 4096 Dec 15 17:30 locked
ych@devbox:/srv/practice$ cd locked
ych@devbox:/srv/practice/locked$ cat inside.txt
안쪽 내용
ych@devbox:/srv/practice/locked$ echo $?
0
ych@devbox:/srv/practice/locked$ exit
exit
```

### 원인

여기서 중요한 건 **안쪽 파일의 권한은 멀쩡하다**는 점이다.

```
$ cat locked/inside.txt
cat: locked/inside.txt: Permission denied
```

`inside.txt`는 `644`라서 누구나 읽을 수 있어야 하는데 거부됐다.
파일에 닿으려면 경로에 있는 **모든 디렉토리를 통과(`x`)**할 수 있어야 하기 때문이다.
`locked`에서 `x`가 빠지면서 그 안쪽은 아예 들여다볼 수 없게 됐다.

`r`은 남아 있어서 생기는 차이도 재미있었다.

```
$ ls locked
inside.txt
$ ls -l locked
ls: cannot access 'locked/inside.txt': Permission denied
total 0
-????????? ? ? ? ?            ? inside.txt
```

이름 목록은 읽히는데(`r`), 각 파일의 크기·소유자·권한을 읽으려면 디렉토리를 통과해야 해서(`x`)
전부 `?`로 나온다. **디렉토리의 `r`은 "이름만", `x`는 "안쪽 내용"을 결정한다**는 걸 눈으로 봤다.

원인을 특정한 명령은 `namei -l`이다.

```
$ namei -l /srv/practice/locked/inside.txt
f: /srv/practice/locked/inside.txt
drwxr-xr-x root root /
drwxr-xr-x root root srv
drwxr-xr-x ych  ych  practice
drw-r--r-- ych  ych  locked
                     inside.txt - Permission denied
```

경로를 `/` → `srv` → `practice` → `locked` → `inside.txt` 순으로 펼쳐 주고,
막힌 지점에 `Permission denied`를 붙여 준다. `locked` 줄의 `drw-`에 `x`가 없는 게 바로 보인다.

### 복구

```
$ chmod 755 locked
$ ls -ld locked
drwxr-xr-x 2 ych ych 4096 Dec 15 17:30 locked
$ cd locked
$ cat inside.txt
안쪽 내용
```

---

## 4. 같은 메시지, 다른 원인을 구분한 절차

이번 실습에서 아래 네 가지는 **사람이 읽기에 사실상 같은 메시지**를 냈다.

| # | 명령 | 메시지 | 진짜 원인 |
|---|---|---|---|
| A | `cat secret.txt` | `cat: secret.txt: Permission denied` | 파일 자체에 `r`이 없음 (소유자 자리) |
| B | `cat locked/inside.txt` | `cat: locked/inside.txt: Permission denied` | 파일 권한은 멀쩡. **중간 디렉토리에 `x`가 없음** |
| C | `guestuser`로 `cat .../shared/memo.txt` | `cat: ...: Permission denied` | 계정이 `devteam`에 없어 **기타 자리**가 적용됨 |
| D | `./run.sh` | `bash: ./run.sh: Permission denied` | 파일에 `x`가 없음 |

A와 B는 명령도 메시지 형식도 같아서 메시지만으로는 절대 구분할 수 없었다.
그래서 아래 순서로 점검했다.

**1단계 — 지금 누구로 실행하고 있는지 확인한다.**

```
$ id
uid=1000(ych) gid=1000(ych) groups=1000(ych),27(sudo)
```

권한은 "파일에 붙은 값"과 "접근하는 계정"이 만나야 결론이 나므로 계정 확인이 먼저다.
`su`로 전환해 가며 실습할 때는 특히 지금 주체를 착각하기 쉽다.

**2단계 — 대상 파일의 권한과 소유자를 본다.**

```
$ ls -l secret.txt
----r--r-- 1 ych ych 14 Dec 15 17:30 secret.txt
```

여기서 **내가 소유자인지, 그룹 구성원인지, 둘 다 아닌지**를 판정한다.
해당하는 **한 자리만** 적용된다. A는 이 단계에서 원인이 잡혔다(소유자 자리에 `r` 없음).

**3단계 — 2단계에서 파일 권한이 멀쩡하면 경로를 단계별로 펼친다.**

```
$ namei -l /srv/practice/locked/inside.txt
```

B가 여기서 잡힌다. `ls -l`로는 `inside.txt`가 `644`라 아무 문제 없어 보이지만,
`namei -l`은 `locked` 디렉토리에 `x`가 없다는 걸 보여 준다.
**`ls -l` 한 번으로 끝내면 B를 영영 못 찾는다**는 게 이번 실습에서 제일 크게 배운 점이다.

**4단계 — 계정이 그룹에 속해 있는지 대조한다.**

```
$ id guestuser
uid=1002(guestuser) gid=1003(guestuser) groups=1003(guestuser)
$ ls -ld /srv/practice/shared
drwxrws--- 2 devuser devteam 4096 Dec 15 17:29 shared
```

C는 파일 권한도 경로도 문제가 없고, 그 계정이 `devteam`에 없다는 게 원인이다.
`id <계정>`의 `groups=`와 `ls -ld`의 그룹 칸을 맞춰 보면 바로 드러난다.

**5단계 — 실행 관련이면 종료 코드를 읽는다.**

```
$ ./run.sh
bash: ./run.sh: Permission denied
$ echo $?
126
```

`126`이면 "찾았지만 실행 불가"(권한), `127`이면 "못 찾음"(경로나 오타)이다.
D는 이 숫자로 바로 구분된다.

### 정리

- 메시지가 같다고 원인이 같지 않다 (A와 B).
- 메시지가 달라도 원인이 같을 수 있다 (D의 `Permission denied`와 `sudo -u` 실행 때의 `command not found`).
- 그래서 점검은 항상 **`id` → `ls -l` → `namei -l` → 그룹 대조 → 종료 코드** 순서로 했다.
  이 순서는 "주체 → 대상 → 경로"로 범위를 넓혀 가는 흐름이라 빠뜨리는 데가 없었다.
