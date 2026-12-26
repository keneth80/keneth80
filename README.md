# Kenneth Kang

**AI로 서비스를 만드는 19년 차 개발자입니다.** 대량의 데이터에서 중요한 변화를 놓치지 않도록 시각화 도구를 설계합니다.

TypeScript로 차트 엔진 **KChart**를 만들고, 이를 **Grafana 패널**로 확장해 운영 대시보드에서 사용할 수 있도록 공개했습니다.

[차트 직접 실행하기](https://k-chart-playground.vercel.app/) · [Grafana 공식 카탈로그](https://grafana.com/grafana/plugins/keneth80-kchart-panel/) · [npm 패키지](https://www.npmjs.com/package/@keneth80/k-chart)

## [KChart](https://github.com/keneth80/k-chart) · 대용량 데이터 시각화

- **렌더링 설계** · SVG, Canvas, WebGL이 같은 축과 좌표계를 공유합니다. 한 차트 안에서도 데이터 밀도와 상호작용 방식에 따라 시리즈별로 렌더러를 선택할 수 있습니다.
- **실시간 성능** · 짧은 급등도 보이도록 픽셀 열마다 최솟값과 최댓값을 남기는 다운샘플링을 구현했습니다. 선 차트의 OffscreenCanvas 워커가 입력 속도를 따라가지 못할 때는 대기열에 최신 프레임 한 장만 남깁니다.
- **AI 연동** · 모델이 작성한 코드를 실행하는 대신, 차트 설계안을 JSON으로 받습니다. [검증 모듈](https://github.com/keneth80/k-chart/blob/main/src/ai/validate-plan.ts)이 데이터 필드와 렌더러, 옵션의 조합을 확인한 뒤에만 차트 설정으로 변환합니다.

## [KChart Panel for Grafana](https://github.com/keneth80/k-chart-grafana-panel) · 모니터링 대시보드

- **지표 비교** · 여러 쿼리의 결과를 같은 시각끼리 묶습니다. 시계열 선 차트의 범례에 표시하는 최근 유효값·최댓값·평균은 다운샘플링 전 원본에서 계산합니다.
- **상태 유지와 복구** · 자동 새로고침 때 사용자가 숨긴 시리즈를 유지합니다. 선·산점도 차트에서 WebGL 컨텍스트가 손실되면 Canvas로 전환합니다.

### 응답 시간이 급등한 순간, 요청 수도 늘었을까?

두 그래프를 오가며 시간을 맞출 필요 없이, Grafana의 기본 시계열 패널에 마우스를 올리면 KChart도 같은 시각을 가리킵니다. 공유 툴팁을 켜면 그 시각에 가장 가까운 관측값까지 표시합니다.

이를 위해 KChart에는 X축 값으로 툴팁을 여는 `showTooltipAtX()`를 추가하고, Grafana 이벤트는 패널에서만 처리하도록 설계했습니다. 덕분에 다른 서비스에서도 같은 API로 차트 간 툴팁을 동기화할 수 있습니다.

[커서 동기화 코드](https://github.com/keneth80/k-chart-grafana-panel/blob/main/src/kchart/sharedCursor.ts) · [양방향 커서 동기화 테스트](https://github.com/keneth80/k-chart-grafana-panel/blob/main/tests/panel.spec.ts)
