# 보너스 — 계정별 접근 범위 비교

> 미션 5절: "계정을 바꿔 가며 같은 디렉토리에 접근해 보고, 계정별 접근 범위를 표 한 장으로 정리한다.
> 요구사항 1과 3에서 만든 계정과 디렉토리를 그대로 사용한다."

요구사항 1에서 만든 계정 세 개(`ych`, `devuser`, `guestuser`)와
요구사항 3에서 만든 디렉토리 두 개(`/srv/practice`, `/srv/practice/shared`)를 그대로 썼다.
계정마다 `su -`로 전환해 같은 디렉토리에 세 가지 동작을 시도했다.

| 동작 | 측정에 쓴 명령 |
|---|---|
| 목록 읽기 | `ls <디렉토리>` |
| 파일 만들기 | `touch <디렉토리>/probe-<계정>.txt` |
| 진입 | `cd <디렉토리>` |

파일 만들기는 계정마다 다른 이름을 썼다. 같은 이름을 쓰면 이미 있는 파일의
시각만 갱신하려는 시도가 되어, 디렉토리 권한이 아니라 **파일** 권한을 재게 되기 때문이다.

## 접근 범위 표

| 계정 | 디렉토리 | 목록 읽기 | 파일 만들기 | 진입 |
|---|---|---|---|---|
| 자기 계정 (`ych`) | `/srv/practice` | 됨 | 됨 | 됨 |
| 자기 계정 (`ych`) | `/srv/practice/shared` | `ls: cannot open directory '/srv/practice/shared': Permission denied` | `touch: cannot touch '/srv/practice/shared/probe-ych.txt': Permission denied` | `bash: cd: /srv/practice/shared: Permission denied` |
| `devuser` | `/srv/practice` | 됨 | `touch: cannot touch '/srv/practice/probe-dev.txt': Permission denied` | 됨 |
| `devuser` | `/srv/practice/shared` | 됨 | 됨 | 됨 |
| `guestuser` | `/srv/practice` | 됨 | `touch: cannot touch '/srv/practice/probe-guest.txt': Permission denied` | 됨 |
| `guestuser` | `/srv/practice/shared` | `ls: cannot open directory '/srv/practice/shared': Permission denied` | `touch: cannot touch '/srv/practice/shared/probe-guest.txt': Permission denied` | `bash: cd: /srv/practice/shared: Permission denied` |

## 왜 이렇게 갈렸나

두 디렉토리의 권한은 이렇다.

```
ych@devbox:/srv/practice$ ls -ld /srv/practice /srv/practice/shared
drwxr-xr-x 4 ych     ych     4096 Dec 15 17:32 /srv/practice
drwxrws--- 2 devuser devteam 4096 Dec 15 17:32 /srv/practice/shared
```

| 디렉토리 | 소유자 자리 | 그룹 자리 | 기타 자리 |
|---|---|---|---|
| `/srv/practice` (755) | `rwx` (`ych`) | `r-x` (`ych` 그룹) | `r-x` (그 외 전부) |
| `/srv/practice/shared` (2770) | `rwx` (`devuser`) | `rws` (`devteam`) | `---` (그 외 전부) |

- `/srv/practice`는 기타 자리가 `r-x`다. `w`가 없으니 **누구나 목록을 읽고 들어갈 수는 있지만
  파일을 만들지는 못한다**. `devuser`와 `guestuser`의 결과가 똑같은 이유다.
  이 둘은 그룹도 다르고 소속도 다르지만, 둘 다 `/srv/practice`에서는 기타 자리로 묶인다.
- `/srv/practice/shared`는 기타 자리가 `---`다. 그래서 `devteam` 밖의 계정은 세 동작 모두 막힌다.
  `devuser`만 소유자 자리(`rwx`)에 걸려 전부 통과한다.
- **내 계정 `ych`가 `shared`에서 `guestuser`와 똑같이 막히는 게 핵심이다.**
  `ych`는 `sudo`를 쓸 수 있고 `/srv/practice`의 소유자지만, `devteam`에 속하지 않으므로
  그 안의 공유 디렉토리에서는 아무 특별 대우도 받지 못한다.
  권한은 "계정이 얼마나 높은가"가 아니라 **"이 대상에 대해 어느 자리에 해당하는가"**로 정해진다.

