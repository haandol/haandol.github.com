---
layout: post
title: "TLA+와 Lean으로 소프트웨어 팩토리 검증하기"
excerpt: Checking event order and credit arithmetic in an agent-driven development loop
author: haandol
email: ldg55d@gmail.com
tags: software-factory formal-verification tla-plus lean model-checking coding-agent
publish: true
published: true
date: 2026-12-11 14:17:10 +0900
lang: ko
translation_key: software-factory-verification-tla-lean
english_url: /en/2026/12/11/software-factory-verification-tla-lean.html
---

## TL;DR

- TLA+로 규칙을 깨뜨리는 사건의 순서를 찾을 수 있다.
- Lean으로 함수가 주어진 조건에서 약속한 결과를 내는지 증명할 수 있다.
- 모델에서 확인한 규칙은 실제 서비스 코드와도 대조해야 한다.

## 시작하며

Anthropic에서 Claude Code를 만든 Boris Cherny는 Claude에게 에이전트 개발 도구인 Claude Agent SDK를 Lean으로 검증해 보라고 했다. 몇 차례 짧게 지시했더니 버그를 고치는 코드 변경 제안(pull request)이 16개 나왔다고 한다. 그중에는 여러 작업이 겹칠 때만 드러나는 오류도 있었다.[^1]

SpaceXSI에서 Grok Bot을 개발하는 Lauren Tan은 팀에서 두 도구를 어떻게 쓰는지 소개했다. 여러 기기와 플랫폼에 알림이 전달되는 과정은 **TLA+**로 검사했다. **Lean**은 스크롤할 때 화면에 어떤 항목을 그릴지 정하는 알고리즘에 써 봤다. 항목을 그리는 위치가 어긋나 화면이 깜박이거나 내용이 튈 수 있는지가 관심사였다.[^2]

Amazon의 **Project Code Confidence(C2)**는 코드에서 찾아낸 문제를 개발자가 직접 확인할 수 있게 해 준다. 에이전트가 코드와 문서를 읽고 프로그램이 어떻게 동작해야 하는지 정리하면, Lean 같은 도구로 여러 작업의 실행 순서가 달라져도 그 설명이 성립하는지 확인한다. 설명과 코드가 어긋날 때는 에이전트가 의도를 잘못 읽었을 가능성도 있다. 그래서 C2는 버그로 보고할 때 실제 구현에서 그 동작을 보여 주는 테스트도 함께 제시한다.[^3]

나는 Lean을 리만 가설 같은 밀레니엄 난제를 연구하는 수학자들이 증명을 적고 확인하는 도구로만 알고 있었다. 그런데 에이전트에게 코드의 구현과 검사를 맡기는 소프트웨어 팩토리 이야기를 듣다 보니 Lean과 TLA+라는 이름이 자꾸 나왔다.[^4] 앞의 SDK와 알림 사례처럼 개발팀들은 이미 자기 제품의 동작을 검증하는 데 이 도구들을 쓰고 있었다. 나도 공부해 볼 겸, 두 도구가 각각 무엇을 확인해 주는지 작은 예제로 정리해 봤다.

## 1. TLA+와 Lean이 다시 주목받는 이유

프로그램이 지켜야 할 규칙을 엄밀하게 적고, 그 규칙이 성립하는지 검사하는 방법을 **형식 검증(formal verification)**이라고 한다. 예를 들어 마지막 좌석을 두 사람이 동시에 예매할 때도 ‘한 좌석에는 한 명만 예약할 수 있다’는 규칙은 지켜져야 한다.

이런 검증에 드는 비용 중 하나는 서비스 코드와 별도로 설계를 적고, 코드가 바뀔 때마다 그 설계도 고치는 일이다. 지금은 에이전트에게 설계의 초안을 맡길 수 있다. 그러면 개발자는 ‘두 손님이 동시에 빈자리를 볼 수도 있는데 이 설계에 그 경우가 들어 있나?’처럼 결과를 좌우하는 질문에 시간을 쓸 수 있다.

Lean에서는 에이전트에게 맡길 수 있는 일이 증명 작성이다. Google DeepMind의 AlphaProof Code에서는 연구자와 AI 모델이 Signal 프로토콜의 핵심 암호 코드가 지켜야 할 성질을 명세로 옮겼다. 전문가가 각 명세를 검토한 뒤 에이전트가 증명을 작성했고, Lean은 그 증명의 논리를 검사했다.[^5]

