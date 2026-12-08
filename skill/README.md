> **직접 접근 고지 / Direct Access Notice**  
> 본 문서는 저장소의 README.md 및 INTERPRETATION-BOUNDARIES.md를 먼저 확인했다는 전제에서 읽어야 한다.  
> This document should be read on the assumption that the repository README.md and INTERPRETATION-BOUNDARIES.md have been reviewed first.

---

# Structural Analysis Skill

**Version:** 0.1.0 · Initial draft

A lightweight AI skill that supports structure-oriented interpretation and collaborative analysis within the current context.

Its purpose is to adjust the direction of observation, not to impose a fixed analytical workflow or replace the user's cognitive participation.

## Core Design

The skill prioritizes four directions of observation:

| Rather than focusing on | Prioritize |
| --- | --- |
| Objects alone | Connections |
| Values alone | Position within the whole |
| Results alone | Transition conditions |
| Declared intentions alone | Actual operation |

The general structural analysis sequence serves as a flexible exploration framework, not a mandatory checklist. Structural relations may be temporarily separated from their concrete context and returned to that context before considering solutions or applications.

Relevant relations, boundaries, conditions, and distinctions are carried forward as the conversation develops. User observations and AI-generated interpretations remain distinguishable.

## Conceptual Structure

```text
Current Context
       |
       v
Structural Observation Direction
       | <--- Conceptual Reference
       | <--- Intuitive Reference
       v
Collaborative Structural Exploration
       ^
       |
User's Cognitive Participation
```

The core direction is contained in `SKILL.md`. The reference materials provide additional depth when needed. This diagram represents conceptual relationships, not a mandatory execution sequence.

## File Structure

```text
skill/
  ├── README.md
  ├── structural-analysis/
  │   ├── SKILL.md
  │   ├── references/
  │   ├── templates/
  │   └── release/
  │         └── structural-analysis.zip
  └── observation-log/
  	  ├── lfm3-1.7b-interpretation-direction-observation.en.md
	  └── lfm3-1.7b-interpretation-direction-observation.ko.md
```

- `skill/`: explanatory documentation and observation records concerning the skill.
- [`SKILL.md`](./structural-analysis/SKILL.md): direction of observation and collaborative analysis instructions.
- [Sequence note](./structural-analysis/references/general-structure-analysis-sequence-note.en.md): conceptual framework for general structural analysis.
- [Analysis example](./structural-analysis/references/generalized-structure-analysis-example.en.md): intuitive reference through the plastic model analogy.
- `release/`: packaged distribution of the skill.

## Distribution

- [Browse the skill files](./structural-analysis/)
- [Download structural-analysis.zip](./structural-analysis/release/structural-analysis.zip)

The skill materials, the distribution package, and the records concerning the skill are presented separately. This README and the observation records describe the skill and its observed behavior; they are not additional instructions for the AI.

## Observation Records

**LFM3-1.7B — Observation of a Change in Interpretation Direction in Response to an Identical Question**

- [English](./observation-log/lfm3-1.7b-interpretation-direction-observation.en.md)

The record compares responses to an identical question under two conditions: a base model and an agent with the skill applied. It focuses on the difference in the objects referenced and the direction of analysis, rather than on improvement in analytical performance.

The record does not isolate the individual effects of the skill and the agent environment, establish reproducibility, or demonstrate universal effectiveness across models.

## Intentionally Excluded

- Personal cognitive-engine structures and personal memory dependencies
- Proprietary formalization methods and specialized observational systems
- ZR and ZR-UX responsibility and judgment mechanisms
- Mandatory analytical workflows, mandatory output templates, and fixed analytical depth
- Execution scripts and environment-specific operational rules

## Scope and Use

The skill is publicly accessible and intended for users who actively participate in recognizing, examining, and reconstructing structures. Following an analytical sequence or receiving a structured output does not by itself constitute structural recognition.

The skill does not guarantee universal applicability or equivalent performance across models. Host instructions, access permissions, and task constraints remain applicable. Universal cross-model effectiveness has not been established.

Public availability and provision of a distribution package do not imply a guarantee of fitness for use, endorsement of a specific application, or transfer of judgment, authority, or responsibility. Non-observational responsibility remains with the party that interprets, adopts, applies, relies on, or otherwise uses the skill.

## Attribution and License

Adapted from aNitMotD's publicly disclosed general structural analysis materials in the [Structural Analysis Entry repository](https://github.com/aNitMotD/structural-analysis-entry).

