# UE5 Death's Door Study
 
[Death's Door](https://www.deathsdoor.game/)(Acid Nerve, 2021)의 전투와 레벨 구성을 언리얼 엔진 5.7로 따라 만들어 본 모작 프로젝트입니다.
학습과 포트폴리오 목적으로 만들었고, 원작 및 개발사와는 관계가 없습니다.
 
<!-- 플레이 영상이나 GIF가 있으면 여기에 넣기 -->
<!-- ![gameplay](docs/gameplay.gif) -->
 
## 개요
 
| 항목 | 내용 |
| --- | --- |
| 엔진 | Unreal Engine 5.7 |
| 구현 방식 | Blueprint |
| 장르 | 탑다운 액션 |
| 인원 | 1인 |
 
## 조작
 
| 입력 | 동작 |
| --- | --- |
| WASD | 이동 |
| 마우스 왼쪽 | 공격 |
| 마우스 오른쪽 | 활 조준 / 발사 |
| Shift | 강공격 |
| Space | 구르기 |
| 마우스 휠 클릭 | 멀리 보기 |
 
## 구현 내용
 
### 플레이어
 
- **Enhanced Input** 기반 입력 처리 (`IMC_Default`, 액션 6개)
- **상태 관리**: `E_CharacterState`(Idle, Attacking, Rolling, Aiming, Dead)로 행동이 서로 겹치지 않게 막음
- **근접 공격**: `AttackComponent`로 분리. 기본 공격 2타 콤보, 강공격 2종, 구르기 직후 이어지는 구르기 강공격
  - 공격 종류는 `E_AttackType`(Light, Heavy, ChargedHeavy, RollingHeavy)으로 구분
  - 모든 공격 동작은 Animation Montage로 재생
- **활**: `BowActionComponent`에서 조준과 발사 처리. 화살은 `BP_Projectile`을 상속한 `BP_Arrow`
  - 화살 개수가 정해져 있고 UI 슬롯으로 남은 개수를 표시
- **무기 데이터**: 무기 정보는 구조체(`Structure_WeaponInfo`)와 데이터 테이블(`DT_WeaponData`)로 관리
- **타격감**: 공격 적중 시 카메라 셰이크, 일반/강공격 Niagara 이펙트를 따로 적용
 
### 적 AI (Guard)
 
- **Behavior Tree + Blackboard**로 구성 (`BT_Guard`, `BB_Guard`)
- 상태는 `E_GuardState`로 관리하고, 플레이어와의 거리에 따라 추적과 공격을 전환
- 직접 만든 노드
  - Service: `BTS_CheckDistance`, `BTS_SetBlackboardKey`
  - Task: `BTT_Attack`, `BTT_FaceTarget`, `BTT_Focus`
- 공격 패턴 3종 중 랜덤 선택(`RandomAttackIndex`)과 공격 쿨다운(`IsAttackCooldown`)
- 시전 동작, 사망 애니메이션 포함
 
### 레벨 / 기믹
 
- 스위치를 치면 열리는 문 (`BP_GateSwitch`, `BP_Gate`)
- 맵 진입 시 지역 이름 표시 (`MapTitle` 위젯)
- 숲 구역은 Level Instance로 묶어서 재사용 (`LI_GroveGroup`)
 
### UI
 
- 체력 표시 (`PlayerHealth`)
- 남은 화살 개수 (`ProjectileCount`, `ProjectileSlot`)
- 지역 이름 표시 (`MapTitle`)
 
## 폴더 구조
 
```
Content/DeathDoor
├── Blueprints     # GameMode, PlayerController 등 프레임워크, 캐릭터 BP, UI 위젯
├── Characters
│   ├── Hero       # 플레이어 애니메이션, 몽타주, 공격·활 컴포넌트
│   └── Guard      # 적 애니메이션, Behavior Tree, Blackboard, BT 노드
├── Items          # 검, 활, 화살, 무기 데이터 테이블
├── Effects        # Niagara 이펙트
├── Environments   # 레벨 메시, 문·스위치 등 기믹 BP
├── Input          # Enhanced Input 액션과 매핑
└── Levels         # 플레이 맵, 테스트 맵, Level Instance
```
 
## 실행 방법
 
1. 언리얼 엔진 5.7 설치
2. 레포를 클론
```bash
git clone https://github.com/cocainedentist/UE5-DeathsDoor-Study.git
```
3. `DeathDoor.uproject` 실행
4. `Content/DeathDoor/Levels/Level_01` 맵을 열고 플레이
 
## 사용한 에셋
 
<!-- 각 에셋의 실제 출처로 바꾸기 -->
- 캐릭터 모델 (Hero, Guard): 출처 기입
- 파티클 버스트 이펙트: 출처 기입
- 지형 머티리얼 (TopDownLandscapeMaterial): 출처 기입
 
## 참고
 
- 원작: Death's Door © Acid Nerve / Devolver Digital
- 이 프로젝트는 비상업적 학습용입니다.
 