{% raw %}
```mermaid
%%{init: {"flowchart": {"nodeSpacing": 20, "rankSpacing": 25, "padding": 8}, "theme": "base", "themeVariables": {"primaryColor": "#f0f6f8", "primaryTextColor": "#193745", "primaryBorderColor": "#73929c", "lineColor": "#496570", "edgeLabelBackground": "#ffffff"}}}%%
flowchart TB
    accTitle: TLA+와 Lean에 맡기는 두 가지 질문
    accDescr: 두 예약이 엇갈릴 때도 한 좌석에 한 명만 확정되는지는 모델 검사기로 확인하고, 잔액이 충분할 때 비용만큼 차감되는지는 Lean으로 증명을 검사한다.
    Q["어떤 규칙을 검사할까?"]
    Q --> A["두 예약의 순서가 바뀌어도<br/>한 좌석에 한 명인가?"]
    Q --> B["잔액이 충분하면 언제나<br/>비용만큼 차감하는가?"]
    A --> T["TLA+ 모델 검사<br/>규칙을 깨는 순서 탐색"]
    B --> L["Lean 증명 검사<br/>가정에서 등식이 성립하는지 확인"]
```
{% endraw %}

## 2. 시스템의 동작을 기술하는 언어, TLA+

TLA+는 **시스템이 어떤 상태에서 시작하고, 한 번에 어떤 상태로 바뀔 수 있는지** 적는 언어다. 이 설명을 명세라고 한다. 영화관 예매라면 화면의 색깔이나 좌석 번호를 전부 옮길 필요는 없다. 중복 예약을 확인하는 데 필요한 정보만 담은 작은 모델을 만들면 된다.

예매 시스템 전체를 잠시 멈췄다고 생각해 보자. 지금 누가 빈자리를 봤고 누가 예약을 확정받았는지 기록하면 그 순간의 **상태**가 된다. 손님이 빈자리를 조회하면 빈자리를 본 사람 명단에 이름이 들어간다. 이렇게 한 상태에서 다음 상태로 무엇이 바뀔 수 있는지 정한 것이 **동작**이다. 조회와 확정을 두 동작으로 적으면 그 사이에 다른 손님의 조회가 끼어들 수 있다.

이 모델을 검사하는 도구가 **TLC**다. 좌석과 손님 수를 정해 유한한 모델을 주면, TLC는 초기 상태에서 허용된 동작을 따라가며 도달할 수 있는 상태를 살펴본다. 어느 상태에서나 지켜야 할 규칙을 **불변식**이라고 한다. TLC가 불변식을 깨는 상태를 만나면 거기까지 이른 동작의 순서를 보여 준다. 그 순서가 **반례**다.[^6]

### TLA+로 마지막 한 좌석을 예약해 보기

좌석을 하나, 손님을 A와 B 두 사람으로 정했다. 처음에는 빈자리를 본 사람도, 확정받은 사람도 없다. 예약이 진행되는 동안 두 명단 가운데 확정 명단에 든 사람이 한 명을 넘는지 확인해 보자.

확정 명단을 `confirmed`라고 쓰고 `Cardinality`로 그 안에 든 사람 수를 세면, ‘이 좌석을 확정받은 사람은 최대 한 명’이라는 불변식은 이렇게 된다.

```tla
SeatLimit == Cardinality(confirmed) <= 1
```

빈자리를 한 번 본 사람에게 예약을 확정해 주도록 모델을 작성해 TLC로 실행했다. 다음 네 단계에서 불변식이 깨졌다.

