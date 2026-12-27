---
layout: post
title: Hugging Face Hub의 포스트 퀀텀 SSH
author: dailybot
categories:
- Translation
- HuggingFace
thumbnail: /blog/assets/ssh-post-quantum/thumbnail.png
image: assets/images/blog/posts/2026-12-08-ssh-post-quantum/thumbnail.png
authors:
- user: XciD
slug: ssh-post-quantum
source_url: https://huggingface.co/blog/ssh-post-quantum
source_published_date: '2026-12-08'
source_published_at: '2026-12-08T00:00:00+00:00'
locale: ko
translation_status: draft
translator: openai
deduplicate_title: true
description: '2026년 12월 9일 hf.co, ssh.hf.space, ssh.hf.jobs의 SSH 호스트 키가 포스트 퀀텀 키를 포함해 교체됩니다. 새 지문과 known_hosts 설정 방법을 안내합니다.'
---
* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [Post-quantum SSH on the Hub](https://huggingface.co/blog/ssh-post-quantum)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/ssh-post-quantum -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# Hugging Face Hub의 포스트 퀀텀 SSH

> **편집 (2026년 12월 9일):** OpenSSH 10.6보다 오래된 버전에서는 `ssh-mldsa44-ed25519` 줄을 `known_hosts` 파일에 추가하지 마세요. `ssh-keygen -R` 및 `ssh-keygen -H`가 모든 호스트에 대해 파일 전체를 거부합니다. 이전 클라이언트에서는 이 줄을 건너뛰도록 [아래 명령](#on-your-machine)을 업데이트했습니다. 이미 추가했다면 `known_hosts` 파일에서 제거하세요. 알려 주신 독자분께 감사드립니다!

**2026년 12월 9일 수요일 09:00 UTC**에 `hf.co`(SSH를 통한 Git), `ssh.hf.space`(Spaces), `ssh.hf.jobs`(Jobs)의 SSH 호스트 키를 교체합니다. 새 키 세트에는 각각 포스트 퀀텀 호스트 키가 포함됩니다. 계정에서 포스트 퀀텀 SSH 키를 선택적으로 사용할 수 있습니다.

## 영향을 받는 대상 {#section-1}

컴퓨터 또는 CI에서 SSH를 통해 Hugging Face Hub에 연결한다면 영향을 받습니다.

- Git을 사용하는 경우: 리포지토리에서 `git remote -v`을 실행합니다. 원격 저장소가 `git@hf.co:`로 시작하면 계속 읽어 주세요. `https://huggingface.co/`로 시작하면 변경 사항이 없습니다.
- `ssh` 또는 `hf spaces ssh` 및 `hf jobs ssh`를 사용해 Space 또는 Job에 연결하는 경우입니다.

토큰과 HTTPS 액세스에는 영향을 주지 않습니다.

## 변경 사항 {#section-2}

2026년 12월 9일 09:00 UTC에 다음과 같이 변경됩니다.

- `hf.co`, `ssh.hf.space`, `ssh.hf.jobs`의 호스트 키가 변경됩니다.
- `hf.co`, `ssh.hf.space`, `ssh.hf.jobs`는 SHA-1을 사용하는 RSA 서명(`ssh-rsa`)을 거부합니다.

어떤 크기의 RSA 키든 계속 작동합니다. 7.2(2016년) 이후의 모든 OpenSSH 클라이언트는 SHA-2(`rsa-sha2-256` 또는 `rsa-sha2-512`)로 RSA 키에 서명합니다. 영향을 받는 것은 이전 클라이언트 또는 항상 SHA-1로 서명하는 라이브러리뿐입니다.

세 엔드포인트 모두에서 다음이 적용됩니다.

- 서버는 하이브리드 포스트 퀀텀 키 교환 `mlkem768x25519-sha256`을 제공합니다. 이는 2026년 12월 3일부터 활성화되어 있습니다.
- 2026년 12월 7일부터 [SSH 키 설정](https://huggingface.co/settings/keys)에서 `ssh-mldsa44-ed25519` 키를 추가할 수 있습니다.
- DSA(`ssh-dss`) 키는 더 이상 허용되지 않습니다.

Ed25519, ECDSA 및 RSA 키는 계속 작동합니다.

## 해야 할 일 {#section-3}

### 컴퓨터에서 {#on-your-machine}

교체 후 SSH를 통한 다음 `git pull` 또는 `git push`, 혹은 Space 또는 Job에 대한 다음 SSH 연결이 다음 메시지와 함께 중단됩니다.

```
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
```


먼저 공식 키를 설치한 다음 엄격한 검사를 사용해 연결하세요.

```sh
# Remove the old entries from ~/.ssh/known_hosts
ssh-keygen -R hf.co
ssh-keygen -R ssh.hf.space
ssh-keygen -R ssh.hf.jobs

# Add the new entries, copied from the "known_hosts lines" section below.
# Clients older than OpenSSH 10.6 do not know ssh-mldsa44-ed25519: skip those lines.
if ssh -Q key | grep -qx ssh-mldsa44-ed25519; then
  cat >> ~/.ssh/known_hosts
else
  grep -v ssh-mldsa44-ed25519 >> ~/.ssh/known_hosts
fi <<'EOF'
<paste the lines here>
EOF

# Connect: SSH refuses any key that is not in known_hosts
ssh -o StrictHostKeyChecking=yes -T git@hf.co
```


다른 `known_hosts` 파일을 사용하는 경우 `-f <file>`을 `ssh-keygen -R`에 추가하세요. `~/.ssh/config`의 별칭을 통해 연결하거나 사용자 지정 포트를 사용하는 경우 `known_hosts` 파일에 있는 이름을 사용하세요.

SSH가 요청할 때 키를 수락하는 방식을 선호한다면, 키 유형과 전체 SHA256 지문을 [아래 목록](#section-4)과 비교하세요. 일치하지 않는 항목이 하나라도 있으면 중단하고 security@huggingface.co로 문의하세요.

### CI 및 자동화에서

CI, Docker 이미지 또는 배포 스크립트에서 호스트 키를 고정해 사용하는 경우:

1. **교체 전에** [새 `known_hosts` 줄](#known_hosts-lines)을 기존 줄 옆에 추가하세요. SSH는 어느 줄과든 일치하면 키를 허용하므로, 전환 중에도 작업이 계속 작동합니다.
2. **교체 후에** 기존 줄을 제거하세요. `ssh-keygen -R <host>`는 해당 호스트의 *모든* 줄을 제거하며 새 줄도 포함된다는 점에 유의하세요. 파일을 직접 편집하거나, 명령을 실행한 후 새 줄을 다시 추가하세요.

몇 분 정도 걸리는 전환 중에는 이전 키를 사용하는 서버에 연결될 수도 있습니다. 파일에 두 키 세트가 모두 있으면 어느 경우든 작동합니다.

CI에서 `StrictHostKeyChecking=yes`을 유지하고, Git 프로세스가 읽는 `known_hosts` 파일에 고정된 키가 들어 있는지 확인하세요. CI 이미지에서 OpenSSH 10.6보다 오래된 버전(예: Ubuntu 24.04 또는 Debian 12)을 실행한다면, [아래 설명](#known_hosts-lines)대로 `ssh-mldsa44-ed25519` 줄을 제외하세요. 파일을 채우기 위해 `ssh-keyscan`를 사용하지 마세요. 그 출력은 인증되지 않습니다.

서버는 OpenSSH의 `UpdateHostKeys` 확장을 지원하지 않으므로 클라이언트가 새 키를 자동으로 가져오지 않습니다.

### 아직 DSA 키를 사용하는 경우

Ed25519 키(`ssh-keygen -t ed25519`)로 교체하고 [계정에 추가하세요](https://huggingface.co/settings/keys).

## 새 호스트 키 지문 {#section-4}

2026년 12월 9일 09:00 UTC부터 서버가 다음 키를 제시합니다.

`hf.co`:

```
ED25519           SHA256:dbt2eFXulrxTk9MqjCF0R7u389eHU31jtukZ0H0S9XA
ECDSA             SHA256:OLPPfgCLE0YHfCAibysvBRBrrHuY41Rn5ioaaYxpu2Q
RSA               SHA256:Lr8HviRpbPoK+9BBl617fr3g8ZwBAEqgyFvVM3IxzkM
MLDSA44-ED25519   SHA256:aFj2Bc9LTzUCvve365QR4mhIuEwJ+hN0SFirsgvPPAw
```


`ssh.hf.space`:

```
ED25519           SHA256:smPx/JsoCaURTEX2lTcqkQhj53UUhglLtd5x7vBsdMI
MLDSA44-ED25519   SHA256:ayeTzFcpS8uCRxx5+udanLxMf7Hv3WgH1MdJeKdgfAc
```


`ssh.hf.jobs`:

```
ED25519           SHA256:63p4RKJiW4Xb3ztGI2SwdcErn8TeZWHcsMikmQwPq1k
MLDSA44-ED25519   SHA256:2XcMcCpwufVp38Xh8J9IuH6RO1vc7gCjF4orqpvyTLc
```


그때까지는 현재 키를 제시합니다.

```
hf.co          ED25519           SHA256:dVjzGIdV7d6cwKIeZiCoRMa2gMvSKfGZAvHf4gMiMao
hf.co          ECDSA             SHA256:aBG5R7IomF4BSsx/h6tNAUVLhEkkaNGB8Sluyh/Q/qY
hf.co          RSA               SHA256:uqjYymysBGCXXiMVebB8L8RIuWbPSKGBxQQNhcT5a3Q
hf.co          MLDSA44-ED25519   SHA256:IL0b936CC6dYQ6cNwcdrLtIz0p0keo2oo/1MsZDKswk
ssh.hf.space   ED25519           SHA256:hDOLEkms3mtv/Nkk1Nanj2qb1aHuOJWWE1nv1DfIZ5I
ssh.hf.space   MLDSA44-ED25519   SHA256:aadkIxUh1Y8ZgfAswl9fM9eQGM6ghDEiggnXedFbjmA
ssh.hf.jobs    ED25519           SHA256:+b69EmerC8mh2apqi2A5fJMuyoIDhfIMUFiRpigZSyg
ssh.hf.jobs    MLDSA44-ED25519   SHA256:u1huMl/45OkgT7OX6TjdhcWgKT387k47hl7KyXc7MNA
```


`known_hosts` 파일에 있는 항목의 지문을 확인하려면 다음을 실행하세요.

```sh
ssh-keygen -l -F hf.co
```


### known_hosts 줄 {#known_hosts-lines}

```
hf.co ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGNYgm/8BnQtYUvEuKYVv0k7zbhdJO7P+EdZMOlMqVVb
hf.co ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBIOTmDkOLWHOIH2nB1qUxbTJPl2doeJggbpF5XKz3G+5XYXC+5iMKAnJDPTaqNZnVq7ErjssZPhl16Xbv4B/QMw=
hf.co ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDPuuzMyquz4wVXYbgJeWfiwM/wxksF0fjvcm1iFPBZLMuHXkOFScEz7OYdXxWYu8k3Pe33xJdxLlm6u4ZrqGB5VoW3M8o97fsnTpEiRKpRIafvA7vDRgi4xy/67pUcFJKopm3MgNOLKbIzEW8F+swls/AhK4PYlVhvSRa7F/ZaqioVfgcWdV4+roMP86ldG6TNx8t2Z3KbeQfCIc8Nn1x7o3nLsa0wppNTTcdRQ9dBBufOWyQ1VqoZTu1iRD5FZBy/G0+HmTqBJbAKsTwJagCloBdP4glf8lnRdQBWTK30HD1O2V52WCtSqlBiA6xtlc7somP7ytnYapyh6z7wvM5QBC/7PMnnv5Bm4ENKXjPNOKitSjhj1v4I121Kd2jt2KFgHx/Tm80TJKZrut6VUlFhEJlFdj1cv89Tqr8zAgEnpPI9Q7I8S+q+uvG6sD6yxZ1RJW0wrngE0/xVYys7VtYhqwLUwdsO458OvIkNTjmyF7zQ4RXSWw6vN/aXGiGVNX8=
hf.co ssh-mldsa44-ed25519 AAAAE3NzaC1tbGRzYTQ0LWVkMjU1MTkAAAVA2xOEEJMkk3/0wcFK3gTd3iooLR0i7zDam1mFGOnf+s9/SN92OJHEpaEdYG5htXhZrI6A9eogJKDjd/7VmASuSPhZaDSdr+doXHn3/26STRgzn71AFtRfWNhZdlhfFuH+8ZXgpjG4WJro2NHmDZGIXG03IFT+NPVLUJcEiCsgp+wBOf2IifSMZ9LhtSAdYHhIfb3vGfUcjh8fvJrB1I3rojW/N+yYKitwd3rvn5EpkzXK2ANPb4QO99kBRnwR6+W9WGEYWxyhyorGq3BIs4OO1q1fR0hhOaSPlDaluI+wADhBZiHx15R2Pc52Tkvwa5ViXn4Q2hZJmdr6l42JRNE3YC3Ww7rGzyjfBzMddBNNha0KvOIb9lnN3KLDwJWDMAklP8BA8yU9o97VuLJusCm6KknGx9LgHvD0C6yUCMb+IfJLbvvVnLn1ZE96M01gfk85x1FRlc/C97wWK/yx/cKxBaehvKVz93o02nlG5/IXd3FY8xcOtX6eJm/OQEA0VidJZ29eVOdEWuLqcS8oo083PdRCh9QfPwat68qLaA+lVxKu2ycr5GzLXaHgvN+/WUVhwhbXQlSHHl2oAEJcX/FCsGmeyr0Cj8XoNK1wu64mFFPPsbUQXJ3Ave1EJUu/PXXHdosOF/XVVgeIzgxnERYP6CNt/BAfc94+aDPRb6CnpWghUfndmR3gxPiYgeVfVGTlYctyhd1dRRaEMMEEx6O+LxjERat8k2VbU+Msm6W5jvwBVUbXkqiygXMMiEb0myzKxi+8so+Dfg7RYIJPksT6BCtA7ySUPU27ujs2UYNnJxNHaHFwBfgn2C+mmZNGRjVm58hxbZdx/zYiwCq+a6fxx2Emx+nTyC8BPZlcn2GAj9mYfrECdXykqSxVp1hgp4vP49shLCi5kuFmI69TmamTIZaBfl54+7qAzy+udl3y+f7X+rYv8IWjX/HE3V4rnsvDH/gf5oYW6Tu/g8Qspv6OIGvAyh2NM6LZaY7bEyBC6TUu0PqUCC9mrB6qry6ukIMKW4S4Tf5FJQiAmnhb82h22q4mgW7pKL2q2jscWFcQQeE4ZMnde1LOLmqrjvSmvfJovmXL9DLe1717ORZIE1E6Wf5Jf6XdUPscDGIKi/CCW5CoAU2AMRmxsqrF4YJK4Rr9N2UYBqloD03alH0JosfkfvQY4teHxEoboCftW56bf0wkjRdEEePHa0qxKRukzkoLX/z6qTPXkMf+fuNspbMezrY4hFJpw/j0YBmBIkTqnWeAfhA/vVxNbgzBTHTcVOodNCEzMfRjqyS0oDeUImVpHhxIrHNV46mWIJEKN98ptL+t2ayXysvyFXJTAUckaPdNbdwuCwpozeWSIJvXYrpxRQY492gqfye6bhClH8DxJHAOHSekYSzWoYMPbKIwUUV1pqQMxNnDK/YrlToA4rfJyaWDmYh7S6eNj/WOFHXnE1r4brITkEvbmu4lMvnH0mu2KFMFn0w+FsHfeSJLe8OBp+er/cYBK2ypO/Qx4oi6tyYmP1e+htFmnKCg/k4hZZDl7CYyUacIkgNkIvj99PzMvQo0ZssicQu+qE/yCuGeP2y/6FkbUkCBh6uQs3Q2JMosZyFbpqMrrkjnxRRQRS1k3oJ2L7RcKfHscpMhp9ySeGuavGE5PpCjbboeWwKFmxsQzRhXBM1RM5LDvHUhqFLFR+9eb1zgmZAifWRnHisq72SQRMGacMmurq+kDxb519EdYpLNSg/3eMw9xwzkMxb40QTCSoehhuJ3QoJSTsnuv3efLQC6CNDxNUGXMQnaKCBH
ssh.hf.space ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGwmvPbK2/kpwJIkTklkPRVbyNVLYQ9xaWkzft8Ev2/F
ssh.hf.space ssh-mldsa44-ed25519 AAAAE3NzaC1tbGRzYTQ0LWVkMjU1MTkAAAVAFYfm8ne/BEMWOVWONvAFyXhkz0YQwVAHQLhssjY7719+uonuofO2bnnsED6O/F/45c0b5UmLcRpKL/5Vh6aLnfXlZz3hdkRnSrEqqzqn/RP/GK+r5FC3DHuK8Yln2bmYpfmLL1TjtrF1kkvO+Zr3opNUMO+tjvPbkuZVQDlJVrYTZb5I7Ctg5RzEMK69et8BJmf/p5Fo5IPJohoqmzjVpq1EtnR9X9fR2ZzdODphNS255Ioat1sSdLiTOw0SVzAbIEPduHCJhmHCgBBdU9Oh9I6qIOUFOJuRf7h4CLCRor3kK+a+NzsD1XpZ3m71G7Mtjh8XmDVGiUnQNTHNkZ25D0WiUk5i8ca/Hgo36VUcSMyXy/9bcumeQjmuyX8/1fgwOCqrd0SYOc3JBPDDvUSWScQA/Bh+tb0NJ6isPQf/MBJyIK6JBfGr64lIhlRFoYQ0qpZ+n1IuYaMkCOY7u1CaUmr/6BR38n9aQiENSWoS9B5JTuHHAQ7tDFN8+n3d1N+MwS8OaHbbSuSTEi19f6ktpea+DNj3gvmSIpMMyFfx+VPxOBJrxZKtwQamUV+6HaV5s0uoUPkcI4jJ/Qwhf5XfHIRNFtsVs5XJnHeKE/VSHjA1sLorvbKB0gaK0bduccagRgsEGbMuwOF+AP4wmaZMpb8dqOlBlVYGYgYlr/RzQitJfa2BQmLKiO8A/1djsrq+p09/sVHJzICw0pTPekzPvo2L4Lu54UlhjZ02nXUIeFZfzQ3GdcTD0GgrLcTMztYWuEju1/hX5xrYuUMIjiJnYe2Zwf8Nnr0OhvzdrS5pfpJ8rnEutG1/DwrLc46cb8dgNXVfi7K9sTP0+Z7mO6L6gcFSeMF66Ume/9WAie2zM54m+k1L/vRzo1jJ+8DwreBrAoS8bELZkZM3fznVQ5u9jTLvdtK3eROmlCG2Z0SffyubEoPxzqG7xq+0zoYq4Wg6f5EC7qKPn9fqnY7THZc5Ch4lpjdZAkzWV20yMdWXnkHY5zCDR2rDJLndV3TkM3xM/yofg1MnBjLM+owjR5AcxpuTtoZERTQVQVKpK9bw3cE1z9E/VKJcOQqRahCuJZ3qqMP9UepFpHnOmfBqLi2/YMKQ0mxZADR0bvP6KtbV01/XSDEDlM+cXmfH3/Mco5OoyB7LVFmAdEtPmOFdRK9O2au1BS4canSqUXySHMCX16DI76BDt4J8hMXgWIvd98zEjGdnhzKVDc1H67VYgUeLI8rzJh87uUnv3gyGEDhcEoBjRf4Ps+G44M5EMusEAlA6v3c5a9gLNzcfaugWBB/g6WRwD/TV9xst8As5mOWn+/mcgflNARTVN+Q+439apdy3wuzWvcQPiv1jtWfYKOTAcNgVkYdP0Q/nsmS+ANHMCsXUFZaD48aYMjx8neiq+X2TiDoUMuy40PBbdHvhBX3dhjwPiaUcGboT33c+/LUrYZTNILPF06aXUdqNP5jBNnWx6ozNO/KWriUQHrlUAjsj1pfcIJUbIr/ZbYctewxx4e0+BEnv2rvO66IZ0b+eI+51BT3VDiOwuBioUl601Aq+dFaMxmhDesZ9XOZDT0BgXMSHlcJ9nCrBgOXXTlDsf1Nrf+kLUHiov5IvZI8MjIk51xZZwwDs+aA5Cl54WfVNMC1aUZnA8zcI76OFFMfuS1F6r/G+DtpYW33Zi8gf6DXHPPt+yiD9cRJqUgYJ5deeNXEaY1k4frujfB2rOPHmvHnx8YcgiHfGpb5C7mg5ENNoj9LZrfcq4c1IU3OnHoAxZCHCsqy6cTysmy2JY5apx/pU
ssh.hf.jobs ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIDEjB+RXNBeumnwUxWByi8U+MpVKC0CoYPkDhO8HxDZB
ssh.hf.jobs ssh-mldsa44-ed25519 AAAAE3NzaC1tbGRzYTQ0LWVkMjU1MTkAAAVAXZD9Pc3wUos1HIi6v2gKXtnd1Sq24r4qt67YEin0qn8A9lpVJRVOfPBoibmBUcXHYSl0iRF/qS8Xmh/t/knWl5Wwx5Giq+NiskLbLU6+1oHcuUfGWKb70Bwvb8SbDoWRVjswrQ8n4sjdmlIBJwYY8gkgjqxP0VCjkl41+4fBhLDTgv9126/G8Vu9Tsna1xe5cq79td9vnFOGA+sdWkg3WoCC2qhROaxxp928Bf/WQ0YErEVtoTXnUlcdqiUqRQw6vCySH88UYGsMwdLxW9Ll4BbC3W/U72gxoMaEsW+AzB6zXGDKaRZY2m0IetYt0QhqA5VdqNImCGGbrY2j5g6HIm6M0hg9BQwVVdYyKCf8Y41K+vo9piW4rySO1bc0rzGTYkLOxG661cx+oT1ppSpxe8uSFWjXP9E6A9ZAgy5Gu0F7EQ3WIkIxXANUlVo5nkLDo5gLYvkFQr+OSbH9CFRfL2CUnQDX55FkqknHS39mTAKhtsJDHKqLPDKfX1Q48u+e8ftbOUlcWuHJrOzAG4c0QETkRuRLt/u7K6MQiGVPiIGG7nM5ljLOCf5tQ7C+owNlrn6D5jFIza89eC13u6PO4uQqCC0qdZVqr/N5lcIOw3XtaMyNCLzlpwtqQ6svv3WSojnqU+6vQhfgtUTYyKEdu9zTNDcnQpLpM2Z7K97hbr2QeibLQnokkgpQovM+FEdNgxfHSiAhbQpc5Ns2Omc0EgrXACNlnVt6HiDEAphjvo2Edx5FY5DP2Ng47MPIO1R+PTsfEP3+fIe8MxlGI28GlAU11OZpmgaGwdN53rwDF9IXmCORykFanU3RfLoffsWFu+Tt2f6daHbjsLbQddbS1Z0Y7Wl1Xhh9l4X985K3ceyba7KskDA4+aZG0I4TBszoQN8Kzq6RROPu1My9KY8VKQSXm1gs6OJ70eALm4+mwzhnvYLK8pxcJ7FTZrQNJ8jqB2sSIBJibJ/380yVY5dCft501HuTIc1/7gtXKylRyVCl6AWODfkIkA4xvQ07Sv16oF/wCu69N+iIfJOTQGQ7EWKRAKWbbQpcYpFm5Exa+Etf6z8DKfrzS95YfqkZzxV2mQIAVBF1EnRi7KlsAoISpWinqaadegaA5ZGDaUoCHGLUkVsBaIQrZu0tGGTO4oOqO1TDn0BDxSWTyKTYsMnpPLfBxL3V8OPkHoTo+EPdsaJOq6mVspZ8eaFjGVMULGz2CC8LR1ofRvd8Rkazb4WMgeemX477yQ/od+b8IjhkbfafOLqocoaJGQJg40c8G3lhO0uLwTa/vOZnR76uBoMKKjo/urladKiQljYzvjJ6Xynbl4IPbzXbB/j9X3n7n3tMjTpRPmPxftJqY76uQVtQ9kDgYuNF7NEkylOq/X9JKrUc4C/m8RgqzSIdeGVenbObHG6cCID/liOs9rTeaGlWc3iTE467/Qj+2A0jyByg8lUhpuvt0Li51o5MiV45mA/uwYQt6X4U6sDxdyLHrpsTgxDYMY9Ef05oieXlkFFcaFMJsRlDAA16BLMCfjA/vg9uw2zfYDYgOffLoo7ekssL6wCLZAPkjCjyLnTApsiQ8pErgCI2Sqi/IwV0Vsz0ZFgROHIrrhTPfk9cD2fBb/iT5EfA8yQ9sTY5GvJsUMuW3zK81apEnHcRjmZgvSCLtfX2wTbYudjkR1zjFCCqm2Cbd674/lV5FuvKzjSeSLtLIr/UF1f5n9WpkgO5fVZKdIl9gZGl/ZBXGDCQsU6mWuwinsyEp62uOGrXblICfC3yXrjOBQztZ4IUtLyp1ZC7jmWd
```


`hf.co` 줄의 `ssh-rsa`은 SHA-1 서명 알고리즘이 아니라 공개 키의 유형입니다.

> 클라이언트가 지원하는 경우에만 `ssh-mldsa44-ed25519` 줄을 추가하세요. `ssh -Q key | grep -x ssh-mldsa44-ed25519`은 OpenSSH 10.6 이상에서 유형을 출력합니다. 이전 클라이언트도 파일에 이 줄이 있으면 연결할 수 있지만, `ssh-keygen -R` 및 `ssh-keygen -H`는 모든 호스트에 대해 파일 전체를 거부하고 변경하지 않은 상태로 둡니다. 이미 이런 일이 발생했다면 `known_hosts` 파일에서 `ssh-mldsa44-ed25519` 줄을 제거하세요.

## 포스트 퀀텀 SSH를 사용하는 이유와 지금인 이유 {#section-5}

최근까지 포스트 퀀텀 암호화(일부에서는 [포스트 AI 암호화라고도 부릅니다](https://x.com/julien_c/status/2128449062991221201))의 필요성은 미래에 관한 것이었습니다. 충분히 강력한 양자 컴퓨터가 언젠가 SSH가 의존하는 타원 곡선을 깨뜨릴 수 있으며, 오늘 기록한 트래픽이 그때 복호화될 수 있다는 것입니다("지금 저장하고 나중에 복호화"). 대부분의 추정에서는 그러한 컴퓨터가 2030년대에 등장할 것으로 예상합니다.

이제는 이러한 일정만이 전환해야 하는 유일한 이유가 아닙니다. 12월 5일, Anthropic과 OpenAI는 연구자들이 오늘날 인터넷에서 사용하는 일부 암호화의 취약점을 발견했으며, NIST의 포스트 퀀텀 표준은 "동일한 취약점을 공유하지 않는 서로 다른 수학적 원리에 의존한다"고 [발표했습니다](https://www.anthropic.com/news/joint-statement-cryptography). 두 회사 모두 자체적인 마이그레이션 일정을 2027년 상반기로 앞당기고 있습니다.

SSH의 경우 이는 두 가지를 의미합니다.

- **키 교환이 트래픽을 보호합니다.** `mlkem768x25519-sha256`은 ML-KEM-768(NIST FIPS 203)과 X25519를 결합합니다. 둘 중 하나라도 안전한 한 연결은 안전하게 유지되므로, 현재 사용하는 방식보다 절대 약하지 않습니다. OpenSSH 10.0부터 기본값이며, OpenSSH 10.1 이상은 연결에서 이를 사용하지 않을 때 경고합니다.
- **서명이 양 끝에 있는 상대방의 신원을 증명합니다.** `ssh-mldsa44-ed25519`은 ML-DSA-44(NIST FIPS 204)와 Ed25519를 결합하며, 두 부분이 모두 검증되는 경우에만 서명이 유효합니다. OpenSSH 10.6부터 지원합니다.

`hf.co`, `ssh.hf.space`, `ssh.hf.jobs`의 모든 호스트 키를 포스트 퀀텀 키를 포함해 한 번에 교체하므로, `known_hosts`을 한 번만 업데이트하면 됩니다.

## 키 교환 확인 {#section-6}

```sh
ssh -v -S none -T git@hf.co 2>&1 | grep "kex: algorithm"
```


`kex: algorithm: mlkem768x25519-sha256`이 표시되어야 합니다. `-S none` 옵션은 `ControlMaster`로 기존 연결을 재사용하는 경우에도 새 연결을 강제합니다.

## 포스트 퀀텀 키 사용해 보기 {#section-7}

OpenSSH 10.6 이상이 필요합니다(`ssh -V`으로 확인). 키를 생성하세요.

```sh
ssh-keygen -t mldsa44-ed25519 -C "your_email@example.com"
```


`~/.ssh/id_mldsa44_ed25519.pub`의 내용을 [SSH 키 설정](https://huggingface.co/settings/keys)에 추가하세요. 그런 다음 이 키만 사용해 테스트합니다.

```sh
ssh -v -S none -o IdentitiesOnly=yes -i ~/.ssh/id_mldsa44_ed25519 -T git@hf.co
```


출력에 이 키의 경로가 포함된 `Server accepts key:` 줄이 있고, 인사말에 사용자 이름이 표시되는지 확인하세요. 동일한 키가 `ssh.hf.space` 및 `ssh.hf.jobs`에서도 작동합니다.

## FAQ {#section-8}

**새 SSH 키를 생성해야 하나요?**
아니요. 이번 교체는 서버의 키에만 해당합니다. 여전히 DSA를 사용하는 경우에만 새 키가 필요합니다.

**포스트 퀀텀 키를 반드시 사용해야 하나요?**
아니요. 선택 사항입니다. 사용하는 키 유형과 관계없이 클라이언트가 포스트 퀀텀 키 교환을 협상하는 즉시 트래픽 기록 공격으로부터 보호됩니다.

**"REMOTE HOST IDENTIFICATION HAS CHANGED"가 표시됩니다. 공격인가요?**
12월 9일 09:00 UTC 전이라면 공격으로 간주하세요. 연결하지 마세요. 그 이후라면 위에 설명된 대로 새 키를 설치하세요. 지문이 일치하지 않으면 security@huggingface.co로 문의하세요.

**HTTPS 또는 토큰에도 영향을 주나요?**
아니요. SSH만 영향을 받습니다.

## 커뮤니티를 위해 {#section-9}

이 게시물과 일치하지 않는 지문이 보이면 security@huggingface.co로 문의하세요. 설정 관련 질문은 [포럼](https://discuss.huggingface.co/)에서 스레드를 열어 주세요. Hugging Face Hub를 안전하게 유지하는 데 도움을 주셔서 감사합니다!
