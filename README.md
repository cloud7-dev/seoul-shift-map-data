# 서울 드라이브 | Seoul Drive

[서울 드라이브](https://www.roblox.com/games/71657221899703) V1.1.0에서 사용하는 가공 지도 데이터입니다. 2026년 12월 30일에 빌드에 들어간 JSON 9개를 대조했습니다. 게임용으로 지면을 평탄화하고, 차로 폭과 교차로 연결을 조정하고, 일부 건물 높이와 교통시설 위치를 추정했습니다. 실제 운전이나 측량에 사용할 수 없습니다.

[지도 자료 내려받기](https://github.com/cloud7-dev/seoul-shift-map-data/archive/refs/heads/main.zip) · [파일별 SHA-256](SHA256SUMS.txt)

## 데이터

| 파일 | 포함 내용 |
| --- | --- |
| [metric/route.json](metric/route.json) | 여의도에서 강남을 거쳐 판교로 이어지는 노선과 노드 |
| [metric/course.json](metric/course.json) | 게임 좌표로 변환한 중심선 및 누적 거리 |
| [metric/scenery.json](metric/scenery.json) | 도로 주변 건물 외곽과 경관을 담은 타일 |
| [gangnam-gis.json](gangnam-gis.json) | 강남역 일대의 건물, 차로, 도로와 출입구 |
| [여의도](map81/Yeouido.json) · [판교](map81/Pangyo.json) | 도로, 건물과 지역별 좌표 변환 정보 |
| [여의도 지표면](map81/Yeouido-surface.json) · [판교 지표면](map81/Pangyo-surface.json) | 보도, 지표면, 하천과 녹지 |
| [map81/facilities.json](map81/facilities.json) | 신호등, 안전표지와 게임용 정지선 배치 |

## 출처와 이용 조건

© [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). OpenStreetMap 기반의 가공 데이터베이스는 [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/)으로 제공합니다. [Geofabrik 대한민국 추출본](https://download.geofabrik.de/asia/south-korea.html)에서 필요한 도로와 건물 외곽을 추리고 게임 좌표로 변환했습니다. 개별 자료의 출처와 이용 조건을 유지합니다.

- 국토교통부 [브이월드 GIS건물통합정보](https://www.data.go.kr/data/15083092/fileData.do) · [공공누리 제1유형](https://www.kogl.or.kr/info/licenseType1.do). 강남 구간의 높이는 [dohoon84의 강남역 지도 타일](https://github.com/dohoon84/bumpinto-world/tree/161f5b97d06990c38d580707c4fafc8e0c290bab/public/corridor/gangnam)과 층수 등을 활용했습니다.
- [ddangkong의 Dusk Sky 서울 수도권 3D 지도](https://huggingface.co/datasets/ddangkong/dusk-sky-seoul-map) · ODbL. OpenStreetMap 기여자, Overture Maps Foundation, AWS Terrain Tiles를 원출처로 하는 지표면, 높이, 시설 정보를 추출해 단순화했습니다.
- 서울특별시 열린데이터광장 [신호등](https://data.seoul.go.kr/dataList/OA-15546/A/1/datasetView.do)과 [안전표지](https://data.seoul.go.kr/dataList/OA-15540/A/1/datasetView.do). 각각 2023년 6월 23일과 2026년 2월 13일 자료의 위치·유형을 도로에 맞춰 변환했습니다. 판교의 신호등 일부는 OpenStreetMap 교차로 정보를 바탕으로 추정했습니다.

## Map data for Seoul Drive

This repository provides the machine-readable map data used to build Seoul Drive V1.1.0. The OpenStreetMap-derived database is available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Download the [ZIP archive](https://github.com/cloud7-dev/seoul-shift-map-data/archive/refs/heads/main.zip) at no cost. The data includes adjustments to road widths, geometry, heights and traffic signals for gameplay. It is unsuitable for navigation.