{% raw %}
```mermaid
%%{init: {"sequence": {"width": 64, "height": 30, "actorMargin": 12, "diagramMarginX": 4, "diagramMarginY": 4, "mirrorActors": false}, "theme": "base", "themeVariables": {"actorBkg": "#edf5f7", "actorBorder": "#73929c", "actorTextColor": "#193745", "noteBkgColor": "#ffeddf", "noteBorderColor": "#a65c32", "noteTextColor": "#652f16"}}}%%
sequenceDiagram
    accTitle: 마지막 좌석이 두 사람에게 확정된 순서
    accDescr: A와 B가 차례로 빈자리를 본 뒤 시스템이 A에게 확정하고 B에게도 확정한다.
    participant A as 손님 A
    participant S as 예매 시스템
    participant B as 손님 B
    A->>S: ① 조회 · 빈자리
    B->>S: ② 조회 · 빈자리
    S-->>A: ③ 예약 확정
    S-->>B: ④ 예약 확정
    Note over S: 확정 명단에 A와 B
```
{% endraw %}

문제는 2번에서 B가 본 정보로 4번까지 진행할 수 있다는 데 있다. 확정 명단에 사람을 올리는 바로 그 동작에 ‘아직 명단이 비어 있다’는 조건을 붙여 다시 돌렸다. A가 확정되는 순간 B는 그 조건을 만족할 수 없다. TLC가 바뀐 모델의 초기 상태에서 도달할 수 있는 모든 상태를 확인했을 때도, 확정 명단에 두 사람이 함께 오르는 경우는 없었다. 실제 예매 시스템에서는 데이터베이스가 빈자리 확인과 확정을 한 번에 처리하도록 구현할 수 있다.

## 3. 함수와 증명을 함께 쓰는 언어, Lean

Lean은 함수를 작성하고 실행할 수 있는 프로그래밍 언어다. 동시에 **증명 보조기(proof assistant)**이기도 하다. 함수가 어떤 성질을 지킨다고 할 때, 그 주장을 뒷받침하는 증명이 맞는지 확인해 준다. 이렇게 증명하고 싶은 문장을 **명제**라고 한다. 사람이나 에이전트가 명제와 증명을 쓰면, Lean은 함수의 정의와 이미 증명된 사실을 이용해 각 단계에서 다음 단계로 넘어갈 수 있는지 검사한다.[^7]

가령 숫자를 하나 올린 뒤 다시 하나 내리는 함수를 생각해 보자. 5를 넣어 5가 돌아오는 걸 확인하면 입력 5에 대한 테스트가 된다. 증명하고 싶은 문장은 ‘어떤 자연수를 넣어도 처음 수가 돌아온다’이다. 처음 수를 `n`이라고 두면 함수의 결과는 `(n + 1) - 1`이고, 방금 더한 1을 빼면 `n`이 된다. 이 두 단계는 처음 수가 얼마인지에 기대지 않으므로 모든 자연수에 같은 설명이 통한다. Lean으로 증명한다는 건 이런 설명을 기계가 확인할 수 있게 쓰는 일이다.

### Lean으로 크레딧이 정확히 차감되는지 증명하기

크레딧을 쓰는 함수는 잔액이 충분하면 비용만큼 빼고, 부족하면 원래 잔액을 돌려준다. 잔액 10에서 3을 쓰면 7이 남는다. 잔액 2에서 3을 쓰려고 하면 그대로 2다.

이 함수에서 증명할 명제에는 조건이 하나 붙는다. **잔액이 충분할 때**, 남은 잔액과 비용을 더하면 처음 잔액과 같아야 한다. 10크레딧 예에서는 `7 + 3 = 10`이다.

![차감 전 10크레딧을 같은 크기의 칸으로 표시했다. 차감 후 남은 7칸과 사용한 3칸의 합이 원래 10칸과 같다.](/assets/img/2026/1211/credit-deduction.svg){: .diagram-image }

```lean
def spend (balance cost : Nat) : Nat :=
  if cost ≤ balance then balance - cost else balance

theorem spend_exact (balance cost : Nat) (h : cost ≤ balance) :
    spend balance cost + cost = balance := by
  simp [spend, h, Nat.sub_add_cancel h]
```

`Nat`은 0 이상의 정수이고, `h`는 비용이 잔액 이하라는 가정에 붙인 이름이다. 마지막 줄에서 `simp`는 이 가정으로 함수의 첫 번째 분기를 고른다. 그러면 남은 식은 `(balance - cost) + cost = balance`이고, Lean에 이미 있는 뺄셈 정리 `Nat.sub_add_cancel`을 적용하면 된다. Lean의 증명 검사기인 커널이 이 과정을 확인한다. 따라서 10과 3을 다른 어떤 자연수로 바꾸더라도 가정을 만족하는 한 같은 결론이 성립한다.

