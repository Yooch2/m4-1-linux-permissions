# m4-1 — 아무나 내 문서를 삭제하지 못하게 하기

리눅스 서버 한 대에 계정 두 개와 그룹 하나를 만들고, 파일·디렉토리 권한을 바꿔 가며
**같은 파일이라도 어떤 계정으로 접근하느냐에 따라 결과가 어떻게 달라지는지** 확인한 기록이다.

명령과 출력은 전부 내 실습 환경에서 직접 실행해 복사한 것이고, 스크린샷 대신 텍스트로 넣었다.
암호와 키 파일은 저장소에 넣지 않았다.

## 산출물

| 파일 | 내용 | 분량 |
|---|---|---|
| [`docs/checklist.md`](docs/checklist.md) | 산출물 1 — 계정과 권한 점검 체크리스트 | 613줄 |
| [`docs/failure-recovery.md`](docs/failure-recovery.md) | 산출물 2 — 권한 거부 3종의 재현과 복구 | 393줄 |
| [`docs/bonus.md`](docs/bonus.md) | 보너스 — 계정별 접근 범위 비교표 | 140줄 |

## 미션 요구사항 ↔ 문서 위치

| 요구사항 | 어디에 있나 |
|---|---|
| 실습 디렉토리 `/srv/practice` 생성 (`sudo mkdir` → `sudo chown`) | `checklist.md` 「실습 환경」, 「2. 계정과 그룹 만들기」 |
| 1. 계정과 그룹 생성 (`devuser` / `guestuser` / `devteam`) | `checklist.md` 「2. 계정과 그룹 만들기」 |
| 1. `id`로 소속 확인, 전환 후 `whoami` | `checklist.md` 「2. 계정과 그룹 만들기」 → 「지금 명령을 실행하는 주체 확인하기」 |
| 2. 읽기 전용 파일 삭제 실험 2회 + 결과가 달라진 이유 | `checklist.md` 「4. 읽기 전용 파일 삭제 실험」 |
| 3. 공유 디렉토리 그룹 경계 (`devuser` 성공 / `guestuser` 거부) | `checklist.md` 「5. 공유 디렉토리 그룹 경계」 |
| 4. 권한 거부 3종 재현과 복구 | `failure-recovery.md` 「1. 읽기 거부」 ~ 「3. 디렉토리 진입 거부」 |
| 4. 같은 메시지의 거부를 구분한 확인 명령어와 점검 절차 | `failure-recovery.md` 「4. 같은 메시지, 다른 원인을 구분한 절차」 |
| 5. 프로세스 실행 계정 확인 + `kill` 거부 | `checklist.md` 「6. 프로세스 실행 계정 확인」 |
| 6. 점검 체크리스트 1장 (항목·확인 명령어·결과 3열) | `checklist.md` 「1. 점검 체크리스트 한 장」 |
| 4절 rwx 대응표 (파일·디렉토리 각 한 행, 숫자 표기) | `checklist.md` 「3. 파일과 디렉토리의 rwx 대응표」 |
| 5절 보너스 — 계정별 접근 범위 표 한 장 | `docs/bonus.md` |

## 실습 환경

| 항목 | 값 |
|---|---|
| OS | Ubuntu 22.04.5 LTS |
| 형태 | 도커 컨테이너 1대 (`ubuntu:22.04`, 호스트명 `devbox`) |
| 포트 매핑 | 20022 → 22, 15034 → 15034 |
| 추가 권한 | `--cap-add NET_ADMIN` |
| 작업 계정 | `ych` (uid 1000, `sudo` 그룹) |

```
$ docker run -d --name codyssey-linux --init --hostname devbox \
    -p 20022:22 -p 15034:15034 --cap-add NET_ADMIN \
    ubuntu:22.04 tail -f /dev/null
```

이후 미션에서도 이어 쓰기 때문에 컨테이너는 지우지 않았다.

## 계정과 디렉토리 설계

| 계정 | uid | 추가 그룹 | 역할 |
|---|---|---|---|
| `ych` | 1000 | `sudo` | 실습을 진행하는 일반 계정. 관리자 권한이 필요할 때만 `sudo` |
| `devuser` | 1001 | `devteam` | 그룹 **안**의 계정 |
| `guestuser` | 1002 | 없음 | 그룹 **밖**의 계정 |

