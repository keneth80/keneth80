# Kenneth Kang

**AI로 서비스를 만드는 19년 차 개발자입니다.** 대량의 데이터에서 중요한 변화를 놓치지 않도록 시각화 도구를 설계합니다.

TypeScript로 차트 엔진 **KChart**를 만들고, 이를 **Grafana 패널**로 확장해 운영 대시보드에서 사용할 수 있도록 공개했습니다.

**[KChart · Grafana 기술 포트폴리오 보기 (PDF, 4쪽)](https://github.com/keneth80/keneth80/blob/main/portfolio/Kenneth-Kang-KChart.pdf)** · [PDF 다운로드](https://raw.githubusercontent.com/keneth80/keneth80/main/portfolio/Kenneth-Kang-KChart.pdf)

<details>
<summary>프로필에서 4쪽 모두 펼쳐 보기 · 아키텍처, 직접 구현한 기능, 검증 결과와 실행 화면</summary>

![1쪽 · KChart 렌더링 구조와 100만 점 시계열의 극값 보존 검증](https://raw.githubusercontent.com/keneth80/keneth80/main/portfolio/page-1.png)

![2쪽 · Playground 운영 대시보드와 지구본에서 세계지도로 전환하는 예제](https://raw.githubusercontent.com/keneth80/keneth80/main/portfolio/page-2.png)

![3쪽 · Grafana SDK 13.1.3 기반 패널 아키텍처와 하위 호환성 검증](https://raw.githubusercontent.com/keneth80/keneth80/main/portfolio/page-3.png)

![4쪽 · Grafana 대시보드의 범례 요약과 공유 툴팁 실행 화면](https://raw.githubusercontent.com/keneth80/keneth80/main/portfolio/page-4.png)

</details>

[차트 직접 실행하기](https://k-chart-playground.vercel.app/) · [Grafana 공식 카탈로그](https://grafana.com/grafana/plugins/keneth80-kchart-panel/) · [npm 패키지](https://www.npmjs.com/package/@keneth80/k-chart)

## [KChart](https://github.com/keneth80/k-chart) · 대용량 데이터 시각화

[![KChart Playground의 운영 대시보드에서 WebGL 사용률 선, Canvas 기준선, SVG 장애 마커를 한 시간축에 표시한 모습](https://raw.githubusercontent.com/keneth80/keneth80/main/portfolio/playground.png)](https://k-chart-playground.vercel.app/)

- **렌더링 설계** · SVG, Canvas, WebGL이 같은 축과 좌표계를 공유합니다. 한 차트 안에서도 데이터 밀도와 상호작용 방식에 따라 시리즈별로 렌더러를 선택할 수 있습니다.
- **실시간 성능** · 짧은 급등도 보이도록 픽셀 열마다 최솟값과 최댓값을 남기는 다운샘플링을 구현했습니다. 선 차트의 OffscreenCanvas 워커가 입력 속도를 따라가지 못할 때는 대기열에 최신 프레임 한 장만 남깁니다.
- **AI 연동** · 모델이 작성한 코드를 실행하는 대신, 차트 설계안을 JSON으로 받습니다. [검증 모듈](https://github.com/keneth80/k-chart/blob/main/src/ai/validate-plan.ts)이 데이터 필드와 렌더러, 옵션의 조합을 확인한 뒤에만 차트 설정으로 변환합니다.

## [KChart Panel for Grafana](https://github.com/keneth80/k-chart-grafana-panel) · 모니터링 대시보드

[Grafana SDK 13.1.3](https://github.com/keneth80/k-chart-grafana-panel/blob/v1.1.3/package-lock.json)으로 개발한 KChart Panel v1.1.3은 **Grafana 12.3.0 이상**을 지원합니다.

- **하위 호환성** · [v1.1.3 릴리즈 검증](https://github.com/keneth80/k-chart-grafana-panel/actions/runs/48954659615)에서 Grafana 12.3.0에 플러그인을 설치하고 패널이 정상적으로 그려지는지 확인했습니다. Grafana 13.1.1에서는 편집·상호작용·오류 복구·데이터 링크를 포함한 전체 E2E 테스트를 통과했습니다.
- **회귀 테스트** · 릴리즈와 별도로 [Grafana 6개 환경의 CI](https://github.com/keneth80/k-chart-grafana-panel/actions/runs/52039228097)에서 Playwright E2E 테스트를 통과했습니다. 검증 대상은 12.3.11, 12.4.18, 13.1.13, 13.3.4, 13.4.1과 nightly입니다.
- **지표 비교** · 여러 쿼리의 결과를 같은 시각끼리 묶습니다. 시계열 선 차트의 범례에 표시하는 최근 유효값·최댓값·평균은 다운샘플링 전 원본에서 계산합니다.
- **상태 유지와 복구** · 자동 새로고침 때 사용자가 숨긴 시리즈를 유지합니다. 선·산점도 차트에서 WebGL 컨텍스트가 손실되면 Canvas로 전환합니다.

### 응답 시간이 급등한 순간, 요청 수도 늘었을까?

두 그래프를 오가며 시간을 맞출 필요 없이, Grafana의 기본 시계열 패널에 마우스를 올리면 KChart도 같은 시각을 가리킵니다. 공유 툴팁을 켜면 그 시각에 가장 가까운 관측값까지 표시합니다.

![Grafana 테스트 데이터로 공유 툴팁을 실행한 화면. 06:00에 왼쪽 기본 패널은 50건, 오른쪽 KChart는 75건을 표시합니다.](https://raw.githubusercontent.com/keneth80/keneth80/main/portfolio/shared-tooltip.png)

이를 위해 KChart에는 X축 값으로 툴팁을 여는 `showTooltipAtX()`를 추가하고, Grafana 이벤트는 패널에서만 처리하도록 설계했습니다. 덕분에 다른 서비스에서도 같은 API로 차트 간 툴팁을 동기화할 수 있습니다.

[커서 동기화 코드](https://github.com/keneth80/k-chart-grafana-panel/blob/main/src/kchart/sharedCursor.ts) · [양방향 커서 동기화 테스트](https://github.com/keneth80/k-chart-grafana-panel/blob/main/tests/panel.spec.ts)