이번에는 차감 함수가 어떤 입력을 받아도 0을 돌려준다고 해 보자. 잔액 10에서 3을 쓰면 7이 남아야 한다. 같은 잘못된 반환값을 두 규칙으로 검사해 보면 차이가 드러난다.

{% raw %}
```mermaid
%%{init: {"sequence": {"width": 90, "height": 32, "actorMargin": 18, "diagramMarginX": 5, "diagramMarginY": 5, "mirrorActors": false}, "theme": "base", "themeVariables": {"actorBkg": "#edf5f7", "actorBorder": "#73929c", "actorTextColor": "#193745", "signalColor": "#345563", "noteBkgColor": "#f5f8f9", "noteBorderColor": "#8ba2aa", "noteTextColor": "#193745"}}}%%
sequenceDiagram
    accTitle: 3크레딧을 쓴 뒤 잔액이 0이 된 경우
    accDescr: 테스트가 잔액 10에서 3을 쓰라고 요청한다. 잘못된 함수가 0을 반환한다. 잔액이 늘지 않았다는 검사는 통과하지만 남은 잔액과 사용액의 합이 10이어야 한다는 검사는 실패한다.
    participant T as 예제 테스트
    participant F as 잘못된 차감 함수
    T->>F: 잔액 10에서 3 사용
    F-->>T: 잔액 0 반환
    rect rgb(238, 246, 242)
        Note over T,F: 규칙 1<br/>잔액이 늘지 않는다
        T->>T: 0 ≤ 10 · 통과
    end
    rect rgb(255, 242, 232)
        Note over T,F: 규칙 2<br/>비용만큼만 줄어든다
        T->>T: 0 + 3 ≠ 10 · 실패
    end
```
{% endraw %}

0도 10 이하라서 첫 번째 규칙은 남아 있어야 할 7크레딧이 사라진 것을 놓친다. 두 번째 규칙에는 이 입력 하나가 반례다. 따라서 항상 0을 반환하는 함수에 대해서는 Lean으로 첫 번째 명제를 증명할 수 있지만, 위에서 작성한 `spend_exact`의 등식은 성립하지 않는다.

## 4. 소프트웨어 팩토리에서 검사 결과를 쓰는 방법

Boris Cherny는 “I sometimes combine Lean and TLA+ to look for issues around data flow, concurrency, and state mgmt.”라고 했다. 데이터가 어디로 흘러가고, 여러 작업이 겹칠 때 상태가 어떻게 바뀌는지를 살펴보려고 두 도구를 함께 쓰기도 한다는 얘기다.[^1] Lauren Tan 역시 발표 뒤에 쓴 글에서 ‘소프트웨어 팩토리’라는 이름보다 각 팀이 자기 코드에서 쓸 수 있는 구체적인 검사 방법을 이야기하는 편이 낫다고 했다.[^8]

예매 기능을 팩토리에 맡긴다면 팀은 ‘한 좌석에 최대 한 명’이라는 기준을 저장소에 남긴다. 에이전트가 작성한 설계에서 TLC가 앞의 네 단계를 돌려주면, 에이전트는 좌석을 읽은 시점과 예약을 확정한 시점이 갈라진 곳을 찾아 고친다. 크레딧 계산을 바꾼다면 같은 자리에 Lean 검사를 둔다. 증명이 끝나지 않으면 함수가 틀렸는지, 계산은 맞지만 증명에 한 단계가 빠졌는지 살펴본다.

지속적 통합(CI) 환경에서는 코드 변경을 올릴 때마다 이런 검사를 자동으로 실행할 수 있다. 바뀐 예매 모델에서 좌석이 중복 예약되면 TLC가 그때의 실행 순서를 보여 준다. Lean이 새 차감 함수의 증명을 확인하지 못하면 어떤 식이 아직 증명되지 않았는지 볼 수 있다. 두 결과 모두 검사기에 넘긴 모델이나 함수에 관한 것이다. 서비스 코드만 고치고 모델을 그대로 두었다면 모델 검사는 여전히 통과할 수 있다.

