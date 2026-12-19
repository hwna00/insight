---
layout: post
title: "디버깅 경험을 바뀌줄 두 가지 MCP를 소개합니다"
date: 2026-03-19 17:39:23 +0900
tags: [AI]
---

작성일자: 2026-03-19  
최종수정:2026-03-19  
작성자: 하철환  
수정자:  
검토자:  

안녕하세요 5.6 TFT 하철환 선임입니다.  
5.6 프레임워크 팀에서 개발하면서, Agentic Workflow를 구축해본 경험을 공유하고 싶어서 게시글을 작성하게 되었습니다.

## 소개

![소개 GIF](../assets/images/2026-03-19-two-mcps-for-debugging/01-intro.webp)

영상을 보시고 '이게 뭐야' 하신 분들도 계실 것 같은데요,

사실 저는 채팅을 제외하고는 아무것도 조작하지 않았습니다. 브라우저와 VSCode 모두 MCP를 통해 조작한 것입니다.

## 왜 하게 되었는가

기존 LLM을 사용했을 때 아쉬웠던 점을 정리해보았을 때,

- 정보(Context)의 한계
  - Cursor 한테 견적서 입력 과정을 디버깅해달라고 했는데, LLM은 견적서가 뭔지, 입력이 뭔지 알 수 없습니다. 따라서 코드 전체를 읽어봐야 하고, 문제 지점을 유추할 수 밖에 없습니다.
  - 이 정보를 Context로 주기 위해서는 rule 파일로 제가 하는 작업을 설명해주거나, 매번 Propmpt에 주입해야 했습니다.
- 디버깅의 어려움
  - 저는 아직 이카운트의 세세한 로직이 어느 시점에 실행되는 지 빠르게 파악하는 것이 어렵다보니, 문제가 되는 지점을 디버깅 해보는데 시간이 오래 걸리는 경우가 많습니다.

이런 점들을 어떻게 보완할 수 있을지 고민하던 중 두 가지 MCP를 찾았습니다.

## 1. Debug MCP

<https://github.com/microsoft/DebugMCP>

**DebugMCP**는 LLM Agent가 VS Code 내에서 사람처럼 직접 코드를 디버깅할 수 있게 해주는 Microsoft의 공식 MCP 입니다.

**지원 환경**

- 호환되는 AI 클라이언트: GitHub Copilot, Cursor, Cline 등 MCP를 지원하는 모든 AI 어시스턴트
- 지원 언어 (해당 언어의 VS Code 확장이 설치되어 있어야 함): Python, JavaScript/TypeScript, Java, C/C++, C#(.NET), Go, Rust, PHP, Ruby

**특징**

- 디버거 제어: 중단점 추가/제거, Step Over/Into/Out, 변수 값 조회, 표현식 평가(`evaluate_expression`) 등 VS Code 디버거의 핵심 기능들을 AI가 직접 도구(Tool)로 호출하여 사용합니다.
- 로컬 동작 및 강력한 보안: 외부 서버와의 통신이나 자격 증명(Credential) 요구 없이, 모든 디버깅 프로세스가 사용자 로컬 환경에서 처리됩니다

**설치 방법**

DebugMCP는 현재 VSCode 에서만 설치가능합니다.

- VS Code 익스텐션 마켓플레이스에서 **DebugMCP** (ozzafar.debugmcpextension) 검색 후 설치합니다.
- 설치 즉시 MCP 서버가 자동 실행되며, AI 어시스턴트에 디버그 도구들이 연동됩니다.
- Cursor, Claude Code 등에 MCP 설정을 추가합니다.

VSCode 익스텐션 설치

![VSCode 익스텐션 설치](../assets/images/2026-03-19-two-mcps-for-debugging/02-image.png)

커서 설정 화면 진입 (Ctrl + Shift + J) 해서 New MCP Server 클릭

![Cursor 설정 화면](../assets/images/2026-03-19-two-mcps-for-debugging/03-image.png)

