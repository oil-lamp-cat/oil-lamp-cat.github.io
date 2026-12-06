---
title: "[HTB] DoubleTake (Easy_Linux)"
date: 2026-12-06 14:23:00 +09:00
categories: [Security & Hacking, HTB]
tags: [Hack The Box, hacking, RedLabs, Linux]
pin: true
---

![DoubleTake](https://github.com/user-attachments/assets/8a996e07-eaaf-415a-9ee7-6f72d44516cd#.png)

## 1. 시작에 앞서

OSCP+를 공부하다가 오랜만에 PGP가 아닌 HTB 문제에 다시 도전을 해볼까 싶어 덤벼본 문제였다.

전에 도전했던 hard 문제는 풀었냐고 물으면.. 놉... 고것은 못 풀었고 대신 이번 거를 가져왔다.

## 공격 체인 요약

- CVE-2026-123158_SSHole 를 이용한 OpenSSH 침투
- 후 내부 탐색으로 계정 정보 획득
- Zentara 웹 
- → alpine 컨테이너 쉘
- → [컨테이너 자각: .dockerenv/Alpine]
- → Firefox logins.json(base64) → bob 크레덴셜
- → SSH 재사용 (또 컨테이너) = USER
- → Zentara deploy = Docker archive 임의 root 쓰기
- → 악성 /usr/bin/xz 심기 + .tar.xz 트리거 (CVE-2026-41567)
- → C 바이너리 chroot(/proc/1/root)로 컨테이너 탈출 = 호스트 ROOT

그니까 쉽게 말하면

OSCP+ 공부 중에 배우지 않은 내용의 머신을 또 건들여버린 셈...

<img width="330" height="331" alt="image" src="https://github.com/user-attachments/assets/7ca20eab-3399-4bae-a679-e58cec859f2c" />

뭐 어쩌겠는가, 이미 도전 하기로 마음 먹은 것을...

## 2. 초기 침투 : 정찰 및 정보 수집 (Reconnaissance & Enumeration) 

그렇게 시작되어버린 문제

### 2-1. 포트 스캐닝

![기본](https://github.com/user-attachments/assets/3461d4be-ed84-4c2b-b640-3fb5ffa38d3d#.png)

기본은 역시 혹시 모를 모든 포트를 확인하면서, 트레픽은 많이 발생시키지 않는 방법으로

그렇게 발견한 포트는 단 두개

![그리고](https://github.com/user-attachments/assets/f0cea0ce-02ad-4977-bcbe-7707aa7f65db#.png)

이후 상세 스캔을 진행 했을 때 확인 결과 `ssh`와 `http`가 있는데 뭔가 버전이 낮아 보이는 openssh와 비밀번호가 걸려있는건지 `Basic realm=Zentara`라는 정보 까지는 확인할 수 있었지만 그 이상을 볼 수 없었던 nginx가 발견 되었다.

### 2-2. HTTP 서비스 탐색

![일단](https://github.com/user-attachments/assets/43c89e0e-d6f2-458c-8751-0896930ef1c4#.png)

일단은 있다고 하니까, 확인을 하러 갔는데 역시나 반겨주는 비밀번호

혹시 싶어 admin이나 가능한 적어도 내가 생각한 경우의 수를 다 넣어보긴 했지만 들어갈 수 없었다.

그럼... 남은건 버전?

### 2-3. 버전 탐색

![찾았나](https://github.com/user-attachments/assets/7f7dd097-1e08-4ca2-8b5e-4cb060fce5de#.png)

검색을 시작 하자마자 곧바로 `OpenSSH`의 버전 취약한 부분이 있다는 것을 확인할 수 있었다.

게다가 이름이 `sshhole`이라고 하는 취약점이 있다고 하는데...

![예](https://github.com/user-attachments/assets/4bcc3688-26cb-4d39-8647-c15e76cd7df3#.png)

예? 뭔가 조건이 좀 까다로워 보였다. 그래서 일단은 이건 미뤄두고, 

![http](https://github.com/user-attachments/assets/61b21357-d73a-4b4d-909d-9d7bdfaf1de4#.png)

http 버전을 따라 검색을 해보니? 

이번엔 RCE 관련 내용이나 등등이 나왔는데 HTTP/2 가 활성화 되어 있어야 하는 등 이번에도 조금 조건이 있어 보였다.

## 3. 초기 침투 (Initial Foothold / Exploitation)

![일단은](https://github.com/user-attachments/assets/38d3c834-044a-4926-986f-822ab5b92470#.png)

일단은 그래도 github에 이모저모 이 취약점에 대해 나오는 것들이 많으니까 그것 들 중 하나를 써보기로 했다. 

일단은 조건이 맞을지는 모르겠다만 sshhole을 이용하기로 했다.

![다운](https://github.com/user-attachments/assets/95a82ed8-2b03-46e4-8114-6fccf1483aaf#.png)

다운받고, 준비하고, 사용법을 익혔다.

그리고 호오오옥시나 있을 위험한 부분도 한번 점검 해주고

![실행](https://github.com/user-attachments/assets/4f196c2f-8d17-4950-a765-5afee09f7213#.png)

코드를 실행하고

![rev](https://github.com/user-attachments/assets/ccf70e33-c3d7-4cf8-acf6-9ff0293164cd#.png)

reversshell을 받았다!

근데 어래? alpine??

분명히 nginx가 ubuntu라고 했었는데? 머지? nmap 자동화 툴의 실수인걸까?

![그리고](https://github.com/user-attachments/assets/14492f55-4409-46f6-8d7f-1ff0e531ba05#.png)

그리고 이모저모 확인을 해보기 위해 좀 찾아다녔는데 참... 이게 쉘이 마음에 안 들더라.

어덯게 해도 이 이상한 쉘에서 벗어날 수 없고, 심지어는 오류 결과도 돌아오지 않았다.

이건 어떻게 해결할 수 있는지 아직도 모르겠다.

![tty](https://github.com/user-attachments/assets/a3a9244c-84ff-4e93-a493-29a5cc7d85f9#.png)

tty 쉘을 안정화 시키려고 시도를 안 했느냐? 하면 그건 아니다, 이모저모 많은 방법을 써봤으니까 그러나 일단 이번엔 실패했다.

뭐 어쩌겠는가, 이 상태로 일단 둘러 봐야지.

![아까](https://github.com/user-attachments/assets/a46a636a-c7f0-43b4-8028-ca232a827fb3#.png)

뭔가 의심되는 것이 있어 OS를 한번 찍어보았다.

`cat /etc/os-release`로 확인해본 결과 확실히 우리가 스캔되었던 ubuntu와는 달리 `Alpine Linux`라는 리눅스에 들어와 있었다.

게다가 ENV로 확인해보았을 때 `SSH_CONNECTION ... 172.17.0.2`라고 되어있지 않았던가? 

DOCKER 브리지 IP인게 아닐까? 하는 생각이 들기 시작했다.

![그래서](https://github.com/user-attachments/assets/04171749-e97c-4e39-9c15-9b6fbc678c94#.png)

그래서 `ls -la / |grep -i docker`로 혹시 도커 관련 파일이 있을까? 찾아보니 이게 왠걸, `.dockerenv`가 있는게 아니겠는가

이 때 알았다. "아 이거 도커 탈출이냐..." 하고....

### 3-1. 도커에서 뭘 할 수 있는데?

그래서 여기서 또 뭘 할 수 있을까 컨테이너에서 enum을 시작했다.

곧바로 당장 linpeas를 돌리고 싶긴 했지만 쉘이 이 상황인지라 결과가 제대로 뜰지도 확신이 들지 않았다.

그렇기에 수동으로 하나씩 찾아보기로 했다.

![일단](https://github.com/user-attachments/assets/574d45ef-83d5-4d7e-8331-6a7c5ec9b0c5#.png)

`ls -la /var/run/docker.sock /run/docker.sock 2>/dev/null`

일단 컨테이너 권한을 확인해보니 `CapEff=0`이라서 권한이 없다. 가장 쉽게 탈출 하는건 글렀고

![그런데](https://github.com/user-attachments/assets/774ab78a-2681-437d-9520-245bbad45014#.png)

그런데 `df -h 2>/dev/null`을 해보니? 어래? `/home/bob/user.txt`가 보인다???????????

![그런데 말입니다](https://github.com/user-attachments/assets/a1fc4f86-4f18-46dd-9831-f9ba186a6c52#.png)

그런데 말입니다.

아니 이게 alpine이 아니라 bob꺼네..?

아놔

![그래서](https://github.com/user-attachments/assets/9c174591-0ca1-4022-82a7-475ce922b584#.png)

그래서 생각해보니 내가 지금 있는 폴더를 살펴보지 않은 듯 해 살펴보기로 했다.

그 결과 `.mozilla`라는 폴더를 발견했고,

좀 더 쭉쭉 들어가보았는데

![오잉](https://github.com/user-attachments/assets/2df86bd5-1f45-4ae3-be87-a4cf70c8dfce#.png)

오잉? 여기 firfox 계정? 이랄까, `login.json`을 발견할 수 있었고, 이모저모 다 열어보곤 했었는데 여기서 계정 정보를 찾아낼 수 있었던거 아니겠는가?!!

물론 encryptedPassword로 되어있긴 했지만 `ZQ==`???? 오 이거 누가봐도 base64죠?

게다가 여기서 `encType:0`이라는 뜻이 **NSS 암호화 안함**으로 base64 그대로 들어가 있다는 뜻이었기에 바로 풀 수 있었다.

![바로](https://github.com/user-attachments/assets/84a9f556-977f-4ef3-8123-f9f5889d6339#.png)

바~로 딸깍으로 `bob/CorrectHorseBatteryStaple`을 찾아낼 수 있었다.

게다가 보아하니 이거 비번이 `xkcd password`아니던가? KeePassXC에서도 요거 쓰던데

![그리고](https://github.com/user-attachments/assets/0d5a536b-aea2-4217-b123-12bfb05a9b5b#.png)

그리고 그 계정 정보를 토대로 열려있던 ssh에 로그인을 하면?

이제야! user.txt를 얻어낼 수 있었다!!!

![짜잔](https://github.com/user-attachments/assets/ae6a7b2c-3f2b-418f-87a3-8614f443ca60#.png)

짜잔!

![그런데](https://github.com/user-attachments/assets/766b6db7-f78f-4c32-bfc8-4932c25b6dd1#.png)

그런데 저거 쉘에 오류가 안 보이면 어케 하나? 라고 했을 때 클로드에게 물어보니 이렇게 답해주긴 하더라

근디 안되던디..?

## 4. 권한 상승 (Privilege Escalation) 

![뭐](https://github.com/user-attachments/assets/24397990-dad3-4f07-a23b-d5ac3a7f9e86#.png)

일단은 그래도 얻어냈으니 좀 더 살펴보러 돌아다녔고, 당연히도 여전히 도커 안이였다.

![뭔가](https://github.com/user-attachments/assets/c2c603dd-abd5-4dc0-ba96-8dfd820cecd5#.png)

뭔가 막 여기서 찾아볼게 있나 싶어 돌아다녔지만

![막](https://github.com/user-attachments/assets/a8b4cfbb-716e-4b8e-86ed-979242fa42a3#.png)

솔직히 딱히 도커 탈출 거리는 찾아내지 못했다. 이미 난 bob인걸...?

![대신](https://github.com/user-attachments/assets/95e6d382-fe47-4717-87c5-d69271299a49#.png)

대신 HTTP에 접속을 할 수 있었다!!!

![게다가](https://github.com/user-attachments/assets/4b26e639-d3b5-4688-8309-82a8fc044608#.png)

게다가 그 안에선 bob이 LLM과 이야기를 나눈 내용들이 있었는데

LLM의 API를 추출 할 수 있었던것도 문제였지만 그 내용에서 취약점이 있었고, 다 패치했고, 파일 경로가 뭐고 어떻게 되고 하는 이모저모 이야기를 읽을 수도 있었다.

![여기서](https://github.com/user-attachments/assets/562ff1ed-2bc4-431c-8b92-678aa0e2ef6e#.png)

이제 다른 페이지들을 살펴보는데 도커 버전 까지 얻어낼 수 있었고

![api](https://github.com/user-attachments/assets/d7346830-27bd-4e28-ad4a-a8d2e4496515#.png)

api 정보라던지

![업로드](https://github.com/user-attachments/assets/dec0aebb-8676-4bd3-a487-051dbe4755f2#.png)

업로드 할 수 있는 구석을 찾기도 했고 - 이거 보고 이거다! 싶긴 했지만 좀 더 둘러보면

![api에 대한](https://github.com/user-attachments/assets/640a8a80-8898-4ac8-aafd-fa5186727722#.png)

api에 대한 내용들도 찾아볼 수 있었다.

그럼 이제 이 업로드를 어떻게 해서 쓸 수 있을꼬, 싶어 좀 더 알아보니

![버전](https://github.com/user-attachments/assets/8ec0a046-6fd7-4ebc-8d97-52df8a5e8c42#.png)

바로 Docker의 버전에 취약점이 있었다!!!

그니까

- API : `PUT /v1/deploy`로 내부적으로 Docker API가 `PUT /containers/<name>/archive`를 하는데
- Deploy 페이지에서는 tar업로드 가 된다? 게다가 xz도 업로드가 된다? 컨테이너 엔진이 서버 사이드로 추출을 한다?

바로 이거다!!!!!!!

deploy가 Docker API로 아카이브를 추출하면 -> 파일을 컨테이너에 쓸 수가 있다~

### 4-1. 도커 탈출하기

![일단은](https://github.com/user-attachments/assets/a06f6220-4adc-4f21-9028-4e1433f83eeb#.png)

일단은 실험을 해보기로 했다. 정말로 되는지 모르니까 말이지.

업로드를 해보고 확인을 하니?

![짜잔](https://github.com/user-attachments/assets/ce8df8c8-6f50-4c79-80ad-b4a8d2df7f7c#.png)

이렇게 업로드를 할 수 있다는 것이 확인되었다.

![게다가](https://github.com/user-attachments/assets/7b283fac-3c14-496b-a8d6-6e1fc9898928#.png)

게다가 이거 취약점에서도 설명을 했듯

`/usr/bin/xz`가 있네? 요거를 그럼 업로드 할 때 덮어씌워버리면?

하는 생각으로 리버스 쉘을 받기로 했다.

![그래서](https://github.com/user-attachments/assets/2a3fffad-76c5-453c-b575-502004ff346e#.png)

그래서 첨엔 bash 쉘 명령어를 심은 파일을 만들어 옮겨 넣고

![이모저모](https://github.com/user-attachments/assets/10f5da63-6e3a-460c-836d-eae10f3d5643#.png)

이것 저것 해봐도 아무것도 되지 않는게 아니겠나?

분명히 취약점을 이용해서 파일도 맞게 리버스 쉘로 보내고, 게다가 트리거(라고 하기엔 그냥 xz인)을 올려서 보내도 안 됬다.

왜징...?

여기서 일단 몇가지 문제가 있었다.

1. bash가 alpine에 없다
2. /dev/tcp는 bash 전용 -> sh엔 없다
3. `nc ... -e sh` -> busybox nc는 `-e` 미지원함
4. 맨 이름인 `nc, python3, setsid` 등이 PATH가 비어있는 환경 상태라 명령 자체를 못찾는 상황이었다

세상에 너무 미니멀해서 실행이 불가능 했다니...

게다가 이게 그냥 쉘로 했어도 안 됬을 것이다.

목표가? 우리는 **컨테이너 탈출** 이였으니까

리버스쉘을 땄다 -> `/bin/sh`가 컨테이너 파일 시스템에서 돌아감 -> `/root`는 컨테이너의 `/root`이지 호스트 것이 아니게 될 터다

-> `cat /root/root.txt`를 해도? 호스트 플레그는 어쩌피 못 딸 것이었다.

그래서 이제 여기서 탈출을 하기 위해선 시스템 콜을 이용할 수 밖에 없었다 - 라고 배울 수 있었다.

![뿌엥](https://github.com/user-attachments/assets/e9eb8bdd-1d33-46b7-badc-41ede54189a2#.png)

다 풀고 지금 이렇게 작성을 하며 더 자세히 알아보니 이런 이유였다고 한다.

> 그러니까 악성 xz가 호스트 PID 네임스페이스에서 돌기 때문에 PID 1 = 호스트 init
>
> -> `/proc/1/root` = 호스트 루트 fs -> 거기로 chroot = 탈출
>
> 게다가 결국 xz가 호스트의 root로 실행되니까? 가능한 이야기였던...

허허.. 어렵다...

![그렇게](https://github.com/user-attachments/assets/24ebb1da-3e21-4582-9662-b442b4d81847#.png)

그럼 이제 다시 필요한 컨테이너 탈출을 위한 C언어를 만들고, 바이너리를 컴파일 해서 다시 업로드를 하면?

![이렇게](https://github.com/user-attachments/assets/ef8efd62-a9c4-44cc-8e62-8fbb7ab4f186#.png)

짜잔! 드디어 루트 권한을 얻어 컨테이너에서 탈출 할 수 있었다!

## 마치며

![DoubleTake FIN](https://github.com/user-attachments/assets/3e439df2-adee-42f9-98a6-d4c68260a518#.png)

이번 문제를 풀면서 확실히 `내가 지금 있는 환경`을 제대로 파악하는게 중요하다는 것을 또 하나 배웠다.

그리고 OSCP에선 도커 탈출 같은 건 안 배웠는데, 결국 사람들이 많이 쓰는 분야에서, 그리고 많이 쓰는 프로그램 쪽으로 현실에선 침투가 일어날 것이고 내가 보려는 `시험`을 위해 문제를 풀어야 하는 거라면 그건 아무래도 OSCP+에 준비된 문제를 푸는 것이 좋겠다는 생각이 들었다.

아직 갈 길이 멀다!

Try harder!!

그리고 Happy Hacking이 될 수 있기를.