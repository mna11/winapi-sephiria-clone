<div align="center">
    <h1>Sephiria Clone Project</h1>
    <img src="Docs/main.jpg" alt="Steam Image - Sephiria" width="500">
    <p>C++ | Win32 API | GDI+ | 1인 프로젝트</p>
    <p><b>2D 로그라이크 게임 《세피리아》의 전투, 스테이지 진행 및 성장 시스템을 재현한   모작 프로젝트</b></p>
    <img src="https://img.shields.io/badge/C++20-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++20">
    <img src="https://img.shields.io/badge/Win32 API-0078D4?style=flat-square" alt="Win 32API">
    <img src="https://img.shields.io/badge/FMOD-ffffff?style=flat-square&logo=fmod&logoColor=000000" alt="FMOD">
    <p><a href="#프로젝트-정보">프로젝트 정보</a> · <a href="#게임-프리뷰">게임 프리뷰</a> · <a href="#주요-콘텐츠">주요 콘텐츠</a> · <a href="#시스템-구조">시스템 구조</a> · <a href="#실행-방법">실행 방법</a> · <a href="#조작법">조작법</a></p>
</div>

## 프로젝트 정보

- Win32 API 기반의 자체 엔진 프레임워크를 활용해 만든 《세피리아》 모작입니다.
- 게임 루프, 오브젝트 관리, 렌더링, 충돌 처리 등을 구현했습니다.
- 게임과 맵 에디터를 하나의 솔루션으로 구성하여, 맵 제작부터 게임 콘텐츠 개발까지 전반적인 과정을 진행했습니다.