MCP 추가

![MCP 추가](../assets/images/2026-03-19-two-mcps-for-debugging/04-image.png)

코드

```csharp
{
  "mcpServers": {
    "DebugMCP": {
      "type": "streamableHttp",
      "url": "http://localhost:3001/mcp",
      "description": "DebugMCP - Debugging tools for AI assistants"
    },
  }
}
```

정상적으로 설치가 되었다면, 설정 화면에서 아래와 같이 초록불이 들어온 MCP를 확인할 수 있습니다.

![MCP 연결 확인](../assets/images/2026-03-19-two-mcps-for-debugging/05-image.png)
- 여기서 사용할 수 있는 여러가지 도구가 나오는데, 이 중 필요 없는 것은 클릭하여 비활성화 할 수 있습니다.

제공하는 tool 중 몇 가지만 간단하게 살펴보면 아래와 같습니다.

- step_over: f10
- step_into: f11
- add_breakpoint: 브레이크 포인트를 추가
- list_breakpoints: 현재 브레이크 포인트 목록 추가
- get_variables_values: local, global, all 환경의 변수들을 읽어옴
- evaluate_expression: 식 실행

## 2. Chrome DevTools MCP

**Chrome DevTools MCP**는 LLM Agent가 실제 Chrome 브라우저를 직접 제어하고 검사할 수 있게 해주는 Chrome DevTools 팀의 공식 MCP 서버입니다.

지원 환경

- MCP를 지원하는 모든 AI 어시스턴트

설치 방법

- (Cursor 기준) Ctrl + Shift + J 으로 커서 설정 화면으로 들어가서 MCP 추가 (1번 설명 참고)

코드

```csharp
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest", "--autoConnect"]
    }
  }
}
```

주요 기능

- **입력/내비게이션 자동화:** `click`, `fill`, `Maps_page`, `wait_for` 등
- **디버깅:** `evaluate_script`, `get_console_message`, `take_screenshot` 등
- **네트워크/성능:** `list_network_requests`, `performance_analyze_insight` 등

## 사용 가능한 시나리오

1. 흐름 파악: 새로운 로직 탐색 시, 진입 지점을 찍고 어떤 흐름으로 진행되는 지 정리할 수 있습니다.

   예시 프롬프트: "현재 XXXAction에 브레이크 포인트가 hit 되어 있어. 이 지점부터 로직이 끝날 때까지 디버깅을 하고, 실행 흐름을 정리해줘"

2. 오류 수정: 특정 오류 환경 재현을 Chrome DevTools MCP 에 요청하고, 디버깅은 Debug MCP에 요청할 수 있습니다.

   예시 프롬프트: "견적서 입력화면에 진입할 시 에러가 발생하고 있어. Chrome DevTools MCP와 DebugMCP를 통해 진입 프로그램을 확인, 브레이크 포인트 추가하고 디버깅 진행해줘"

3. 기능 검증: 수정 사항이 있을 때, 특정 시점 전후로 들어가는 데이터 확인을 요청하는 등의 요청이 가능합니다.

   예시 프롬프트: "~부분을 수정했어. XXXProgram이 실행될 때 값이 잘 변경되는 지 확인해줘."

## 제가 사용하는 방식

1.

저는 제가 디버깅하면서 자주 작성했던 것들을 skills로 정리해서 사용하고 있습니다.

제가 Skill로 설정했던 이유는 다음과 같습니다

- Rule로 설정할 경우, 매번 프롬프트에 들어가서 컨텍스트를 차지한다.
- Skill 이라는 기능의 확장 가능성을 고려한다. (ex. references 폴더를 통한 예제 추가)

만약 사용해보고 싶으시다면, 첨부에 있는 파일을 다운받아 ~/.cursor/skills/ 하위에 추가하면 바로 사용하실 수 있습니다!

2.