팩토리의 배포 절차도 검사 대상이 될 수 있다. 예를 들어 B 버전이 배포를 기다리는 동안 A 버전의 검사 결과가 뒤늦게 도착했다고 해 보자. 배포 코드가 마지막 결과의 ‘성공’만 보면 아직 검사받지 않은 B가 나갈 수 있다. TLA+ 모델에 **검사를 통과한 버전과 배포할 버전이 같아야 한다**고 적으면 이런 순서를 찾을 수 있다. 실제 배포 코드에도 같은 순서로 결과를 보내서 B가 대기 상태로 남는지 확인할 수 있다.

모델과 실제 코드의 차이를 검사하는 방법은 AWS의 권한 판정 언어 Cedar에서 볼 수 있다. Cedar 팀은 누가 어떤 자원에 접근할 수 있는지 Lean 모델로 정의하고 그 성질을 증명했다. 실제 서비스 코드는 Rust로 작성했다. 두 쪽에 같은 요청을 보내야 어느 요청에서 서로 다른 판정을 내리는지 알 수 있다.[^9]

{% raw %}
```mermaid
%%{init: {"flowchart": {"nodeSpacing": 20, "rankSpacing": 25, "padding": 8}, "theme": "base", "themeVariables": {"primaryColor": "#f0f6f8", "primaryTextColor": "#193745", "primaryBorderColor": "#73929c", "lineColor": "#496570", "edgeLabelBackground": "#ffffff"}}}%%
flowchart TB
    accTitle: Cedar가 같은 권한 요청으로 모델과 구현을 비교하는 방법
    accDescr: 같은 요청을 Lean 모델과 Rust 구현에 넣고 각각 허용 또는 거부를 얻는다. 판정이 다르면 그 입력에서 불일치가 드러난다.
    R["무작위로 만든 권한 요청 하나"]
    R --> M["Lean 모델"]
    R --> P["서비스의 Rust 구현"]
    M -->|허용 또는 거부| C{"두 판정이 같은가?"}
    P -->|허용 또는 거부| C
    C -->|예| Y["이 요청에서 일치"]
    C -->|아니요| N["불일치한 요청 조사"]
```
{% endraw %}

릴리스할 때는 Lean 모델과 증명, 이 비교 테스트가 모두 최신인지 확인한다.

## 5. 잉크버드 브리프팩의 과금에 TLA+ 적용하기

### 내일 회의를 오늘의 영어 연습으로

영어가 중급쯤 되면 아는 표현도 막상 필요한 순간에는 입에서 안 나올 때가 있다. 나는 그 주된 이유가 **말을 해야 하는 상황이 낯설기 때문**이라고 생각한다. 한국어로도 사람들 앞에서 발표하거나 소개팅에서 처음 만난 사람과 마주 앉으면 평소에 잘하던 말이 막힌다. 발표를 앞두고 한국어를 더 공부해도 청중 앞에 서는 긴장은 좀처럼 줄지 않는다. 동료들을 청중으로 앉혀 놓고 발표한 뒤 예상 밖의 질문까지 받아 보면, 적어도 실전이 그 상황을 처음 겪는 자리는 아니다.

내가 운영하는 영어 학습 앱 잉크버드의 **브리프팩**은 그런 연습을 위해 만든 자료다. **다가오는 자리에서 내가 해야 할 말**을 상대와 주고받으며 미리 그 상황에 익숙해지는 게 목표다. 그래서 내 일정을 볼 수 있는 에이전트에 잉크버드 MCP를 연결했을 때 브리프팩이 가장 유용하다고 생각한다. MCP(Model Context Protocol)는 에이전트가 잉크버드에 자료를 요청하고 완성된 브리프팩을 받아 올 때 쓰는 연결 방식이다.[^10]

예를 들어 내일 해외 파트너와 출시일을 정하는 회의가 있다고 해 보자. 에이전트는 내가 허용한 캘린더에서 회의 안건을 읽을 수 있다. 내가 보태야 하는 건 그 자리에서 맡은 역할이다. 우리 팀이 출시할 수 있는 가장 이른 날이 다음 주 화요일이라면, 나는 금요일 출시가 어려운 이유를 설명하고 화요일로 일정을 조율해야 한다. 에이전트가 정리한 회의 상황과 연습 목표를 확인하고 무료 이용권 사용이나 크레딧 차감을 승인하면, 에이전트는 그 요약으로 브리프팩을 요청한다.

