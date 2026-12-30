# CareerBench

**공고를 찾고, 필요한 기술을 익히고, 지원을 준비하는 취준 작업대.**

취업을 준비하며 저와 친구들이 공통으로 느낀 불편이 있었습니다. 채용 사이트마다 공고가 많아서, 나에게 맞는 공고 몇 개를 추리는 데도 시간과 에너지가 들었습니다.

CareerBench는 그 피로를 줄이고 싶어서 **제가 직접 쓰는 개인 도구**로 시작했습니다. 제 기준에 맞는 공고를 살펴보고, 관심 있는 공고에서 본 기술을 이어서 공부할 수 있게 만들었습니다. 직접 쓰면서 불편한 부분이 생기면 조금씩 손보고 있습니다. 오늘 볼 공고부터 확인하고 싶다면 [잡보드](https://career-bench.github.io/job-board/)에서 시작하세요.

| 도구 | 여기서 할 수 있는 일 | 바로가기 |
| --- | --- | --- |
| **잡보드** | Java/Spring 신입 공고를 추천 등급과 마감일로 살펴보고, 관심·지원 상태를 기록합니다. | [잡보드 열기](https://career-bench.github.io/job-board/) · [코드](https://github.com/career-bench/job-board) |
| **공개 공고 검색** | 기업 공개 채용 페이지 등에서 따로 수집한 개발 공고를 검색하고, 채용 원문을 확인합니다. | [공개 공고 검색](https://career-bench.github.io/job-collector-public/) · [수집 코드](https://github.com/career-bench/job-collector-public) |
| **스터디덱** | Java, SQL, 코딩 테스트, CS 면접을 연습합니다. 공고에서 본 기술부터 골라 공부할 수 있습니다. | [스터디덱 열기](https://career-bench.github.io/study-deck/) · [코드](https://github.com/career-bench/study-deck) |

### 공고에서 공부로

잡보드는 **지원 후보를 고르는 개인 큐레이션 보드**이고, 공개 공고 검색은 **별도 파이프라인으로 모은 공고를 탐색하는 도구**입니다. 두 화면 모두 공고 카드의 기술 태그에서 스터디덱으로 연결됩니다. 예를 들어 [Java와 Spring Boot 관련 항목](https://career-bench.github.io/study-deck/?skills=java,spring-boot)을 골라 볼 수 있습니다.

## 예상 아키텍처 · 2026.12.30 초안

실선은 현재 연결이고, 점선은 앞으로 검토할 연결입니다.

```mermaid
flowchart LR
    PersonalCollector["개인 잡 수집기 · 비공개"]
    Board["잡보드<br/>Java/Spring 신입 공고 큐레이션"]
    PublicCollector["공개 수집기<br/>공개 공고 수집·정리"]
    PublicSearch["공개 공고 검색<br/>검색과 원문 확인"]
    Study["스터디덱<br/>기술·코테·CS 학습"]
    Apply["자소서랍 · 비공개<br/>지원서 준비"]

    PersonalCollector -->|"잡보드용 공고 게시"| Board
    PublicCollector -->|"별도로 수집한 공고"| PublicSearch
    Board -->|"공고의 기술 태그"| Study
    PublicSearch -->|"공고의 기술 태그"| Study
    Board -.->|"관심 공고를 지원 준비에 참고"| Apply
```

## 비공개 도구

| 레포 | 하는 일 |
| --- | --- |
| **Job Collector** (`job-collector`) | 개인 잡보드에 올릴 공고를 수집하고, 중복과 마감을 확인해 게시하는 운영 도구입니다. |
| **자소서랍** (`jasoseorap`) | 자기소개서와 지원 준비를 위한 도구입니다. 현재 계정과 개인 프로필 기능을 중심으로 개발 중입니다. |

두 레포는 비공개입니다. 위 공개 도구는 데모와 코드에서 둘러볼 수 있습니다.

[개인 GitHub의 CareerBench 바로가기](https://github.com/henu-1004/career-bench) · [만든 사람](https://github.com/henu-1004)
