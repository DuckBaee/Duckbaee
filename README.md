<div align="center">

# 한종훈

### Game Client Programmer · Unity 6 / C#

**빠른 프로토타이핑 · 책임 분리 아키텍처 · 팀 개발 환경 개선으로 손맛을 구현하는 게임플레이 프로그래머**

`Unity 6` `C#` `KCC` `URP` `FMOD` `Cinemachine` `Unity Behavior` `UI Toolkit` `C# Socket` `SQLite`

<br>

[![Web Portfolio](https://img.shields.io/badge/Web_Portfolio-duckbaee.github.io%2FPortfolio-111317?style=for-the-badge)](https://duckbaee.github.io/Portfolio)
[![Portfolio PDF](https://img.shields.io/badge/Portfolio_PDF-View-1d4ed8?style=for-the-badge)](https://duckbaee.github.io/Portfolio/assets/pdf/HanJonghun_Gameplay_Portfolio.pdf)
[![Resume PDF](https://img.shields.io/badge/Resume-View-4b5162?style=for-the-badge)](https://duckbaee.github.io/Portfolio/assets/pdf/HanJonghun_Resume.pdf)
[![DISTORIA STOVE](https://img.shields.io/badge/DISTORIA-STOVE_Store-ea580c?style=for-the-badge)](https://store.onstove.com/games/102916)

<br>

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://duckbaee.github.io/Portfolio/#project=distoria">
        <img src="https://duckbaee.github.io/Portfolio/assets/images/distoria-hero.jpg" alt="디스토리아" width="100%" /><br/>
        <sub><b>디스토리아</b> · 3D 로그라이크 FPS (스토브 출시)</sub>
      </a>
    </td>
    <td align="center" width="33%">
      <a href="https://duckbaee.github.io/Portfolio/#project=dododoit">
        <img src="https://duckbaee.github.io/Portfolio/assets/images/dododoit-hero.jpg" alt="두두두잇!" width="100%" /><br/>
        <sub><b>두두두잇!</b> · 3D 로프 액션 러닝 (12인 팀 · TD)</sub>
      </a>
    </td>
    <td align="center" width="33%">
      <a href="https://duckbaee.github.io/Portfolio/#project=ar-autobattler">
        <img src="https://duckbaee.github.io/Portfolio/assets/images/ar-placement.jpg" alt="AR 오토배틀러" width="100%" /><br/>
        <sub><b>AR 오토배틀러</b> · 모바일 AR 전투 AI (1인 개발)</sub>
      </a>
    </td>
  </tr>
</table>

</div>

---

## Key Highlights

| 영역 | 핵심 정량 성과 · 구조화 |
| :--- | :--- |
| **책임 분리 · 아키텍처 구조화** | 디스토리아 **KCC 상시물리/액션(OCP) · 3단 피벗 카메라 · 5단 Additive 씬 · 3계층 세이브** / 두두두잇! **3단계 상태패턴** / AR **5직업 공용 Graph** |
| **렌더링 최적화 (Unity 6 실측)** | **Draw Call -67.5%** (`13,490 → 4,387`) · **GPU Frame Time -62.3%** (`17.29 → 6.52ms`) · **Shadow -75.2%** · **View_0 GC `232B → 0B`** |
| **피드백 실행 속도** | 샷건 반동·시야 흔들림 분리 피드백 **접수 → 커밋 → 팀 공유 1시간 45분** · 코너 로프 블로커 **당일 10시간 반영** |
| **협업 · 제작 환경 구축** | 첫 시연 **7일 만** 기획팀 제작용 빌드·씬·가이드 전달(익일 착수) · **FMOD 1클릭 임포터** · **풀 연동 동적 치트 GUI** |
| **네트워크 · 생성기 최적화** | TCP 목적지 이벤트화로 **패킷 95% 절감** · Unity Room Editor AABB 최적화(**6.595s → 0.601s**, 당시 측정 · 회귀 `40/40 PASS`) |

---

## Featured Projects

### 🎮 DISTORIA — 3D Roguelike FPS

**Unity 6 · C# · KCC · FMOD · URP · 16인 팀 (클라이언트 / PM) · 스토브 정식 출시 & 2026 PlayX4 전시**

* **이동 아키텍처:** 단일 FSM 한계 해소 · 상시 물리(`PlayerController`)와 개별 액션(`ActionController` + `PlayerActionBase` OCP 확장) 분리 · 코요테 점프(0.2초) · 범용 `TriggerAction`
* **사격·카메라 손맛:** 6축 SO + 4단계 물리 스프링 반동 · Flag-Dictionary 3유형 생명주기 카메라 · 폭발/연사 간섭 해소용 3단계 피벗 계층 분리
* **팀 코어 & 자동화:** 5단 Additive 씬 로딩 · `ISaver/ILoader` 3계층 세이브 · `FMODBankImporter` 1클릭 에디터 도구 · 4유형 오디오 수명 및 재질 HashCode O(1) 캐싱 · 풀 연동 동적 치트 GUI
* **그래픽스 최적화:** 혼합 조명·라이트맵(216→11개) · 오클루전 컬링 · Cubemap 전환으로 **Draw Call -67.5%, GPU Frame Time -62.3%, 1% Low 24.62→11.55ms**

→ **[Repository](https://github.com/DuckBaee/Distoria-Client)** · **[웹 상세](https://duckbaee.github.io/Portfolio/#project=distoria)** · **[스토브](https://store.onstove.com/games/102916)** · **[영상](https://www.youtube.com/watch?v=C_0VMI0NAVs)**  
→ 핵심 코드: [`PlayerActionController.cs`](https://github.com/DuckBaee/Distoria-Client/blob/629a505f5ae2b8217fe85b0458201657d5dc7c45/Source/PlayerAction/PlayerActionController.cs#L13-L60) · [`Recoil.cs`](https://github.com/DuckBaee/Distoria-Client/blob/629a505f5ae2b8217fe85b0458201657d5dc7c45/Evolution/Recoil/03_Polish_67ccf12b/Recoil.cs#L159-L183) · [`ExplosionCameraShake.cs`](https://github.com/DuckBaee/Distoria-Client/blob/629a505f5ae2b8217fe85b0458201657d5dc7c45/Source/CameraFeedback/Effects/ExplosionCameraShake.cs#L18-L40) · [`FMODBankImporter.cs`](https://github.com/DuckBaee/Distoria-Client/blob/629a505f5ae2b8217fe85b0458201657d5dc7c45/Source/AudioPipeline/Editor/FMODBankImporter.cs#L17-L38)

---

### 🪢 DODODOIT! — 3D Rope Action Runner

**Unity · C# · Cinemachine · FMOD · 12인 팀 (클라이언트 / TD)**

* **물리 → 결정론 규칙 전환:** 진입 거리 의존 `SpringJoint` 제거 · 원클릭 `OverlapSphere` + 고정 반경(`_fixedRadius`) 등속 스윙 전환 (이탈→착지 0.35초 일관화)
* **3단계 상태패턴 분리:** `EnterGrappling → Grappling → ExitGrappling` 생명주기 분리 및 `SwitchCam` 관찰 블렌딩으로 T포즈·시점 꼬임 해소
* **3D 수학 트러블슈팅 & 제작 환경:** 월드 Z 비교 → 로컬 `Vector3.Dot(forward, dir) > 0` 코너 탐지 당일(10시간) 반영 · 첫 시연 **7일 만** 기획팀 레벨 제작 착수 지원

→ **[Repository](https://github.com/DuckBaee/DoDoDoIt-Grappling)** · **[웹 상세](https://duckbaee.github.io/Portfolio/#project=dododoit)** · **[영상](https://www.youtube.com/watch?v=EDBNXEuXbkE)**  
→ 핵심 코드: [`PlayerGrapplingState.cs`](https://github.com/DuckBaee/DoDoDoIt-Grappling/blob/3d8265d16dcb7ede1baae5de6f51b158994627f7/Evolution/RopeAction/02_Prototype02/PlayerGrapplingState.cs#L104-L147) · [`GrapplePointDetector.cs`](https://github.com/DuckBaee/DoDoDoIt-Grappling/blob/3d8265d16dcb7ede1baae5de6f51b158994627f7/Evolution/RopeAction/04_Release/Targeting/GrapplePointDetector.cs#L84-L133) · [`SwitchCam.cs`](https://github.com/DuckBaee/DoDoDoIt-Grappling/blob/3d8265d16dcb7ede1baae5de6f51b158994627f7/Source/Camera/SwitchCam.cs#L28-L50)

---

### 🤖 AR Autobattler — Mobile AR Tactical Combat

**Unity 6 · C# · Unity Behavior · AR Foundation · 1인 단독 개발**

* **1:N 공용 Behavior Graph:** 5개 직업(전사·궁수·마법사·탱커·힐러) 공용 그래프 1개 공유 및 개체 상태 `Runtime Blackboard` 분리
* **힐러 2단계 타깃 규칙:** 1순위 체력 비율(`Health / MaxHealth`) 최저 → 2순위 `Mathf.Approximately` 동률 시 최단 거리 아군 선정
* **AR 배치 & 강화 동기화:** AR Plane Raycast 전장 배치 · `_isSpawned` 중복 소환 0건 · `CharacterFactory` 배치/신규 유닛 동일 강화 적용

→ **[Repository](https://github.com/DuckBaee/AR-Autobattler)** · **[웹 상세](https://duckbaee.github.io/Portfolio/#project=ar-autobattler)** · **[영상](https://www.youtube.com/watch?v=3WOTS8957QI)**  
→ 핵심 코드: [`FindAllyWithLowestHealthRatio.cs`](https://github.com/DuckBaee/AR-Autobattler/blob/4273b9074544dbd65891bfe600c30313c10748e4/Source/AI/Actions/FindAllyWithLowestHealthRatio.cs) · [`ARObjectPlacement.cs`](https://github.com/DuckBaee/AR-Autobattler/blob/main/Source/AR/ARObjectPlacement.cs)

---

### 🌐 TCP Destination Sync — Multiplayer Prototype

**Unity Client · C# `SocketAsyncEventArgs` Server · NavMesh · 2인 팀**

* **좌표 의미 통일 & 패킷 95% 절감:** `0.5초 주기 현재 위치` 송신 → `클릭당 1회 목적지(hit.point)` 송신 전환 (10초 이동 기준 20회 → 1회)
* **Late Join & 프로토콜 통합:** 서버 보관 Player ID·좌표 초기 전송으로 신규 접속 공백 해소 · 채팅/퇴장 단일 ID 통일 및 UDP+시퀀스 확장 설계

→ **[Repository](https://github.com/DuckBaee/TCP-Destination-Sync)** · **[웹 상세](https://duckbaee.github.io/Portfolio/#project=tcp-destination-sync)** · **[영상](https://www.youtube.com/watch?v=gHMwJ_-S5NI)**  
→ 핵심 코드: [`Client/NetworkManager.cs`](https://github.com/DuckBaee/TCP-Destination-Sync/blob/71633c342a6cfc51446c04505cae916ed7c139cc/Source/Client/NetworkManager.cs#L30-L35) · [`Server/Program.cs`](https://github.com/DuckBaee/TCP-Destination-Sync/blob/71633c342a6cfc51446c04505cae916ed7c139cc/Source/Server/Program.cs#L193-L211)

---

### 🧩 Procedural Level Generator & Unity Room Editor

**Unity 6 · C# · UI Toolkit · AI 협업 개발**

* **절차적 맵 생성 & 통합 툴:** 셀 범위 편집 → 포털 정렬 → 시나리오 기반 DFS·백트래킹 → 예약 공간·아트·포털·규칙 통합 제작 툴 확장
* **AABB Broad Phase 최적화:** 정밀 충돌 앞단 AABB 필터·경계 재사용으로 평균 생성 시간 **약 6.595초 → 0.601초(약 11배)**, 검사 진입 **4,443만 → 339만 회** (당시 OFF/ON 80회 사용자 측정 기준 · 회귀 검사 **40/40 PASS**)
* **AI 협업 투명성:** AI 작성·수정 코드 포함 사실과 직접 결정한 명세·수용 기준·실행 검증 범위 문서 공개

→ **[Repository](https://github.com/DuckBaee/Unity-Room-Editor)** · **[전체 개발 과정](https://github.com/DuckBaee/Unity-Room-Editor/blob/main/docs/PROJECT-HISTORY.md)** · **[AI 협업 방식](https://github.com/DuckBaee/Unity-Room-Editor/blob/main/docs/AI-WORKFLOW.md)** · **[최적화 분석](https://github.com/DuckBaee/Unity-Room-Editor/blob/main/docs/OPTIMIZATION.md)**

---

### 💾 Soul Gemstone — SQLite Data Pipeline

**Unity · C# · SQLite · Android · 3인 팀 (모바일 게임잼)**

* 단일 JSON 목록(`logGroup` 문자열 구분) → **SQLite `BookData 1 : N DiaryData`** 관계형 스키마 전환
* 저장 시 객체 그래프 부모·자식 행 분해 · 로드 시 `BookID` 기준 C# 객체 그래프(`BookData._diaryDatas`) 복원

→ **[Repository](https://github.com/DuckBaee/SoulGemstone-Data)** · **[웹 상세](https://duckbaee.github.io/Portfolio/#project=soul-gemstone-data)**  
→ 핵심 코드: [`Classes.cs`](https://github.com/DuckBaee/SoulGemstone-Data/blob/main/Source/SQLite/Classes.cs#L7-L61) · [`DatabaseManager.cs`](https://github.com/DuckBaee/SoulGemstone-Data/blob/main/Source/SQLite/DatabaseManager.cs#L112-L232)

---

## Repository Guide

* 전체 Unity 실행 프로젝트 재구성 대신 **본인 설계·구현 코드, 구조 진화(`Evolution/`), Git 이력·기여 범위** 신속 검토 목적 구성

```text
Web Portfolio (duckbaee.github.io/Portfolio)
  ↓  15초 요약 · 프로젝트 필터 · P-A-S-M 상세 · 개조식 개발기
Portfolio PDF & Resume
  ↓  26장 아키텍처 다이어그램 · Unity 6 프로파일링 실측
Project Code Repositories
  ↓  문제 의도 → Evolution → Source Code 라인 딥링크 → Git History
```

---

<div align="center">

**한종훈 · Game Client Programmer**  
`duckbaee23@gmail.com` · `010-3436-7072`

</div>