반대로 `/srv/practice`의 소유자가 `ych`라서, `ych`만 그 안에 파일을 만들 수 있다.
같은 디렉토리에서 `devuser`와 `guestuser`는 목록은 읽어도 쓰지는 못한다.
**한 계정의 접근 범위는 디렉토리마다 따로 결정된다.**

## 측정 원문

### 자기 계정 (`ych`)

```
ych@devbox:/srv/practice$ whoami
ych
ych@devbox:/srv/practice$ ls /srv/practice
locked  run.sh  secret.txt  shared
ych@devbox:/srv/practice$ touch /srv/practice/probe-ych.txt
ych@devbox:/srv/practice$ cd /srv/practice
ych@devbox:/srv/practice$ ls /srv/practice/shared
ls: cannot open directory '/srv/practice/shared': Permission denied
ych@devbox:/srv/practice$ touch /srv/practice/shared/probe-ych.txt
touch: cannot touch '/srv/practice/shared/probe-ych.txt': Permission denied
ych@devbox:/srv/practice$ cd /srv/practice/shared
bash: cd: /srv/practice/shared: Permission denied
ych@devbox:/srv/practice$ exit
exit
```

### `devuser`

```
ych@devbox:/srv/practice$ su - devuser
Password: 
devuser@devbox:~$ ls /srv/practice
locked  probe-ych.txt  run.sh  secret.txt  shared
devuser@devbox:~$ touch /srv/practice/probe-dev.txt
touch: cannot touch '/srv/practice/probe-dev.txt': Permission denied
devuser@devbox:~$ cd /srv/practice
devuser@devbox:/srv/practice$ ls /srv/practice/shared
memo.txt
devuser@devbox:/srv/practice$ touch /srv/practice/shared/probe-dev.txt
devuser@devbox:/srv/practice$ cd /srv/practice/shared
devuser@devbox:/srv/practice/shared$ exit
logout
ych@devbox:/srv/practice$ exit
exit
```

`devuser`로 `ls /srv/practice`를 하면 `probe-ych.txt`가 보인다.
내 계정이 만든 파일이다 — 목록을 읽는 것(`r`)과 파일을 만드는 것(`w`)이 별개라는 게 여기서도 드러난다.

### `guestuser`

```
ych@devbox:/srv/practice$ su - guestuser
Password: 
guestuser@devbox:~$ ls /srv/practice
locked  probe-ych.txt  run.sh  secret.txt  shared
guestuser@devbox:~$ touch /srv/practice/probe-guest.txt
touch: cannot touch '/srv/practice/probe-guest.txt': Permission denied
guestuser@devbox:~$ cd /srv/practice
guestuser@devbox:/srv/practice$ ls /srv/practice/shared
ls: cannot open directory '/srv/practice/shared': Permission denied
guestuser@devbox:/srv/practice$ touch /srv/practice/shared/probe-guest.txt
touch: cannot touch '/srv/practice/shared/probe-guest.txt': Permission denied
guestuser@devbox:/srv/practice$ cd /srv/practice/shared
-bash: cd: /srv/practice/shared: Permission denied
guestuser@devbox:/srv/practice$ exit
logout
ych@devbox:/srv/practice$ exit
exit
```

## 측정 뒤 정리

표를 채우려고 만든 `probe-*.txt`는 실습 환경에 남기지 않고 지웠다.
`shared` 안에 `devuser`가 만든 파일은 내 계정으로는 지울 수 없어서(기타 자리 `---`)
`sudo rm`으로 정리했다.

```
$ rm -f probe-ych.txt
$ sudo rm -f shared/probe-dev.txt
$ ls -l
total 16
drwxr-xr-x 2 ych     ych     4096 Dec 15 17:30 locked
-rwxr--r-- 1 ych     ych       19 Dec 15 17:30 run.sh
-r--r--r-- 1 ych     ych       14 Dec 15 17:30 secret.txt
drwxrws--- 2 devuser devteam 4096 Dec 15 17:32 shared
```
