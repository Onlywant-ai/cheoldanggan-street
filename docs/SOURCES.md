# 비 갠 성안길 · 자료와 출처

[장면 소개로 돌아가기](../README.md)

## 바탕 장면과 새 작업

- 바탕은 같은 계정의 [청주 용두사지 철당간 앞에서](https://github.com/onlywant-ai/cheongju-cheoldanggan/tree/7cd21746ab096f114712168b014f74301768f93e)입니다. 기존 철당간, 광장과 도로, 건물, 식생, 보행 범위와 광원 자료를 사용했습니다. [바탕 장면의 출처 기록](https://github.com/onlywant-ai/cheongju-cheoldanggan/blob/7cd21746ab096f114712168b014f74301768f93e/docs/SOURCES.md)도 함께 확인하세요.
- 이번 버전은 현수막과 고정 장치, 입체 간판, 상점 진열과 소품을 새로 모델링했습니다. 서점과 카페, 사진관, 안경점, 통신점 등의 이름과 인쇄물은 장면 연출을 위한 창작물입니다. 철거 예정이라는 문구도 지금의 현장 상태를 안내하지 않습니다.
- 인쇄물에 들어간 풍경과 인물, 커피와 빵, 국수와 만두 등 메뉴 사진, 책과 천, 가죽, 휴대폰 등의 그림은 OpenAI 이미지 생성 도구로 이번 작업에서 제작했습니다. 출력물에 상호와 한글 문구를 별도로 조판했습니다. 실제 매장 광고, 로드뷰 화면과 사진 자료를 게임 텍스처로 복사하지 않았습니다.
- 광장 네 귀퉁이에는 서점과 제면소, 게시판, 옷가게와 음식점의 진열과 조명을 더했습니다. 간판, 식탁, 메뉴판, 진열대와 골목 가구는 웹 장면을 위해 모델링했습니다. 기존 가로수 줄기는 이음새를 정리하고, 옷걸이에 걸린 의류 71벌은 옷마다 소매와 밑단의 길이를 조정했습니다. 먼 건물의 윤곽에도 아래의 건물 자료를 참고했습니다.
- 이동하는 시점에 맞춘 반사, 바람에 움직이는 현수막, 상가 비교와 화면 구성을 추가했습니다. 로딩 그림과 소개 이미지 모두 이 웹 장면에서 직접 렌더링했습니다. 바람과 발소리, 새소리 등은 Web Audio로 합성합니다. 외부 녹음, 음원 파일은 포함하지 않습니다.

## 유산의 형태와 글씨

- [국가유산청의 청주 용두사지 철당간 해설](https://my.heritage.go.kr/public/commentary/culSelectDetail.do?ccbaAsno=0000410000000&ccbaCtcd=33&ccbaKdcd=11&menuId=03)을 참고해 안내판에 고려 광종 13년인 962년의 건립 기록과 철통 20개, 아래에서 세 번째 철통에 남은 글을 소개했습니다.
- [한국민족문화대백과사전의 청주 용두사지 철당간](https://encykorea.aks.ac.kr/Article/E0039446)을 참고해 안내 도해에 12.7m를 표시했습니다. 장면에서 철통의 전체 높이는 낮춰진 기단 안쪽의 하단부터 약 12.7m입니다.
- [국사편찬위원회 고려시대 사료의 용두사철당기 판독문](https://db.history.go.kr/goryeo/gskoCompareViewer.do?levelId=gsko_003_0280)에서 표제와 날짜, 주조를 나타내는 구절을 발췌했습니다. 기존 모델에 있던 모의 글자 질감을 교체했습니다. 서체와 배치는 시각화를 위해 조판했으며 실제 명문 전체를 복원한 탁본이 아닙니다.
- 안내판 본문과 단면 도해는 이번 장면을 위해 작성했습니다. 재조판한 안내판과 명문 마스크를 사용합니다.

## 청주 광장 자료

- **건물 윤곽과 높이**는 국토교통부 GIS건물통합정보를 바탕으로 했습니다. 제작 기록상 [브이월드](https://www.vworld.kr/)의 충청북도 자료를 2026년 12월 9일 기준으로 사용했습니다. 출처를 표시하고, 광장 중심의 상대 좌표로 옮겨 건물 형태를 단순화했습니다. [공공데이터포털의 자료 안내](https://www.data.go.kr/data/15083092/fileData.do)와 [공공누리 제1유형](https://www.kogl.or.kr/info/licenseType1.do)을 참고하세요.
- **도로와 공원**에는 [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright)의 자료를 사용했습니다. 원자료의 이용 조건은 ODbL입니다. 장면의 바닥과 주변 경관에 맞춰 형태를 편집했습니다. [게임과 시뮬레이션의 표시 지침](https://osmfoundation.org/wiki/Licence/Attribution_Guidelines#Computer_games_and_simulations)도 참고하세요.
- 창호와 상점 내부, 소품은 기존 청주 작업에서 직접 모델링한 요소를 편집했습니다. 간판, 배너, 메뉴, 실내 안내의 상호와 광고는 이 장면을 위해 다시 만들었습니다. 주변 가게의 실제 입점 상태를 안내하지 않습니다.
- 모델링에 참고한 현장 사진과 지리정보 원본은 이 웹 실행본에 포함하지 않았습니다.

## 나무와 식물

기존 광장의 나무는 자체 제작한 가지를 바탕으로 솔잎과 수피, 접힌 활엽수 잎을 생성한 모델입니다. 카페 주변 화분의 표면에 작은 나무껍질과 자갈을 더하고 가게 앞 단차에 낙엽을 모아 놓았습니다.

## 재질과 구현

- 하늘은 [Poly Haven의 Kloofendal 48d Partly Cloudy (Pure Sky)](https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky) HDRI를 사용하고 밝기와 방향을 조정했습니다.
- 기존 모델 재질의 [Poly Haven](https://polyhaven.com/textures) [CC0](https://polyhaven.com/license) 출처 목록은 아래와 같습니다. 실시간 버전은 필요한 일부 맵을 골라 크기를 조절하고 WebP로 변환했습니다.
  - `asphalt_04`, `beige_wall_001`, `brown_brick_02`, `concrete_pavement_02`, `concrete_pavers_02`, `concrete_tile_facade`, `concrete_wall_008`, `factory_brick`, `granite_tile_03`
  - `rust_coarse_01`, `rock_boulder_dry`, `concrete_floor_02`, `pine_bark`, `trident_maple_bark`, `stone_wall_04`, `wood_planks_grey`, `concrete_floor_worn_001`, `grey_roof_tiles`, `corrugated_iron_02`
- 기존 광장의 형상과 간접광은 원작의 절차적 생성 도구 및 사전 계산 자료를 사용했습니다.
- 실시간 렌더링은 [Three.js](https://threejs.org/) 0.187.0과 직접 작성한 GLSL 셰이더를 사용합니다. [Three.js MIT 라이선스](../THREE-LICENSE.txt)는 프로젝트와 실행 파일에 포함했습니다.

- 간판의 입체 글자와 인쇄물에는 Noto Sans KR, Noto Serif KR 등을 사용했습니다. [OFL 문답](https://openfontlicense.org/ofl-faq/)과 [Windows 글꼴 사용 안내](https://learn.microsoft.com/en-us/typography/fonts/font-faq)를 참고했습니다. 완성된 글자 모양과 정적 그림을 담았고 글꼴 파일은 배포하지 않습니다.

## 자료를 사용할 때

프로젝트 전체에 일괄 적용되는 별도 오픈소스 라이선스는 없습니다. 각 외부 자료에는 위 이용 조건이 적용됩니다. 저장소 공개와 재사용 허락의 범위는 [GitHub의 라이선스 안내](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)를 참고하세요. 장면이나 영상을 소개할 때는 자료 제공자와 이 문서로 연결되는 출처를 함께 남겨 주세요.

> 청주 용두사지 철당간 앞에서 · 국토교통부 GIS건물통합정보(브이월드) 가공 · [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · [자료 출처](https://github.com/onlywant-ai/cheoldanggan-street/blob/main/docs/SOURCES.md)
