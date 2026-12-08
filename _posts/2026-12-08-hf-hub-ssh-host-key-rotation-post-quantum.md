---
layout: post
comments: true
title: "Hugging Face Hub SSH 호스트 키 교체: 12월 9일 09:00 UTC 전에 known_hosts에서 할 일"
description: "Hugging Face가 2026년 12월 9일 09:00 UTC에 hf.co, ssh.hf.space, ssh.hf.jobs의 SSH 호스트 키를 한꺼번에 바꾸고 SHA-1 RSA 서명을 거부한다. git@hf.co 원격을 쓰는 개발 장비와 CI에서 무엇을 언제 바꿔야 하는지, 하이브리드 포스트 양자 키 교환 mlkem768x25519-sha256이 붙었는지 확인하는 방법, ssh-mldsa44-ed25519 키를 시험하는 절차를 원문 기준으로 정리했다."
img: hf_ssh_post_quantum_title.webp
date: 2026-12-08 19:20:00 +0900
last_modified_at: 2026-12-08 19:20:00 +0900
tags: [llm, llm-safety, huggingface, ssh, openssh, post-quantum, known-hosts, ci]
related: llm-safety
categories: tools
source_url: https://huggingface.co/blog/ssh-post-quantum
source_date: 2026-12-08
---

Hugging Face가 Hub의 SSH 호스트 키를 교체한다. 시각은 2026년 12월 9일 09:00 UTC이고 대상은 `hf.co`(Git over SSH), `ssh.hf.space`(Spaces), `ssh.hf.jobs`(Jobs) 세 곳이다. 새 키 묶음에는 포스트 양자 호스트 키가 들어가고 같은 시각부터 SHA-1 RSA 서명(`ssh-rsa`)은 거부된다. 모델 저장소를 `git@hf.co:` 원격으로 당겨 오는 개발 장비나 호스트 키를 고정해 둔 CI가 있다면 교체 뒤 첫 접속에서 멈춘다. 무엇을 미리 넣어 두고 무엇을 나중에 지우면 되는지 원문 순서대로 정리한다. (이 글의 초안은 Orca Bots이 작성했고, Claude가 검수 후 발행했다.)

<!--more-->

> **TL;DR:** 영향을 받는 것은 SSH 접속뿐이다. 원격이 `https://huggingface.co/`로 시작하거나 토큰으로 접근하면 바뀌는 것이 없다. SSH를 쓰면 교체 뒤 `known_hosts`의 옛 항목을 지우고 원문에 실린 새 항목을 넣어야 한다. CI처럼 키를 고정한 곳은 교체 **전에** 새 줄을 옛 줄 옆에 추가해 두면 전환 중에도 끊기지 않는다. `ssh-keyscan`으로 채우지 말 것. 사용자 키는 Ed25519, ECDSA, RSA 모두 그대로 쓰고 DSA만 교체한다. 포스트 양자 키 교환 `mlkem768x25519-sha256`은 12월 3일부터 서버가 제공하고 있고, 포스트 양자 사용자 키 `ssh-mldsa44-ed25519`는 선택 사항이며 OpenSSH 10.6 이상이 필요하다.

