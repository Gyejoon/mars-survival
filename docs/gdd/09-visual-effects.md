# 9. 시각 효과

[← 목차로 돌아가기](./README.md)

---

## 9.1 투사체 시스템

### 투사체 속성

| 속성 | 설명 |
|------|------|
| 시작 위치 | 발사 유닛/건물 위치 |
| 목표 위치 | 타겟 위치 |
| 속도 | 이동 속도 (px/tick) |
| 색상 | 유닛별 차별화 |

### 유닛별 투사체

| 유닛 | 색상 | 크기 | 속도 |
|------|------|------|------|
| 트루퍼 | 노란색 (#FFD700) | 4px | 빠름 |
| 중전차 | 빨간색 (#FF4444) | 8px | 보통 |
| 터렛 | 하늘색 (#00BFFF) | 6px | 빠름 |
| 스피터 | 녹색 (#00FF00) | 5px | 보통 |

### 투사체 로직

```javascript
function updateProjectile(projectile) {
  const dx = projectile.targetX - projectile.x;
  const dy = projectile.targetY - projectile.y;
  const distance = Math.sqrt(dx * dx + dy * dy);

  if (distance < projectile.speed) {
    // 타겟 도달 → 데미지 적용 & 제거
    applyDamage(projectile.target, projectile.damage);
    removeProjectile(projectile);
  } else {
    // 이동
    projectile.x += (dx / distance) * projectile.speed;
    projectile.y += (dy / distance) * projectile.speed;
  }
}
```

---

## 9.2 폭발 이펙트

### 트리거 조건
- 적 유닛 사망 시
- 건물 파괴 시

### 폭발 애니메이션

```css
@keyframes explosion {
  0% {
    transform: scale(0);
    opacity: 1;
  }
  50% {
    transform: scale(1.5);
    opacity: 0.8;
  }
  100% {
    transform: scale(2);
    opacity: 0;
  }
}

.explosion {
  animation: explosion 0.3s ease-out forwards;
}
```

### 폭발 크기

| 적 유형 | 폭발 크기 |
|---------|----------|
| 스워머 | 20px |
| 스피터 | 30px |
| 타이탄 | 50px |

---

## 9.3 플로팅 텍스트

### 용도
- 데미지 표시 (빨간색)
- 자원 획득 표시 (노란색)
- 치유량 표시 (녹색)

### 애니메이션

```css
@keyframes floatUp {
  0% {
    transform: translateY(0);
    opacity: 1;
  }
  100% {
    transform: translateY(-30px);
    opacity: 0;
  }
}

.floating-text {
  position: absolute;
  font-weight: bold;
  animation: floatUp 1s ease-out forwards;
  pointer-events: none;
}

.damage-text {
  color: #FF4444;
}

.resource-text {
  color: #FFD700;
}
```

---

## 9.4 건설 진행바

### 표시 위치
- 건설 중인 건물 상단

### 구현

```css
.build-progress {
  position: absolute;
  width: 40px;
  height: 6px;
  background: #333;
  border-radius: 3px;
}

.build-progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #00FF00, #88FF88);
  border-radius: 3px;
  transition: width 0.1s linear;
}
```

---

## 9.5 상태 표시기

### 체력바

| 대상 | 위치 | 크기 | 색상 |
|------|------|------|------|
| 건물 | 상단 | 40x6px | 녹색→노란색→빨간색 |
| 아군 유닛 | 상단 | 20x4px | 녹색→노란색→빨간색 |
| 적 유닛 | 상단 | 20x4px | 빨간색 |

### 체력바 색상 로직

```javascript
function getHealthColor(currentHP, maxHP) {
  const ratio = currentHP / maxHP;
  if (ratio > 0.6) return '#00FF00'; // 녹색
  if (ratio > 0.3) return '#FFFF00'; // 노란색
  return '#FF0000'; // 빨간색
}
```

---

## 9.6 선택 표시

### 배치 모드 하이라이트
- 선택된 건물/유닛 버튼: 테두리 강조
- 마우스 호버 위치: 반투명 프리뷰

---

[← 이전: 오디오 설계](./08-audio.md) | [다음: 기술 사양 →](./10-technical.md)