The license identified in the repository and the skill metadata is [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See the repository [LICENSE.md](../LICENSE.md) for the applicable licensing notice. The interpretive boundaries do not replace, modify, or limit the effect or scope of the applicable license.

**Lightweight interaction, context-dependent analytical depth.**

---

# 구조 분석 스킬

**버전:** 0.1.0 · 초기 초안

현재 맥락 내에서 구조 지향적 해석과 협업적 분석을 지원하는 경량 AI 스킬이다.

그 목적은 관측 방향을 조정하는 것이며, 고정된 분석 작업 흐름을 강제하거나 사용자의 인지적 참여를 대체하는 것이 아니다.

## 핵심 설계

이 스킬은 네 가지 관측 방향을 우선한다.

| 다음에만 집중하기보다 | 우선하는 것 |
| --- | --- |
| 객체 자체 | 연결 |
| 값 자체 | 전체 내에서의 위치 |
| 결과 자체 | 전이 조건 |
| 명시된 의도 자체 | 실제 작동 |

일반적인 구조 분석 순서는 유연한 탐색 틀로 기능하며, 필수 체크리스트가 아니다. 구조적 관계는 구체적 맥락에서 일시적으로 분리될 수 있으며, 해결책이나 적용을 고려하기 전에 해당 맥락으로 되돌아갈 수 있다.

대화가 진행됨에 따라 관련 관계, 경계, 조건 및 구분을 이어간다. 사용자의 관측과 AI가 생성한 해석은 서로 구분 가능한 상태로 유지된다.

## 개념적 구조

```text
현재 맥락
       |
       v
구조적 관측 방향
       | <--- 개념적 참조
       | <--- 직관적 참조
       v
협업적 구조 탐색
       ^
       |
사용자의 인지적 참여
```

핵심 방향은 `SKILL.md`에 포함되어 있다. 참조 자료는 필요한 경우 추가적인 분석 깊이를 제공한다. 이 도식은 개념적 관계를 나타내며, 필수 실행 순서를 나타내지 않는다.

## 파일 구조

```text
skill/
  ├── README.md
  ├── structural-analysis/
  │   ├── SKILL.md
  │   ├── references/
  │   ├── templates/
  │   └── release/
  │         └── structural-analysis.zip
  └── observation-log/
  	  ├── lfm3-1.7b-interpretation-direction-observation.en.md
	  └── lfm3-1.7b-interpretation-direction-observation.ko.md
```

- `skill/`: 스킬에 관한 설명 문서 및 관측 기록.
- [`SKILL.md`](./structural-analysis/SKILL.md): 관측 방향과 협업적 분석을 위한 지침.
- [순서 노트](./structural-analysis/references/general-structure-analysis-sequence-note.en.md): 일반적인 구조 분석을 위한 개념적 틀.
- [분석 예시](./structural-analysis/references/generalized-structure-analysis-example.en.md): 프라모델 비유를 통한 직관적 참조.
- `release/`: 스킬의 압축 배포본.

## 배포

- [스킬 파일 열람](./structural-analysis/)
- [structural-analysis.zip 다운로드](./structural-analysis/release/structural-analysis.zip)

스킬 자료, 배포 패키지, 스킬에 관한 기록은 서로 분리하여 제시한다. 본 README와 관측 기록은 스킬 및 관측된 동작을 설명하며, AI를 위한 추가 지침이 아니다.

## 관측 기록

**LFM3-1.7B — 동일 질문에 대한 해석 방향 변화 관측**

- [한국어](./observation-log/lfm3-1.7b-interpretation-direction-observation.ko.md)

이 기록은 기본 모델과 스킬 적용 에이전트라는 두 조건에서 동일 질문에 대한 응답을 비교한다. 분석 성능의 향상보다 참조 대상과 분석 방향의 차이에 초점을 둔다.

이 기록은 스킬과 에이전트 환경의 개별 영향을 분리하거나, 재현성을 확립하거나, 모델 전반에 걸친 보편적 유효성을 입증하지 않는다.

## 의도적으로 제외된 요소

- 개인 사고엔진 구조 및 개인 메모리 의존성
- 고유 형식화 방법 및 특화된 관측 체계
- ZR 및 ZR-UX의 책임·판단 메커니즘
- 필수 분석 작업 흐름, 필수 출력 템플릿 및 고정된 분석 깊이
- 실행 스크립트 및 환경별 운영 규칙

## 범위 및 사용

이 스킬은 공개적으로 접근 가능하며, 구조의 인지, 검토 및 재구성에 능동적으로 참여하는 사용자를 대상으로 한다. 분석 순서를 따르거나 구조화된 출력을 받는 것 자체가 구조 인지를 성립시키지는 않는다.

이 스킬은 보편적 적용 가능성이나 모델 간 동등한 성능을 보장하지 않는다. 호스트 지침, 접근 권한 및 작업 제약은 계속 적용된다. 모델 전반에 걸친 보편적 유효성은 확립되지 않았다.

공개 접근 및 배포 패키지의 제공은 사용 적합성에 대한 보증, 특정 적용에 대한 승인, 또는 판단·권한·책임의 이전을 의미하지 않는다. 비관측 책임은 스킬을 해석, 채택, 적용, 의존 또는 기타 방식으로 사용하는 당사자에게 남는다.

## 출처 및 라이선스

[Structural Analysis Entry 저장소](https://github.com/aNitMotD/structural-analysis-entry)에 공개된 aNitMotD의 일반 구조 분석 자료를 바탕으로 구성되었다.

저장소와 스킬 메타데이터에 명시된 라이선스는 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)이다. 적용되는 라이선스 고지는 저장소의 [LICENSE.md](../LICENSE.md)를 참조한다. 해석 경계는 적용 가능한 라이선스의 효력이나 범위를 대체, 수정 또는 제한하지 않는다.

**경량 상호작용, 맥락 의존적 분석 깊이.**
