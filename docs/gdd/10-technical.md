# 10. 기술 사양

[← 목차로 돌아가기](./README.md)

---

## 10.1 기술 스택

| 분류 | 기술 | 버전 |
|------|------|------|
| 런타임 | JavaScript/TypeScript | ES6+ / TS 5+ |
| 패키지 매니저 | pnpm | 9+ |
| 2D 엔진 | PixiJS | 8+ |
| 프레임워크 | React | 18+ |
| PixiJS 바인딩 | @pixi/react | 8+ |
| 사운드 | Web Audio API / Howler.js | - |
| 애니메이션 | GSAP / PixiJS Ticker | - |
| 폰트 | Google Fonts | Press Start 2P, Noto Sans KR |

---

## 10.2 React + PixiJS Hooks 활용

| Hook | 용도 |
|------|------|
| `useTick` | 매 프레임 게임 로직 실행 (60 FPS) |
| `useApp` | PixiJS Application 인스턴스 접근 |
| `useState` | 게임 상태, 자원, 엔티티 배열 관리 |
| `useEffect` | 초기화, 웨이브 타이머, 이벤트 리스너 |
| `useCallback` | 이벤트 핸들러 메모이제이션 |
| `useRef` | 2D 스프라이트 참조, 애니메이션 상태 |

---

## 10.3 파일 구조

```
mars-survival/
├── src/
│   ├── main.tsx               # 앱 엔트리포인트
│   ├── App.tsx                # 메인 앱 컴포넌트
│   ├── Game.tsx               # PixiJS Stage 래퍼
│   ├── components/
│   │   ├── GameStage.tsx      # 2D 횡스크롤 스테이지
│   │   ├── Camera.tsx         # 횡스크롤 카메라 (뷰포트)
│   │   ├── Background.tsx     # 패럴랙스 배경 (화성 지형)
│   │   ├── Building.tsx       # 건물 스프라이트
│   │   ├── Unit.tsx           # 유닛 스프라이트
│   │   ├── Enemy.tsx          # 적 스프라이트
│   │   ├── Boss.tsx           # 보스 스프라이트
│   │   ├── Projectile.tsx     # 투사체 스프라이트
│   │   └── Effects.tsx        # 파티클/이펙트
│   ├── ui/
│   │   ├── HUD.tsx            # 게임 UI 오버레이
│   │   ├── BuildMenu.tsx      # 건설 메뉴
│   │   └── UpgradeModal.tsx   # 업그레이드 모달
│   ├── store/
│   │   └── gameStore.ts       # Zustand 게임 상태
│   ├── constants/
│   │   ├── buildings.ts       # 건물 상수 데이터
│   │   ├── units.ts           # 유닛 상수 데이터
│   │   ├── enemies.ts         # 적 상수 데이터
│   │   ├── bosses.ts          # 보스 상수 데이터
│   │   └── waves.ts           # 웨이브 구성 데이터
│   ├── systems/
│   │   ├── CombatSystem.ts    # 전투 로직
│   │   ├── WaveSystem.ts      # 웨이브 관리
│   │   ├── ScrollSystem.ts    # 횡스크롤 카메라 시스템
│   │   └── SoundEngine.ts     # 사운드 엔진
│   └── assets/
│       ├── sprites/           # 스프라이트 시트 (PNG)
│       ├── backgrounds/       # 패럴랙스 배경 이미지
│       └── sounds/            # 사운드 파일
├── docs/
│   └── gdd/                   # Game Design Document
└── public/
```

---

## 10.4 게임 루프

