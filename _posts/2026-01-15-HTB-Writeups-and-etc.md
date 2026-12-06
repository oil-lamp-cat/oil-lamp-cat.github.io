---
title: "[HTB, RTB, Pwn.college, Bandit] Writeups 모음"
date: 2026-05-10 14:28:00 +09:00
categories: [Security & Hacking, HTB]
tags: [Hack The Box, Raccoon The Box, hacking, Linux, Windows, Bandit, pwn.college]
pin: true
---

> 아직 정리중

## 그동안 공부하며 푼 Writeup 모음

생각해보니까 블로그 정리할 때에 문제별로 하나씩 홈페이지에 보이는 것 보다 이렇게 한번에 Writeup을 만들어 정리하는 것이 더 좋겠다고 생각해 만든다.

> 존재하는 writeup들

- Hack The Box (HTB)
- Raccoon THe Box (RTB)
- Pwn.college
- Bandit (by. OverTheWire)

## Hack The Box

|       문제명 (Name)       |      난이도 (Difficulty)      |       OS       |   활성 상태    |                                                      바로가기                                                      |
| :-----------------------: | :---------------------------: | :------------: | :------------: | :----------------------------------------------------------------------------------------------------------------: |
| **Starting Point Tier 0** |           Very Easy           | Linux, Windows |      Free      |                 [Link](https://oil-lamp-cat.github.io/posts/HTB-StartingPoint-Tier-0-Foundations/)                 |
| **Starting Point Tier 1** |           Very Easy           | Linux, Windows |      Free      |          [Link](https://oil-lamp-cat.github.io/posts/HTB-StartingPoint-Tier-1-Fundamental_Exploitation/)           |
| **Starting Point Tier 2** |         Very Easy(?)          | Linux, Windows |      Free      | [Link](https://oil-lamp-cat.github.io/posts/HTB-StartingPoint-Tier-2-multi-step_attacks_and_privilege_escalation/) |
|          **Cap**          |             Easy              |     Linux      | Retired / Free |                      [Link](https://oil-lamp-cat.github.io/posts/SaturnX-Operators_HTB_CAP/)                       |
|        **Editor**         |             Easy              |     Linux      | Retired / VIP  |                     [Link](https://oil-lamp-cat.github.io/posts/SaturnX-Operators_HTB_Editor/)                     |
|        **Fluffy**         |             Easy              |    Windows     | Retired / VIP  |                     [Link](https://oil-lamp-cat.github.io/posts/SaturnX-Operators_HTB_Fluffy/)                     |
|      **TombWatcher**      |            Medium             |    Windows     | Retired / VIP  |                  [Link](https://oil-lamp-cat.github.io/posts/SaturnX-Operators_HTB_-TombWatcher/)                  |
|       **Outbound**        |             Easy              |     Linux      | Retired / VIP  |                    [Link](https://oil-lamp-cat.github.io/posts/SatrunX-Operators_HTB_Outbound/)                    |
|       **Conversor**       |             Easy              |     Linux      | Active / Free  |                   [Link](https://oil-lamp-cat.github.io/posts/SatrunX-Operators_HTB_Conversor/)                    |
|     **MonitorsFour**      |             Easy              |    Windows     | Active / Free  |                  [Link](https://oil-lamp-cat.github.io/posts/SatrunX-Operators_HTB_MonitorsFour/)                  |
|       **Previous**        |            Medium             |     Linux      | Active / Free  |                    [Link](https://oil-lamp-cat.github.io/posts/SaturnX-Operators_HTB_Previous/)                    |
|        **Browsed**        |            Medium             |     Linux      | Active / Free  |                             [Link](https://oil-lamp-cat.github.io/posts/HTB-Browsed/)                              |
|         **Facts**         |             Easy              |     Linux      | Active / Free  |                              [Link](https://oil-lamp-cat.github.io/posts/HTB-Facts/)                               |
|       **Principal**       |            Medium             |     Linux      |    Retired     |                            [Link](https://oil-lamp-cat.github.io/posts/HTB-Principal/)                             |
|        **Kobold**         |             Easy              |     Linux      |     Active     |                              [Link](https://oil-lamp-cat.github.io/posts/HTB-Kobold/)                              |
|       **Garfield**        |             Hard              |    Windows     |     Active     |                             [Link](https://oil-lamp-cat.github.io/posts/HTB-Garfield/)                             |
|        **Logging**        |            Medium             |    Windows     |     Active     |                             [Link](https://oil-lamp-cat.github.io/posts/HTB-logging/)                              |
|      **Interpreter**      |            Medium             |     Linux      |     Active     |                           [Link](https://oil-lamp-cat.github.io/posts/HTB-Interpreter/)                            |
|       **Smarthire**       |            Medium             |     Linux      |     Active     |                            [Link](https://oil-lamp-cat.github.io/posts/HTB-SmartHire/)                             |
|       **Connected**       |             Easy              |     Linux      |     Active     |                            [Link](https://oil-lamp-cat.github.io/posts/HTB-Connected/)                             |
|        **Nimbus**         |             Hard              |     Linux      |     Active     |                            [Link](https://oil-lamp-cat.github.io/posts/HTB-Nimbus-NSH/)                            |
|        **Enigma**         |             Easy              |     Linux      |     Active     |                            [Link](https://oil-lamp-cat.github.io/posts/HTB-Enigma-NSH/)                            |
|         **Orion**         |             Easy              |     Linux      |  Retired/free  |                            [Link](https://oil-lamp-cat.github.io/posts/HTB-Orion-NSH/)                             |
|        **Cohort**         |             Easy              |     Linux      |     Active     |                            [Link](https://oil-lamp-cat.github.io/posts/HTB-Cohort-NSH/)                            |
|       **Paperwork**       |         Easy(medium)          |     Linux      |     Active     |                          [Link](https://oil-lamp-cat.github.io/posts/HTB-Paperwork-NSH/)                           |
|        **Reactor**        |             Easy              |     Linux      |     Active     |                           [Link](https://oil-lamp-cat.github.io/posts/HTB-Reactor-NSH/)                            |
|         **Nexus**         | Easy(권한 상승은 Hard로 할래) |     Linux      |    retired     |                            [Link](https://oil-lamp-cat.github.io/posts/HTB-Nexus-NSH/)                             |
|         **Touch**         |             Easy              |    Windows     |     Active     |                            [Link](https://oil-lamp-cat.github.io/posts/HTB-Touch-NSH/)                             |
|      **DoubleTake**       |             Easy              |     Linux      |  Retired/free  |                          [Link](https://oil-lamp-cat.github.io/posts/HTB-DoubleTake-NSH/)                          |


2026-10-25-
## PG Play (offsec)

|  문제명 (Name)  | 난이도 (Difficulty) |  OS   | 활성 상태 |                             바로가기                              |
| :-------------: | :-----------------: | :---: | :-------: | :---------------------------------------------------------------: |
| **ColdBoxEasy** |     Fundamental     | Linux |   free    | [Link](https://oil-lamp-cat.github.io/posts/PG-Play-ColdBoxEasy/) |
|  **Amaterasu**  |     Fundamental     | Linux |   free    |  [Link](https://oil-lamp-cat.github.io/posts/PG-Play-Amaterasu/)  |
|   **Blogger**   |     Fundamental     | Linux |   free    |   [Link](https://oil-lamp-cat.github.io/posts/PG-Play-Blogger/)   |

## Raccoon The Box

|                     문제명 (Name)                      |   분야 (Category)   | 난이도  | 핵심 내용 |                                   바로가기                                   |
| :----------------------------------------------------: | :-----------------: | :-----: | :-------: | :--------------------------------------------------------------------------: |
| **CEO 사칭 내부 피싱 사건 - 공격자 인프라를 추적하라** | Threat Intelligence | Medium? |  정리중   | [Link](https://oil-lamp-cat.github.io/posts/RedRaccoon_Threat_Intelligence/) |
|                  **Raccoon Hospital**                  |        Linux        |  Easy   |  정리중   |      [Link](https://oil-lamp-cat.github.io/posts/RTB_Raccoon_Hospital/)      |

## Pwn.College

|             문제명 (Name)              | 분야 (Category) |  난이도   |                                      링크                                      |
| :------------------------------------: | :-------------: | :-------: | :----------------------------------------------------------------------------: |
| **0. Using the Dojo Getting Started.** |      Linux      | Very Easy |  [Link](https://oil-lamp-cat.github.io/posts/pwn-college-0-getting-started/)   |
|       **1-1. Linux Luminarium.**       |      Linux      | Very Easy | [Link](https://oil-lamp-cat.github.io/posts/pwn-college-1-1-Linux-Luminarium/) |
|       **1-2. Linux Luminarium.**       |      Linux      | Very Easy | [Link](https://oil-lamp-cat.github.io/posts/pwn-college-1-2-Linux-Luminarium/) |

## Bandit (by. OverTheWire)

|  문제명 (Name)  | 분야 (Category) |  난이도   |                             링크                              |
| :-------------: | :-------------: | :-------: | :-----------------------------------------------------------: |
| **Bandit Full** |      Linux      | Very Easy | [Link](https://oil-lamp-cat.github.io/posts/war-game-bandit/) |