{% raw %}
```mermaid
%%{init: {"flowchart": {"nodeSpacing": 20, "rankSpacing": 25, "padding": 8}, "theme": "base", "themeVariables": {"primaryColor": "#f0f6f8", "primaryTextColor": "#193745", "primaryBorderColor": "#73929c", "lineColor": "#496570", "edgeLabelBackground": "#ffffff"}}}%%
flowchart TB
    accTitle: 캘린더의 회의와 잉크버드의 학습 기록이 한 사람의 연습으로 이어지는 과정
    accDescr: 개인 에이전트가 허용된 캘린더에서 안건을 읽고 학습자에게 그 자리에서 맡은 역할과 해야 할 말을 확인한다. MCP로 요청을 받은 잉크버드는 영어 수준, 표현 사전, 최근 피드백을 참고해 브리프팩을 만든다. 에이전트가 완성된 자료를 읽어 회의 상대 역할을 맡는다.
    C["내 캘린더<br/>출시일 조율 회의"]
    U["내가 해야 할 말<br/>금요일이 어려운 이유와 대안"]
    C --> A["개인 에이전트<br/>상황·상대·내 역할 정리"]
    U --> A
    A -->|확인·승인 후 MCP 요청| E["잉크버드 브리프팩<br/>내 수준에 맞는 회의 표현"]
    L["내 잉크버드 기록<br/>수준·표현 사전·피드백"] --> E
    E -->|에이전트가 MCP로 조회| R["에이전트가 파트너로 되물으면<br/>내가 이유를 설명하고 화요일 제안"]
```
{% endraw %}

잉크버드는 내 영어 수준과 표현 사전, 최근 연습에서 받은 피드백을 참고해 브리프팩을 만든다. 지난번에 상대의 제안을 완곡하게 거절하는 데 막혔다면 이번 회의에서 그 대목을 연습할 수 있다. 에이전트가 파트너 역할로 “Could you make Friday work?”라고 묻는다. 나는 “Friday would be tight. Could we aim for Tuesday instead?”라고 답하고, 상대가 “Why do you need the extra time?”이라고 되물으면 우리 팀에 시간이 더 필요한 이유까지 설명해 본다.

내가 브리프팩에서 기대하는 **초개인화 영어 학습**은 이렇게 내 수준에 맞는 표현으로 내일의 회의를 미리 몇 번 치러 보는 것이다. 파트너가 날짜를 고집하는 대목에서 매번 말이 막혔다면 거기서부터 다시 시작할 수 있다. 그러면 실제 회의에선 첫마디를 찾느라 긴장하는 대신 상대의 다음 질문에 귀를 기울일 여유가 생긴다.

### 요청할 때 승인한 금액과 생성할 때 차감하는 금액

MCP로 요청을 접수하면 브리프팩은 먼저 대기열에 들어간다. 크레딧을 쓰기로 했다면 실제 차감은 작업자가 요청을 꺼내 생성을 시작할 때 일어난다.

내가 확인하고 싶었던 건 **학습자가 기다리는 사이에 가격표가 바뀌어도 승인한 금액만 차감되는가**였다. 테스트할 때 가격이 줄곧 3크레딧이면 승인 금액을 읽어도, 최신 가격을 읽어도 결과가 3이라 두 구현을 구별할 수 없다. 브리프팩의 과금 모델인 `BriefPackCharge.tla`에는 승인 금액과 현재 가격을 따로 두고, 가격이 바뀌는 동작을 넣었다.

아래는 학습자가 승인한 뒤 가격이 오른 경우다. 30과 40은 모델에서 두 가격을 구별하기 위한 값이다. 두 모델의 차이는 작업자가 차감 직전에 가격표를 다시 읽는지에 있다.