또한 사용하면서 알게된 점은, "파일 분석 및 BP 추가" 와 "디버깅 실행"을 분리해서 실행하는 것이 유리하다는 것입니다.

- BP를 추가하기 위해서는 코드베이스를 탐색해야 하고, 이때는 성능이 높은 모델이 유리합니다. (ex. Opus 4.6 Thinking)
- 그러나 디버깅을 실행하는 속도는 더 낮은 사양의 모델을 썼을 때 더 빠릅니다. (ex. Compser 1.5, Sonnet 비추론 모델)

영상에서는 촬영 편의를 위해 Opus4.6을 사용했는데, 다른 모델을 사용하면 디버그 속도가 더 빠릅니다.

토큰 사용량과 디버깅 속도를 고려했을 때, 두 작업을 분리해서 사용하는 것도 좋을 것 같습니다.

3.

DebugMCP를 사용하기 위해서는 설정해둔 브레이크 포인트 중 하나에 hit가 되어 있어야 합니다. 따라서

- 직접 브라우저를 조작해서 브레이크 포인트가 걸리도록 하거나
- MCP를 써서 브라우저 동작까지 자동화 하거나

둘 중 하나의 과정이 필요합니다.

이 때, 브라우저 MCP 가 이카운트 웹사이트를 잘 이해하지 못하는 것 같습니다. 예를 들어

- 화면을 새로고침 해줘. 검색 버튼 눌러줘 -> 잘 동작함
- 하단에서 수량 추가해줘 -> 잘 동작 못함

따라서 간단한 동작은 MCP, 복잡한 동작은 직접 하는 것이 효율이 좋았습니다.

## 추후 발전 및 활용

이 부분은 제가 한 번 상상해본 부분입니다. '이렇게도 사용할 수 있겠구나' 라고 가볍게 봐주시면 감사하겠습니다.

1. 브라우저 구조를 분석해서, 동작을 어느정도 미리 정의해둘 수 있을 것 같다.
   - 최신 LLM Agent 들은 Skills 라는 기능을 제공합니다.
   - Skill은 폴더 단위로 정의하는데, skills/특정스킬/refeernces 에 md 파일로 참고 자료를 정의할 수 있습니다.
   - 아직 브라우저 동작은 원활하지 않은데, 여기에 견적 저장, 견적 생성 이라는 행위를 어떻게 할 지 정의해두면, 브라우저 동작이 더 원활해질 것 같습니다.

2. 이카운트 환경에 맞는 DebugMCP 개발할 수 있을 것 같다.
   - 이카운트는 TS와 C# 환경을 같이 사용하고 있는데, 현재 DebugMCP 익스텐션은 VSCode에서만 설치 가능합니다.
   - 디버거가 실행된 이후에는 잘 동작하지만, 디버거를 launch 할 때 compounds의 명령어는 수행하지 못하는 것 같습니다.
   - 서버 디버깅은 가능하지만, 브라우저 디버깅은 불가능합니다.
   - 이런 부분들을 고려해서, 이카운트 개발 환경에 맞는 디버그 MCP가 생긴다면 좋을 것 같습니다.

3. Bugbot을 개발할 수 있을 것 같다.
   - 5.6 을 개발하면서, 배포 전 테스트 과정에서 TP 를 처리하느라 팀원 분들 모두가 고생했던 경험이 있습니다.
   - 이 디버깅 로직을 수행하는 Agent를 개발하여, `TP 게시글 생성 -> Agent가 내용 확인 및 디버깅 -> 실행해본 내용을 요약해서 답글로 달기` 처럼 문제를 초벌로 분석하게 된다면 재밌을 것 같습니다.
   - ex. 깃허브의 Bugbot

지금까지 긴 글 읽어주셔서 감사합니다!

관련해서 궁금한 부분이나 같이 이야기 해볼 수 있는 부분이 있다면, 언제든 메신저로 편하게 연락주시면 감사하겠습니다.
