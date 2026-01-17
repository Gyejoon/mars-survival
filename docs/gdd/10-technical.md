# 10. 기술 사양

[← 목차로 돌아가기](./README.md)

---

## 10.1 기술 스택

| 분류 | 기술 | 버전 |
|------|------|------|
| 런타임 | JavaScript | ES6+ |
| 프레임워크 | React | 18+ |
| 스타일링 | CSS-in-JS | Inline Styles |
| 사운드 | Web Audio API | - |
| 애니메이션 | CSS Keyframes | - |
| 폰트 | Google Fonts | Press Start 2P, Noto Sans KR |

---

## 10.2 React Hooks 활용

| Hook | 용도 |
|------|------|
| `useState` | 게임 상태, 자원, 엔티티 배열 관리 |
| `useEffect` | 게임 루프, 투사체 업데이트, 웨이브 타이머 |
| `useCallback` | 이벤트 핸들러 메모이제이션 |
| `useRef` | ID 카운터, 쿨다운 타이머, DOM 참조 |

---

## 10.3 파일 구조

```
mars-survival/
├── index.jsx              # 메인 게임 컴포넌트
│   ├── SoundEngine        # Web Audio API 사운드 클래스
│   ├── BUILDINGS          # 건물 상수 데이터
│   ├── UNITS              # 유닛 상수 데이터
│   ├── UPGRADES           # 업그레이드 상수 데이터
│   ├── ENEMIES            # 적 상수 데이터
│   ├── WAVE_CONFIG        # 웨이브 구성 데이터
│   └── MarsSurvival       # 메인 React 컴포넌트
├── docs/
│   └── gdd/               # Game Design Document
│       ├── README.md
│       ├── 01-overview.md
│       ├── ...
│       └── 12-changelog.md
└── GDD.md                 # 단일 파일 GDD (레거시)
```

---

## 10.4 게임 루프

```javascript
useEffect(() => {
  const gameLoop = setInterval(() => {
    if (gameState !== 'playing') return;

    // 1. 자원 업데이트 (가스 수집)
    updateResources();

    // 2. 유닛 행동 (타겟팅, 공격)
    updateUnits();

    // 3. 적 행동 (이동, 공격)
    updateEnemies();

    // 4. 투사체 업데이트
    updateProjectiles();

    // 5. 사망 처리
    removeDeadEntities();

    // 6. 웨이브 타이머
    updateWaveTimer();

    // 7. 승리/패배 체크
    checkGameEnd();

  }, 100); // 10 FPS

  return () => clearInterval(gameLoop);
}, [gameState]);
```

---

## 10.5 상태 구조

```typescript
interface GameState {
  // 게임 상태
  gameState: 'menu' | 'playing' | 'gameover' | 'victory';

  // 자원
  minerals: number;
  gas: number;
  supply: { current: number; max: number };

  // 웨이브
  wave: number;
  waveTimer: number;

  // 엔티티
  buildings: Building[];
  units: Unit[];
  enemies: Enemy[];
  projectiles: Projectile[];

  // 업그레이드
  upgrades: {
    attack: number;   // 0-3
    defense: number;  // 0-3
    range: number;    // 0-2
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
| `useCallback` | 이벤트 핸들러 | 불필요한 리렌더링 방지 |
| `useMemo` | 복잡한 계산 | 재계산 최소화 |
| `key` prop | 리스트 렌더링 | 효율적 DOM 업데이트 |
| 게임 루프 최적화 | 100ms 간격 | CPU 부하 감소 |

---

## 10.7 브라우저 호환성

| 브라우저 | 지원 |
|----------|------|
| Chrome | ✅ 권장 |
| Firefox | ✅ |
| Safari | ✅ |
| Edge | ✅ |
| IE | ❌ 미지원 |

---

## 10.8 모바일 최적화

| 항목 | 구현 |
|------|------|
| 터치 이벤트 | `onClick` (React 자동 처리) |
| 버튼 크기 | 최소 44x44px (터치 영역) |
| 반응형 레이아웃 | CSS 미디어 쿼리 |
| 뷰포트 | `<meta name="viewport">` 설정 |

---

[← 이전: 시각 효과](./09-visual-effects.md) | [다음: 밸런스 가이드 →](./11-balance.md)