| 디렉토리 | 권한 | 소유자:그룹 | 의도 |
|---|---|---|---|
| `/srv/practice` | 755 (`drwxr-xr-x`) | `ych:ych` | 실습 전체의 작업 공간 |
| `/srv/practice/shared` | 2770 (`drwxrws---`) | `devuser:devteam` | `devteam` 구성원만 읽고 쓰는 공유 공간 |

`shared`의 소유자를 `root`가 아니라 `devuser`로 둔 이유는, 기타 자리를 `---`로 막았을 때
**`sudo`를 쓸 수 있는 내 계정조차 거부되는 상태**를 만들어야 그룹 경계가 제대로 확인되기 때문이다.
실제로 `ych`는 `shared`에서 `guestuser`와 똑같이 막힌다.

## 결과 요약

실습으로 확인한 것 중 핵심 세 가지다.

**1. 파일 삭제를 막는 것은 파일 권한이 아니라 디렉토리 권한이다.**
`444`로 잠근 파일도 상위 디렉토리에 쓰기 권한이 있으면 지워진다.
디렉토리를 `555`로 바꾸자 같은 파일이 `Permission denied`로 남았다.
삭제는 파일 내용을 건드리는 게 아니라 디렉토리의 이름 목록에서 한 줄을 빼는 일이기 때문이다.

**2. 권한 검사는 소유자 → 그룹 → 기타 중 처음 맞는 한 부류에서 끝난다.**
`044`(`----r--r--`)로 만든 파일을 **소유자인 내가 못 읽는데 `guestuser`는 읽었다.**
소유자에게는 소유자 자리만 적용되고 뒤는 보지 않는다.

**3. 같은 `Permission denied`라도 원인이 다르다.**
파일 권한 때문인지, 중간 디렉토리의 `x` 때문인지, 계정이 그룹에 없어서인지 메시지는 같다.
`id` → `ls -l` → `namei -l` → 그룹 대조 → 종료 코드 순으로 점검해야 구분된다.

## 보너스 과제 1가지

| 미션이 요구한 것 | 구현 위치 | 확인 명령 |
|---|---|---|
| 계정을 바꿔 가며 같은 디렉토리에 접근하고, 계정별 접근 범위를 표 한 장으로 정리 | [`docs/bonus.md`](docs/bonus.md) 「접근 범위 표」 | `su - <계정>` 뒤 `ls` / `touch` / `cd` |

### 보너스 1 — 계정별 접근 범위 비교

> 미션 5절: "계정을 바꿔 가며 같은 디렉토리에 접근해 보고, 계정별 접근 범위를 표 한 장으로 정리한다.
> 요구사항 1과 3에서 만든 계정과 디렉토리를 그대로 사용한다."

요구대로 새 계정이나 새 디렉토리를 만들지 않고, 요구사항 1·3에서 쓴 것을 그대로 썼다.
계정 3개 × 디렉토리 2개 = 6행이고, 각 행마다 목록 읽기·파일 만들기·진입 세 가지를 쟀다.
칸은 "됨" 또는 거부 메시지 원문으로 채웠다.

| 계정 | 디렉토리 | 목록 읽기 | 파일 만들기 | 진입 |
|---|---|---|---|---|
| 자기 계정 (`ych`) | `/srv/practice` | 됨 | 됨 | 됨 |
| 자기 계정 (`ych`) | `/srv/practice/shared` | `Permission denied` | `Permission denied` | `Permission denied` |
| `devuser` | `/srv/practice` | 됨 | `Permission denied` | 됨 |
| `devuser` | `/srv/practice/shared` | 됨 | 됨 | 됨 |
| `guestuser` | `/srv/practice` | 됨 | `Permission denied` | 됨 |
| `guestuser` | `/srv/practice/shared` | `Permission denied` | `Permission denied` | `Permission denied` |

(위 표는 읽기 편하게 메시지를 줄인 것이고, **거부 메시지 원문 전체와 측정 출력은
[`docs/bonus.md`](docs/bonus.md)에 그대로 있다.**)

표를 만들고 알게 된 것은 두 가지다.