```typescript
// PixiJS useTick을 활용한 60 FPS 게임 루프
useTick((delta) => {
  if (gameState !== 'playing') return;

  // delta: 이전 프레임과의 시간 차 (프레임 단위, 1 = 16.67ms)

  // 1. 자원 업데이트 (가스 수집)
  updateResources(delta);

  // 2. 유닛 행동 (타겟팅, 공격, 스프라이트 애니메이션)
  updateUnits(delta);

  // 3. 적 행동 (횡스크롤 이동, 공격, 스프라이트 애니메이션)
  updateEnemies(delta);

  // 4. 보스 행동 (특수 패턴, 페이즈 전환)
  updateBosses(delta);

  // 5. 투사체 업데이트 (2D 궤적)
  updateProjectiles(delta);

  // 6. 파티클/이펙트 업데이트
  updateEffects(delta);

  // 7. 사망 처리 및 리워드
  processDeaths();

  // 8. 웨이브 타이머 (보스 웨이브 포함)
  updateWaveTimer(delta);

  // 9. 카메라 스크롤 업데이트
  updateCameraScroll(delta);

  // 10. 승리/패배 체크
  checkGameEnd();
});
```

---

## 10.5 상태 구조

```typescript
interface GameState {
  // 게임 상태
  gameState: 'menu' | 'difficulty_select' | 'playing' | 'gameover' | 'victory';
  difficulty: 'easy' | 'normal' | 'hard';
  maxWaves: number;  // easy: 30, normal: 50, hard: 100

  // 자원
  minerals: number;
  gas: number;
  supply: { current: number; max: number };

  // 웨이브
  wave: number;
  waveTimer: number;
  isBossWave: boolean;  // wave % 10 === 0

  // 엔티티
  buildings: Building[];
  units: Unit[];
  enemies: Enemy[];
  bosses: Boss[];
  projectiles: Projectile[];

  // 업그레이드 (무제한)
  upgrades: {
    attack: number;   // 0~∞ (제한 없음)
    defense: number;  // 0~∞ (제한 없음)
    range: number;    // 0~∞ (제한 없음)
  };

  // UI 상태
  placementMode: string | null;
  showUpgradeModal: boolean;
}
```

---

## 10.6 성능 최적화

| 기법 | 적용 대상 | 효과 |
|------|----------|------|
| Sprite Sheet | 다수의 스프라이트 | Draw call 최소화 |
| ParticleContainer | 파티클, 총알 | 대량 스프라이트 최적화 |
| Object Pooling | 투사체, 파티클, 적 | GC 부하 감소 |
| Culling | 화면 밖 스프라이트 | 화면 밖 오브젝트 렌더링 제외 |
| `useMemo` | 복잡한 계산 | 재계산 최소화 |
| Texture Atlas | 스프라이트 시트 | 텍스처 스왑 최소화 |
| Web Workers | 경로 탐색, AI | 메인 스레드 부하 분산 |
| Render Texture | 정적 배경 | 패럴랙스 배경 캐싱 |

---

## 10.7 브라우저 호환성

| 브라우저 | 지원 | WebGL |
|----------|------|-------|
| Chrome | ✅ 권장 | ✅ |
| Firefox | ✅ | ✅ |
| Safari | ✅ | ✅ |
| Edge | ✅ | ✅ |
| IE | ❌ 미지원 | ❌ |

> ℹ️ **WebGL 1.0 이상**: PixiJS는 WebGL 1.0을 지원하며, Canvas 2D 폴백도 제공합니다.

---

## 10.8 모바일 최적화

| 항목 | 구현 |
|------|------|
| 터치 이벤트 | Pointer Events / Touch 제스처 |
| 횡스크롤 컨트롤 | 터치 드래그로 좌우 스크롤 |
| 버튼 크기 | 최소 44x44px (터치 영역) |
| 반응형 레이아웃 | CSS 미디어 쿼리 |
| 뷰포트 | `<meta name="viewport">` 설정 |
| 그래픽 품질 | 모바일 감지 시 스프라이트 해상도 조정 |
| 렌더 스케일 | 저사양 모드 렌더 해상도 감소 |

---

[← 이전: 시각 효과](./09-visual-effects.md) | [다음: 밸런스 가이드 →](./11-balance.md)