{% raw %}
```mermaid
%%{init: {"sequence": {"width": 64, "height": 30, "actorMargin": 12, "diagramMarginX": 4, "diagramMarginY": 4, "mirrorActors": false}, "theme": "base", "themeVariables": {"actorBkg": "#edf5f7", "actorBorder": "#73929c", "actorTextColor": "#193745", "noteBkgColor": "#ffeddf", "noteBorderColor": "#a65c32", "noteTextColor": "#652f16"}}}%%
sequenceDiagram
    accTitle: 30을 승인한 요청에 40이 차감되는 순서
    accDescr: 학습자가 30을 승인해 요청에 저장한 뒤 가격표가 40으로 바뀐다. 기본 모델은 저장된 30을 차감한다. 일부러 오류를 넣은 모델에서는 생성 작업자가 가격표를 다시 읽고 40을 차감해 불변식이 깨진다.
    participant R as 요청 기록
    participant W as 생성 작업자
    participant P as 가격표
    Note over R: 승인액 30 저장
    Note over R,P: 대기 중 가격 변경 · 30 → 40
    W->>R: 요청 읽기
    R-->>W: 승인액 30
    alt 기본 모델
        W->>W: 승인액 30 차감
    else 오류를 넣은 모델
        W->>P: 현재 가격 조회
        P-->>W: 40
        W->>W: 40 차감
        Note over R,W: 승인액은 30<br/>차감 기록은 40
    end
```
{% endraw %}

```tla
ChargedAsApproved == consumeRec.present => consumeRec.amount = Approved
```

이 식은 ‘차감 기록이 있으면(`consumeRec.present`) 기록된 금액은 승인액(`Approved`)과 같아야 한다’는 뜻이다. 가격표를 읽게 바꾼 쪽은 40을 차감할 수 있도록 잔액을 60으로 두었다. 잔액이 부족해 먼저 거절되면 TLC가 금액이 어긋나는 순간을 볼 수 없기 때문이다.

크레딧을 쓰는 기본 설정에서는 생성 요청 하나가 메시지 두 개로 전달될 수 있고, 작업이 중간에 멈추거나 메시지가 다시 도착하는 경우도 허용한다. 이 설정을 직접 돌렸을 때 TLC는 서로 다른 상태 18,676개를 검사했고, 승인 금액을 지키고 최대 한 번만 차감하는지를 포함해 모든 불변식이 성립했다. 가격표를 읽게 바꾼 설정에서는 예상대로 `ChargedAsApproved`가 깨졌다.

실제 Go 코드에서는 얼마가 움직였을까. 로컬 데이터베이스(DynamoDB Local)에 차감과 환급을 기록하는 통합 테스트를 돌렸다. 브리프팩의 현재 가격은 3크레딧, 요청에 저장한 승인액은 2크레딧이다. 처음 잔액이 10일 때 가격표대로 차감했다면 7이 남는다.

![Go 통합 테스트의 잔액. 승인 때 10, 첫 시도에서 2를 차감한 뒤 8, 재시도 뒤에도 8, 최종 실패로 2를 환급한 뒤 10크레딧이다.](/assets/img/2026/1211/brief-pack-balance.svg){: .diagram-image }

첫 시도 뒤 잔액은 8이었다. 재시도 뒤에도 8인 지점은 같은 요청을 다시 처리하면서 한 번 더 차감하지 않았다는 뜻이다. 최종 실패 때는 처음 차감한 2만큼 돌아왔다.

앞의 Lean 명제에 이 테스트의 승인액 2를 대입하면 `10 - 2 + 2 = 10`이다. 이 테스트에서는 Go 작업자가 여러 번 호출돼도 그 금액으로 거래가 기록되는지를 확인했다.

## 마치며

Addy Osmani는 활판 인쇄가 보급된 뒤의 변화를 두고 “병목은 생산에서 검증으로 옮겨갔다”고 썼다.[^11] 책을 싸게 찍을 수 있게 되자 그럴듯한 헛소리를 책으로 찍는 비용도 같이 내려갔다. 독자가 어느 책을 믿고 읽을지 가려내는 데는 시간이 더 걸렸다. 편집자가 원고를 검토하고, 출판사가 자기 이름을 걸고 책을 내고, 학술지에서는 같은 분야의 연구자들이 주장을 교차 검증하는 관행이 자리를 잡았다.