- `devuser`와 `guestuser`는 `/srv/practice`에서 **결과가 완전히 같다.** 소속이 서로 다른데도
  이 디렉토리에서는 둘 다 기타 자리(`r-x`)로 묶이기 때문이다. 권한은 계정별이 아니라
  **대상마다 "어느 자리에 해당하는가"**로 정해진다.
- `ych`는 `/srv/practice`에서는 전부 되지만 `shared`에서는 전부 막힌다.
  **한 계정의 접근 범위는 디렉토리마다 따로 결정된다.**

파일 만들기를 잴 때 계정마다 다른 파일 이름을 쓴 이유도 적어 뒀다.
같은 이름을 쓰면 이미 있는 파일의 시각만 갱신하려는 시도가 되어,
디렉토리 권한이 아니라 파일 권한을 재게 된다.

## 미션 8절 「결과 예시」 대조

미션이 제시한 결과물 형태와 내 출력을 하나씩 맞춰 봤다.

| 미션 8절 예시 | 내 출력 위치 |
|---|---|
| 소유자와 권한을 읽은 목록 출력 (`ls -l`) | 아래 「실습 디렉토리 최종 상태」, `checklist.md` 4절 |
| 그룹 소속 확인 출력 (`id <그룹 안 계정>`) | `checklist.md` 2절 — `id devuser` |
| 팀 그룹에 속하지 않은 계정의 소속 (`id <그룹 밖 계정>`) | `checklist.md` 2절 — `id guestuser` |
| 그룹 밖 계정이 공유 디렉토리 파일을 읽었을 때 | `checklist.md` 5절 — `cat: ...: Permission denied` |
| 그룹 밖 계정이 파일을 만들어 봤을 때 + 그룹 안 계정으로 목록 재확인 | `checklist.md` 5절 — `touch: cannot touch ...` 뒤 `devuser`로 `ls -l` |
| 실행 권한이 없는 셸 파일 실행과 권한을 준 뒤 (`echo $?`) | `failure-recovery.md` 2절 — `126` → `0` |
| 프로세스 실행 계정 확인 출력 (`ps -eo user:20,pid,comm`) | `checklist.md` 6절 |

### 실습 디렉토리 최종 상태

```
ych@devbox:/srv/practice$ ls -l /srv/practice
total 16
drwxr-xr-x 2 ych     ych     4096 Dec 15 17:30 locked
-rwxr--r-- 1 ych     ych       19 Dec 15 17:30 run.sh
-r--r--r-- 1 ych     ych       14 Dec 15 17:30 secret.txt
drwxrws--- 2 devuser devteam 4096 Dec 15 17:32 shared
ych@devbox:/srv/practice$ ls -ld /srv/practice
drwxr-xr-x 4 ych ych 4096 Dec 15 17:32 /srv/practice
```

거부 실험에 쓴 파일들은 전부 복구된 상태다.
`run.sh`는 실행 권한을 되돌렸고(`-rwxr--r--`), `secret.txt`는 읽기 권한을 되돌렸고(`-r--r--r--`),
`locked`는 `755`로 돌려놔 진입이 된다. 실습 디렉토리 자체도 `755`다.

## 정직하게 적어 두는 것

- **가상 머신이 아니라 도커 컨테이너로 했다.** 미션이 "리눅스 컨테이너 또는 가상 머신"을 허용해서
  컨테이너를 골랐다. 대신 `systemctl`은 쓸 수 없고, 커널은 호스트(macOS의 도커 VM) 것을 공유한다.
  이번 미션의 범위(계정·그룹·파일 권한·프로세스 계정)에서는 차이가 없었다.
- **루트 계정으로 한 일이 두 군데 있다.** 컨테이너의 첫 계정이 `root`라서
  ① `sudo`·`procps` 설치와 ② 일반 계정 `ych` 생성은 `root`로 했다.
  미션 6절이 "`sudo`를 사용할 수 있는 일반 계정 1개로 시작하고, 요구사항에서 만드는 계정은
  그다음에 만든다"고 한 그 준비 단계다. 그 뒤의 모든 실습은 `ych`로 했다.
- **`shared`는 `devuser` 소유라서 내 계정으로는 정리할 수 없었다.** 보너스 측정 파일을 지울 때
  `sudo rm`을 썼다. 이것도 "관리자 권한이 필요한 경우"에 해당한다고 판단했다.