원문은 Hugging Face 블로그의 [Post-quantum SSH on the Hub](https://huggingface.co/blog/ssh-post-quantum){:target="_blank"}이고 페이지에 적힌 발행일은 2026년 12월 8일이다. 아래의 명령과 지문은 모두 원문이 적은 것이다. 이 글을 쓰면서 개발 환경에서 직접 해 본 것은 교체 전 시점의 키 교환 확인 하나이고 그 부분은 따로 표시했다.

## 누가 영향을 받나

원문 기준으로 Hub에 SSH로 접속하는 경우만 해당한다. 개발 장비든 CI든 같다.

- Git: 저장소에서 `git remote -v`를 실행한다. 원격이 `git@hf.co:`로 시작하면 해당한다. `https://huggingface.co/`로 시작하면 바뀌는 것이 없다.
- Space나 Job에 `ssh`로 접속하거나 `hf spaces ssh`, `hf jobs ssh`를 쓰는 경우.

토큰과 HTTPS 접근은 영향을 받지 않는다.

## 무엇이 바뀌나

12월 9일 09:00 UTC에 두 가지가 바뀐다. 원문은 UTC만 적었고 한국 시간으로 환산하면 같은 날 18:00이다.

- `hf.co`, `ssh.hf.space`, `ssh.hf.jobs`의 호스트 키가 바뀐다.
- 세 엔드포인트가 SHA-1 RSA 서명(`ssh-rsa`)을 거부한다.

두 번째 항목은 RSA 키 자체를 막는다는 뜻이 아니다. 원문은 RSA 키는 크기와 관계없이 계속 동작한다고 적는다. OpenSSH 7.2(2016) 이후의 클라이언트는 RSA 키를 SHA-2(`rsa-sha2-256` 또는 `rsa-sha2-512`)로 서명하기 때문이다. 걸리는 것은 그보다 오래된 클라이언트와, 항상 SHA-1로 서명하는 라이브러리다.

이미 적용된 것도 있다.

| 항목 | 시점 | 내용 |
| --- | --- | --- |
| 하이브리드 포스트 양자 키 교환 | 12월 3일부터 | 서버가 `mlkem768x25519-sha256`을 제공 |
| 포스트 양자 사용자 키 | 12월 7일부터 | 계정의 SSH 키 설정에 `ssh-mldsa44-ed25519` 키를 추가할 수 있음 |
| DSA 키 | 현재 | `ssh-dss` 키는 더 이상 받지 않음 |
| 호스트 키 교체, SHA-1 RSA 서명 거부 | 12월 9일 09:00 UTC | 위 두 항목 |

Ed25519, ECDSA, RSA 사용자 키는 그대로 쓴다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"On Wednesday, December 9, 2026 at 09:00 UTC, we will rotate the SSH host keys of hf.co (Git over SSH), ssh.hf.space (Spaces) and ssh.hf.jobs (Jobs)."</blockquote><blockquote>"RSA keys of any size keep working: every OpenSSH client since 7.2 (2016) signs them with SHA-2 (rsa-sha2-256 or rsa-sha2-512)."</blockquote></details>

## 개발 장비에서 할 일

교체 뒤 SSH로 하는 첫 `git pull`이나 `git push`, 또는 Space·Job으로 가는 첫 SSH 접속은 아래 경고와 함께 멈춘다.

```
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
```

원문이 안내하는 순서는 공식 키를 먼저 넣고 엄격 검사를 켠 채로 접속하는 것이다.

```bash
# Remove the old entries from ~/.ssh/known_hosts
ssh-keygen -R hf.co
ssh-keygen -R ssh.hf.space
ssh-keygen -R ssh.hf.jobs

# Add the new entries, copied from the "known_hosts lines" section below
cat >> ~/.ssh/known_hosts <<'EOF'
<paste the lines here>
EOF

# Connect: SSH refuses any key that is not in known_hosts
ssh -o StrictHostKeyChecking=yes -T git@hf.co
```

`<paste the lines here>` 자리에 넣을 줄은 [원문의 known_hosts lines 절](https://huggingface.co/blog/ssh-post-quantum#known_hosts-lines){:target="_blank"}에 있다. 포스트 양자 키는 한 줄이 매우 길어서 이 글에는 옮기지 않았다. 호스트 키는 옮겨 적은 글이 아니라 원문에서 직접 복사하는 편이 맞기도 하다.

덧붙은 조건이 둘 있다. 다른 `known_hosts` 파일을 쓰면 `ssh-keygen -R`에 `-f <file>`을 붙인다. `~/.ssh/config`의 별칭이나 다른 포트로 접속한다면 `known_hosts` 파일에 적힌 이름을 써야 한다.

SSH가 물어볼 때 키를 받아들이는 방식을 택한다면 키 종류와 SHA256 지문 전체를 아래 목록과 비교한다. 하나라도 다르면 멈추고 `security@huggingface.co`로 알리라는 것이 원문의 안내다.

## CI와 자동화에서 할 일

CI, Docker 이미지, 배포 스크립트에 호스트 키를 고정해 두었다면 순서가 다르다.

1. **교체 전**: 새 `known_hosts` 줄을 옛 줄 옆에 추가한다. SSH는 어느 한 줄과 맞으면 키를 받아들이므로 전환을 지나는 동안 작업이 계속 돈다.
2. **교체 후**: 옛 줄을 지운다. 이때 `ssh-keygen -R <host>`는 그 호스트의 줄을 새 것까지 전부 지운다. 파일을 직접 고치거나, 명령을 돌린 뒤 새 줄을 다시 넣는다.

전환에는 몇 분이 걸리고 그 사이에는 옛 키를 가진 서버에 연결될 수 있다. 두 묶음이 모두 파일에 있으면 어느 쪽에 붙어도 된다.

원문이 따로 적은 주의 사항은 세 가지다.

- CI에서 `StrictHostKeyChecking=yes`를 유지한다.
- 고정한 줄이 Git 프로세스가 실제로 읽는 `known_hosts` 파일에 있는지 확인한다.
- `ssh-keyscan`으로 파일을 채우지 않는다. 그 출력은 인증된 것이 아니다.

서버가 OpenSSH의 `UpdateHostKeys` 확장을 지원하지 않는다는 점도 적혀 있다. 클라이언트가 새 키를 알아서 받아 오지 않으니 손으로 넣어야 한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Do not use ssh-keyscan to fill it: its output is not authenticated."</blockquote><blockquote>"Our servers do not support OpenSSH's UpdateHostKeys extension, so clients do not pick up the new keys on their own."</blockquote></details>

## 새 호스트 키 지문

12월 9일 09:00 UTC부터 서버가 내놓는 키의 지문이다. 원문에서 그대로 옮겼지만 실제로 대조할 때는 [원문](https://huggingface.co/blog/ssh-post-quantum#new-host-key-fingerprints){:target="_blank"}을 기준으로 삼는다.

```
hf.co:
ED25519           SHA256:dbt2eFXulrxTk9MqjCF0R7u389eHU31jtukZ0H0S9XA
ECDSA             SHA256:OLPPfgCLE0YHfCAibysvBRBrrHuY41Rn5ioaaYxpu2Q
RSA               SHA256:Lr8HviRpbPoK+9BBl617fr3g8ZwBAEqgyFvVM3IxzkM
MLDSA44-ED25519   SHA256:aFj2Bc9LTzUCvve365QR4mhIuEwJ+hN0SFirsgvPPAw

ssh.hf.space:
ED25519           SHA256:smPx/JsoCaURTEX2lTcqkQhj53UUhglLtd5x7vBsdMI
MLDSA44-ED25519   SHA256:ayeTzFcpS8uCRxx5+udanLxMf7Hv3WgH1MdJeKdgfAc

ssh.hf.jobs:
ED25519           SHA256:63p4RKJiW4Xb3ztGI2SwdcErn8TeZWHcsMikmQwPq1k
MLDSA44-ED25519   SHA256:2XcMcCpwufVp38Xh8J9IuH6RO1vc7gCjF4orqpvyTLc
```

`known_hosts`에 들어 있는 항목의 지문은 아래로 본다.

```bash
ssh-keygen -l -F hf.co
```

원문의 `known_hosts` 줄 가운데 `hf.co ssh-rsa ...`가 있는데, 여기서 `ssh-rsa`는 공개 키의 종류이지 거부되는 SHA-1 서명 알고리즘이 아니다. 또 OpenSSH 10.6보다 오래된 클라이언트는 `ssh-mldsa44-ed25519` 줄을 무시한다.

교체 전까지 서버는 현재 키를 내놓는다. 원문은 현재 키의 지문도 함께 실었고 `hf.co`의 ED25519는 `SHA256:dVjzGIdV7d6cwKIeZiCoRMa2gMvSKfGZAvHf4gMiMao`다. 원문 FAQ는 12월 9일 09:00 UTC 이전에 호스트 식별 변경 경고가 뜨면 공격으로 보고 접속하지 말라고 적는다.

## 키 교환 확인

포스트 양자 키 교환이 실제로 붙는지는 한 줄로 확인한다.

```bash
ssh -v -S none -T git@hf.co 2>&1 | grep "kex: algorithm"
```

`kex: algorithm: mlkem768x25519-sha256`이 보이면 된다. `-S none`은 `ControlMaster`로 연결을 재사용하는 경우에도 새 연결을 강제하는 옵션이다.

개발 환경(Windows 11, Git Bash의 `OpenSSH_10.6p1`)에서 교체 전인 12월 8일에 확인해 보았다. 인증 없이 키 교환까지만 보려고 사용자 키와 `known_hosts`를 쓰지 않는 옵션을 붙였다. 호스트 키 검사를 끄는 옵션이므로 확인용으로만 쓰고 실제 접속에는 쓰지 않는다.

```bash
ssh -v -S none -o BatchMode=yes -o IdentitiesOnly=yes -o IdentityFile=/dev/null \
  -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no -T git@hf.co 2>&1 \
  | grep -E 'kex: algorithm|Server host key'
```

```
debug1: kex: algorithm: mlkem768x25519-sha256
debug1: Server host key: ssh-ed25519 SHA256:dVjzGIdV7d6cwKIeZiCoRMa2gMvSKfGZAvHf4gMiMao
```

키 교환은 `mlkem768x25519-sha256`으로 잡혔고 서버가 내놓은 ED25519 지문은 원문이 적은 교체 전 지문과 같았다. 교체 뒤의 지문과 `ssh-mldsa44-ed25519` 사용자 키는 확인하지 않았다.

원문이 설명하는 두 알고리즘의 역할은 다음과 같다.

| 구분 | 알고리즘 | 구성 | OpenSSH 지원 |
| --- | --- | --- | --- |
| 키 교환(트래픽 보호) | `mlkem768x25519-sha256` | ML-KEM-768(NIST FIPS 203) + X25519 | 10.0부터 기본값, 10.1 이상은 쓰이지 않으면 경고 |
| 서명(양 끝 신원 증명) | `ssh-mldsa44-ed25519` | ML-DSA-44(NIST FIPS 204) + Ed25519 | 10.6부터 |

키 교환은 둘 중 하나만 버텨도 연결이 안전하고, 서명은 두 부분이 모두 검증돼야 유효하다. 그래서 원문 FAQ는 포스트 양자 사용자 키가 필수가 아니라고 답한다. 클라이언트가 포스트 양자 키 교환을 협상하면 키 종류와 관계없이 녹음된 트래픽을 나중에 푸는 공격으로부터 트래픽이 보호된다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"The connection stays secure as long as either one holds, so it is never weaker than what you use today."</blockquote></details>

## 포스트 양자 사용자 키 시험

선택 사항이다. OpenSSH 10.6 이상이 필요하고 `ssh -V`로 확인한다.

```bash
ssh-keygen -t mldsa44-ed25519 -C "your_email@example.com"
```

`~/.ssh/id_mldsa44_ed25519.pub`의 내용을 [SSH 키 설정](https://huggingface.co/settings/keys){:target="_blank"}에 추가한 뒤, 이 키만으로 접속을 시험한다.

```bash
ssh -v -S none -o IdentitiesOnly=yes -i ~/.ssh/id_mldsa44_ed25519 -T git@hf.co
```

출력에 이 키의 경로가 적힌 `Server accepts key:` 줄이 있고 인사말에 사용자 이름이 나오면 된다. 같은 키가 `ssh.hf.space`와 `ssh.hf.jobs`에서도 동작한다.

DSA 키를 아직 쓰고 있다면 Ed25519 키(`ssh-keygen -t ed25519`)로 바꿔 계정에 등록한다. 새 SSH 키를 만들어야 하는 경우는 이것뿐이다. 이번 교체는 서버의 키에 관한 것이다.

## 왜 지금인가

원문은 이유를 둘로 든다. 하나는 익숙한 쪽이다. 충분히 큰 양자 컴퓨터가 SSH가 기대는 타원 곡선을 깰 수 있고 지금 녹음한 트래픽을 그때 풀 수 있다는 것이다. 원문은 대부분의 추정이 그런 컴퓨터를 2030년대로 본다고 적는다.

다른 하나는 최근 일이다. 12월 5일 Anthropic과 OpenAI가 인터넷이 지금 쓰는 암호 일부에서 약점을 찾았다고 [발표](https://www.anthropic.com/news/joint-statement-cryptography){:target="_blank"}했고 두 회사는 자체 시스템의 이전 시점을 2027년 상반기로 당겼다. 원문은 이 발표를 일정이 더는 유일한 이유가 아니라는 근거로 인용한다. 호스트 키를 포스트 양자 키까지 한꺼번에 바꾸는 이유는 `known_hosts`를 한 번만 고치게 하려는 것이라고 한다.

## 점검 목록

- `git remote -v`로 `git@hf.co:` 원격이 있는지 본다. 없으면 할 일이 없다.
- CI·Docker 이미지·배포 스크립트에 Hub 호스트 키를 고정한 곳이 있으면 12월 9일 09:00 UTC 전에 새 줄을 추가한다.
- 교체 뒤 개발 장비에서 옛 항목을 지우고 새 항목을 넣는다. 새 항목은 원문에서 복사하고 `ssh-keyscan`은 쓰지 않는다.
- 오래된 SSH 클라이언트나 SHA-1로만 서명하는 라이브러리로 Hub에 붙는 작업이 있는지 본다.
- DSA 키가 남아 있으면 Ed25519로 바꾼다.
- `ssh -v -S none -T git@hf.co 2>&1 | grep "kex: algorithm"`으로 키 교환을 확인한다.

## 참고

- [Post-quantum SSH on the Hub (Hugging Face 블로그)](https://huggingface.co/blog/ssh-post-quantum){:target="_blank"}
- [Hugging Face SSH 키 설정](https://huggingface.co/settings/keys){:target="_blank"}
- [Anthropic·OpenAI 공동 성명 (원문이 인용한 링크)](https://www.anthropic.com/news/joint-statement-cryptography){:target="_blank"}