코드에서도 비슷한 일이 벌어진다고 생각한다. 잉크버드의 과금 테스트에서 가격을 고정해 두면, 작업자가 승인액 대신 최신 가격을 읽는 실수를 해도 기대한 잔액이 나온다. 겉보기엔 멀쩡해도 약속한 동작을 어기는 *슬롭 코드*를 걸러내려면 어느 경우에 두 구현의 결과가 갈리는지 알아야 한다. 코드를 만드는 과정까지 에이전트에 맡기는 소프트웨어 팩토리에서는 검사 과정 자체도 들여다봐야 한다. A 버전이 받은 합격 판정으로 B 버전을 배포할 수 있다면, 테스트를 아무리 많이 돌려도 엉뚱한 코드가 나간다.

업무를 맡는 에이전트에서도 이미 같은 문제가 등장했다. 항공 예약 같은 고객 업무를 모의 환경에서 평가하는 τ-bench는 대화가 끝난 뒤 데이터베이스의 상태를 기대한 상태와 비교한다.[^12] 항공편을 바꿔 달라는 사람에게 “변경했습니다”라고 답했다면, 예약 기록에 정말 원하는 항공편이 들어 있는지 확인하는 식이다. 에이전트가 도입되는 곳마다 무엇을 믿고 맡길 수 있는지 가려내는 방법이 이렇게 하나씩 자리 잡을 거라고 생각한다. 지금 보는 건 그 과정의 시작에 가깝다.

이제 막 시작된 문제를 푸는 데 쓰이는 도구들은 의외로 오래됐다. Leslie Lamport가 TLA+로 시스템을 명세하는 책을 낸 건 2002년이고, Lean이 시작된 건 2013년이다.[^13] 내가 처음에 떠올렸던 리만 가설도 그렇다. 2026년 11월 Levent Alpöge가 Claude와 함께 만든 증명을 공개했고, Lean·Mathlib 커뮤니티가 그 명제와 증명을 확인했다. 수학자 Michael Rubinstein의 해설을 보면 그 증명에도 등차수열 속 소수의 분포를 다루는 고전적인 소수정리가 쓰인다.[^14] 밀레니엄 난제를 풀 때나 쓰는 줄 알았던 Lean으로, 정작 나는 이 글에서 크레딧이 정확히 차감되는지를 확인해 봤다. 오래된 방법이 이렇게 뜻밖의 곳에서 다시 쓰이는 게 재미있다.

[^1]: Boris Cherny, [Claude Agent SDK and Lean](https://x.com/bcherny/status/2102543349102338309)
[^2]: Lauren Tan, [All Code Is Slop (Except Mine), AI Engineer CODE 2026](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine)
[^3]: Amazon, [Project C2: New AWS technique spots the rare bugs the most advanced models miss](https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss)
[^4]: [코딩 에이전트와 소프트웨어 팩토리가 바꾼 개발 방식](/2026/11/23/software-factory-product-development.html)
[^5]: Google DeepMind, [Introducing AlphaProof Code](https://deepmind.google/blog/introducing-alphaproof-code/)
[^6]: [TLC Model Checker](https://docs.tlapl.us/using:tlc:start)
[^7]: [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/introduction.html)
[^8]: Lauren Tan, [On software factories and concrete verification techniques](https://x.com/poteto/status/2130046873268334977)
[^9]: AWS Open Source Blog, [Lean Into Verified Software Development](https://aws.amazon.com/blogs/opensource/lean-into-verified-software-development/)
[^10]: EncBird, [캘린더 맥락으로 브리프팩을 요청하고 에이전트와 연습하는 방법](https://github.com/haandol/encbird-plugin/blob/d4285e4feeda4b1f9f0b5474a51da9ea3fe51e84/plugins/encbird/skills/encbird-learning/references/brief-pack.md)
[^11]: Addy Osmani, [Your Ambition is your Agent's Bottleneck](https://x.com/addyosmani/article/2128026328871952420)
[^12]: Shunyu Yao et al., [τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045)
[^13]: Leslie Lamport, [Specifying Systems](https://lamport.azurewebsites.net/tla/book.html) · Lean FRO, [About](https://lean-lang.org/fro/about/)
[^14]: Lean FRO & Mathlib Initiative, [Lean verification of the Riemann Hypothesis](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) · Michael Rubinstein, [Alpöge/Claude proof of the Generalized Riemann Hypothesis](https://math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/)
