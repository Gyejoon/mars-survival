# 8. 오디오 설계

[← 목차로 돌아가기](./README.md)

---

## 8.1 사운드 엔진

- **기술**: Web Audio API
- **스타일**: 8비트 레트로 신시사이저
- **특징**: 실시간 파형 생성 (샘플 파일 없음)

---

## 8.2 파형 타입

| 파형 | 특징 | 용도 |
|------|------|------|
| Square | 날카롭고 8비트스러운 소리 | 총소리, 알림음 |
| Sawtooth | 거칠고 풍부한 소리 | 폭발, 중무기 |
| Triangle | 부드럽고 둥근 소리 | 피격음, 부드러운 효과 |
| Sine | 순수하고 깨끗한 소리 | 멜로디, 보조음 |

---

## 8.3 효과음 목록

| 이벤트 | 파형 | 주파수 | 지속시간 | 설명 |
|--------|------|--------|----------|------|
| 트루퍼 사격 | Square | 800→400Hz | 0.1초 | 고음에서 저음으로 스윕 |
| 중전차 포격 | Sawtooth | 150Hz | 0.2초 | 묵직한 저음 |
| 터렛 발사 | Square | 600Hz | 0.1초 | 중음역 발사음 |
| 피격 | Triangle | 300Hz | 0.05초 | 짧은 타격음 |
| 폭발 | Sawtooth | 100Hz | 0.3초 | 긴 감쇠의 저음 |
| 건설 완료 | Square | C-D-E | 0.3초 | 도-레-미 상승 |
| 업그레이드 | Square | C-E-G-C | 0.4초 | 도-미-솔-도 화음 |
| 웨이브 시작 | Square | 400→800Hz | 0.5초 | 경고 상승음 |
| 자원 부족 | Square | 200Hz | 0.2초 | 저음 경고 버저 |

---

## 8.4 사운드 엔진 구현

```javascript
class SoundEngine {
  constructor() {
    this.audioContext = new AudioContext();
  }

  playTone(frequency, duration, type = 'square') {
    const oscillator = this.audioContext.createOscillator();
    const gainNode = this.audioContext.createGain();

    oscillator.type = type;
    oscillator.frequency.setValueAtTime(frequency, this.audioContext.currentTime);

    gainNode.gain.setValueAtTime(0.3, this.audioContext.currentTime);
    gainNode.gain.exponentialRampToValueAtTime(0.01, this.audioContext.currentTime + duration);

    oscillator.connect(gainNode);
    gainNode.connect(this.audioContext.destination);

    oscillator.start();
    oscillator.stop(this.audioContext.currentTime + duration);
  }

  playShoot() {
    // 고음 → 저음 스윕
    this.playTone(800, 0.1, 'square');
  }

  playExplosion() {
    // 묵직한 폭발음
    this.playTone(100, 0.3, 'sawtooth');
  }

  playBuildComplete() {
    // 도-레-미 상승
    this.playTone(262, 0.1, 'square'); // C
    setTimeout(() => this.playTone(294, 0.1, 'square'), 100); // D
    setTimeout(() => this.playTone(330, 0.1, 'square'), 200); // E
  }
}
```

---

## 8.5 오디오 설정

| 설정 | 기본값 | 설명 |
|------|--------|------|
| 마스터 볼륨 | 0.3 | 전체 음량 (0~1) |
| 효과음 | ON | 효과음 활성화 |

---

[← 이전: UI/UX 설계](./07-ui-ux.md) | [다음: 시각 효과 →](./09-visual-effects.md)