| 항목 | 내용 |
| --- | --- |
| 원작 | [세피리아(Sephiria)](https://store.steampowered.com/app/2436940/%EC%84%B8%ED%94%BC%EB%A6%AC%EC%95%84/) - [Team Horay](https://teamhoray.com/) |
| 시연 영상 | [유튜브](https://youtu.be/Eq46NYT5krE?si=trK2PC1dbwu67zMJ) |
| 장르 | 2D 탑다운 액션 로그라이크 |
| 개발 기간 | 초기 버전 완성까지 1달 · 현재 추가 개발 진행 중 |
| 개발 인원 | 1인 |
| 개발 환경 | Visual Studio 2022 · MSVC v143 · Windows SDK 10.0 |
| 기술 스택 | C++20 (Game, x64) · C++17 (Editor, x64) · Win32 API · GDI/GDI+ · FMOD Core API |

## 게임 프리뷰

<table>
  <tr>
    <td width="30%"><img src="Docs/map-editor.gif" alt="맵 에디터" /><br/><sub><b>맵 에디터</b></sub></td>
    <td width="30%"><img src="Docs/start-scene.gif" alt="시작 화면" /><br/><sub><b>시작 화면</b></sub></td>
  </tr>
  <tr>
    <td width="30%"><img src="Docs/status.gif" alt="스테이터스" /><br/><sub><b>스테이터스</b></sub></td>
    <td width="30%"><img src="Docs/inventory.gif" alt="인벤토리" /><br/><sub><b>인벤토리</b></sub></td>
  </tr>
  <tr>
    <td width="30%"><img src="Docs/battle.gif" alt="전투" /><br/><sub><b>전투</b></sub></td>
    <td width="30%"><img src="Docs/stage-change.gif" alt="스테이지 이동" /><br/><sub><b>스테이지 이동</b></sub></td>
  </tr>
  <tr>
    <td width="30%"><img src="Docs/shop.gif" alt="상점" /><br/><sub><b>상점</b></sub></td>
    <td width="30%"><img src="Docs/anvil.gif" alt="모루" /><br/><sub><b>모루</b></sub></td>
  </tr>
  <tr>
    <td width="30%"><img src="Docs/fishing.gif" alt="낚시" /><br/><sub><b>낚시 미니게임</b></sub></td>
    <td width="30%"><img src="Docs/boss-battle.gif" alt="보스전" /><br/><sub><b>보스전</b></sub></td>
  </tr>
  <tr>
    <td width="30%"><img src="Docs/sephirite.gif" alt="세피로트"/><br/><sub><b>아이템 획득 - 세피로트</b></sub></td>
    <td width="30%"><img src="Docs/end-scene.gif" alt="결과 화면" /><br/><sub><b>결과 화면</b></sub></td>
  </tr>
</table>

## 주요 콘텐츠
- **맵 에디터**
  - 레이어별 타일 배치, 타일 속성 설정, 편집용 맵 저장 및 불러오기 구현
  - 게임 클라이언트에서 사용할 맵 이미지(PNG)와 타일 속성 데이터(DAT) 내보내기 구현

- **조작과 전투** 
  -  플레이어 이동, 대시 및 달리기, 마우스 조준, 무기별 일반·특수 공격을 구현하였습니다.
  -  전투방에 진입하면 몬스터가 등장하고 전투 중에는 방 이탈이 제한됩니다.
- **스테이지와 몬스터** 
  - 스테이지 1~3의 분기형 진행, 일반 몬스터 3종(가고일·소 골렘·플러피), 에르마 보스전을 구현하였습니다.
- **레벨업과 인벤토리**
  - 경험치와 레벨업 및 레벨업 보상 기능을 구현하였습니다.
  - 인벤토리에서 아이템을 관리할 수 있고, 아이템으로는 아티팩트, 석판, 포션을 구현하였습니다.
  - 석판의 경우, 아티팩트의 레벨에 영향을 끼치는 기능을 구현했습니다. 
- **상점·모루·낚시**
  - 상점에서는 아이템 구매 또는 판매할 수 있습니다.
  - 모루에서는 무기 교체가 가능합니다.
  - 낚시 에리어에서는 물고기를 낚을 수 있고, 이 물고기는 포션처럼 먹어 플레이어의 스테이터스를 올릴 수 있습니다. 
    - 낚시 미니게임은 스타듀밸리의 낚시를 모작했습니다.

## 시스템 구조

```text
winapi-sephiria-clone/
├── winapi-sephiria-clone.sln
├── Game/       // 게임 프레임워크 및 콘텐츠
├── Editor/     // 맵 에디터
└── Data/       // 에디터 및 게임용 맵 데이터
```

> 실제 솔루션과 위 디렉터리는 저장소 내부의 `winapi-sephiria-clone/`에 위치합니다.

## 실행 방법

원작 에셋은 저장소에 포함되어 있지 않으므로, 게임을 실행하려면 별도의 에셋 준비가 필요합니다.

<details>
<summary><b>빌드 및 에셋 설정</b></summary>

1. 저장소를 클론합니다.

   ```bash
   git clone https://github.com/mna11/winapi-sephiria-clone.git
   ```

2. Visual Studio 2022에서 `winapi-sephiria-clone/winapi-sephiria-clone.sln`을 열고 `Game`을 시작 프로젝트로 지정합니다.
3. 빌드 플랫폼을 x64로 설정하고 FMOD Core SDK의 헤더 및 라이브러리 경로를 설치 환경에 맞게 설정합니다. 호환되는 x64 `fmod.dll`을 준비합니다.
4. 사용 권한이 있는 에셋 또는 직접 제작한 대체 에셋을 솔루션 내부의 `Resource/`에 배치합니다.
5. 디버거 작업 디렉터리를 `Game/`으로 지정하고 빌드 및 실행합니다. 맵 에디터는 `Editor`를 시작 프로젝트로 지정하고 작업 디렉터리도 `Editor/`로 변경합니다.

```text
Resource/
├── Image/
│   └── Stage/
│       ├── Stage01.png
│       ├── Stage02.png
│       ├── Stage03.png
│       └── BossStage.png
├── Font/
└── Sound/
    └── BGM/
```

위 구조는 일부 예시입니다. 에셋 파일명과 규격은 코드의 참조 경로에 맞게 준비해야 합니다. 에디터의 현재 Save/Load 및 PNG 추출 경로는 BossStage로 지정되어 있습니다.

</details>

## 조작법

| 입력 | 동작 |
| --- | --- |
| W / A / S / D | 이동 |
| 마우스 이동 | 조준 및 방향 전환 |
| 마우스 좌클릭 / 우클릭 | 일반 공격 / 무기별 특수 동작 |
| Space (누르기 / 유지) | 대시 / 달리기 |
| F | 상호작용 |
| V / C | 인벤토리 / 능력치 창 |
| R | 포션 사용 또는 레벨업 보상 선택 |
| 마우스 휠 | 포션 변경 |
| Esc | 스테이지 선택 닫기 또는 상점·대장간 나가기 |
| 마우스 좌클릭 유지 / 해제 | 낚시 게이지 조작 및 아이템 드래그 |

<details>
<summary><b>맵 에디터 조작법</b></summary>

| 입력 | 동작 |
| --- | --- |
| 방향키 | 카메라 이동 |데ㅔㅔ
| 마우스 좌클릭 | 타일 배치 또는 삭제 |
| F1–F11 / 0 | 타일 종류 선택 |
| - / + | 타일 인덱스 변경 |
| 1 / 2 / 3 | 레이어 선택 |
| F / W / A / I | 바닥 / 벽 / 공중 / 상호작용 속성 |
| E / P | 배치·삭제 전환 / 미리보기 |
| S / L | 저장 / 불러오기 |
| Left Shift + S | 게임용 데이터 및 PNG 추출 |

</details>

---

> **[ 본 프로젝트는 《세피리아》를 모작한 비영리 학습용 프로젝트입니다. ]**
> - 원작 게임 및 에셋에 대한 권리는 각 저작권자에게 있으며, 원작 에셋은 본 저장소에 포함되어 있지 않습니다.
> - 개발에 사용한 일부 세피리아 에셋은 [공식 세피리아 팬 키트](https://github.com/gjanwjstk/sephiria-fan-kit)에서 얻었습니다.
> - 낚시 미니게임을 제외한 리소스에 대한 모든 저작권은 Team Horay에 있습니다.
> - 낚시 미니게임에 사용한 낚시대와 물고기 에셋은 [sinigangs](https://sinigangs.itch.io/)님의 [Pixel Fishing Asset Pack](https://sinigangs.itch.io/pixel-fishing-assets)을 사용했습니다.
> - 낚시 미니게임에 사용한 낚시 게임 UI는 [스타듀밸리](https://store.steampowered.com/app/413150/Stardew_Valley/?l=koreana)에서 얻었습니다.