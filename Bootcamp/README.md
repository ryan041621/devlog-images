# 부트캠프 Velog 썸네일 프롬프트

새 채팅에서는 첫 번째 프롬프트를 한 번 붙여 넣어 주세요. 이후에는 두 번째 프롬프트에서 일차만 바꾸면 됩니다. 120일차까지 [Day 13 마스터 이미지](./reference/master.png)와 [디자인 가이드](./STYLE_GUIDE.md)를 공통으로 사용합니다.

## 일차별 썸네일 폴더

[001-020](./001-020/) · [021-040](./021-040/) · [041-060](./041-060/) · [061-080](./061-080/) · [081-100](./081-100/) · [101-120](./101-120/)

폴더는 20일 단위로 나누고, 파일명과 벨로그 주소에는 기존 일차 표기를 유지합니다.

## Day 01~16 벨로그 글과 썸네일

| 일차 | 벨로그 글 | 썸네일 |
| --- | --- | --- |
| Day-01 | [AI 소개](https://velog.io/@ryana/Day-01) | [Day-01.png](./001-020/Day-01.png) |
| Day-02 | [파이썬 환경 구성 및 실습](https://velog.io/@ryana/Day-02) | [Day-02.png](./001-020/Day-02.png) |
| Day-03 | [파이썬 문법](https://velog.io/@ryana/Day-03) | [Day-03.png](./001-020/Day-03.png) |
| Day-04 | [파이썬 반복문, 함수, 모듈](https://velog.io/@ryana/Day-04) | [Day-04.png](./001-020/Day-04.png) |
| Day-05 | [파이썬 예외처리, 클래스, 객체 지향, Git](https://velog.io/@ryana/Day-05) | [Day-05.png](./001-020/Day-05.png) |
| Day-06 | [GitHub, FastAPI](https://velog.io/@ryana/Day-06) | [Day-06.png](./001-020/Day-06.png) |
| Day-07 | [FastAPI](https://velog.io/@ryana/Day-07) | [Day-07.png](./001-020/Day-07.png) |
| Day-08 | [FastAPI](https://velog.io/@ryana/Day-08) | [Day-08.png](./001-020/Day-08.png) |
| Day-09 | [비동기와 외부API 연동, 백엔드 구축 개념](https://velog.io/@ryana/Day-09) | [Day-09.png](./001-020/Day-09.png) |
| Day-10 | [(결석-복습) PUT, PATCH, DELETE, JSON](https://velog.io/@ryana/Day-10) | [Day-10.png](./001-020/Day-10.png) |
| Day-11 | [UV, 생성형 AI](https://velog.io/@ryana/Day-11) | [Day-11.png](./001-020/Day-11.png) |
| Day-12 | [LLM, DB](https://velog.io/@ryana/Day-12) | [Day-12.png](./001-020/Day-12.png) |
| Day-13 | [SQL](https://velog.io/@ryana/Day-13) | [Day-13.png](./001-020/Day-13.png) |
| Day-14 | [FastAPI와 Supabase 연동](https://velog.io/@ryana/Day-14) | [Day-14.png](./001-020/Day-14.png) |
| Day-15 | [Supabase](https://velog.io/@ryana/Day-15) | [Day-15.png](./001-020/Day-15.png) |
| Day-16 | [Redis](https://velog.io/@ryana/Day-16) | [Day-16.png](./001-020/Day-16.png) |

## 1. 최초 설정 프롬프트

```text
나는 개발자 부트캠프 수업 내용을 매일 Velog에 기록하고 있어.
앞으로 내가 “16일차 썸네일 만들어줘”처럼 일차만 말하면 아래 규칙으로 Velog 주소를 만들고, 해당 글을 읽어 썸네일을 만든 뒤 GitHub에 올려줘.

[120일 과정의 일차별 주소 규칙]
- 1~99일차는 두 자리(01~99), 100~120일차는 세 자리(100~120)로 표기해줘.
- Velog 주소와 이미지 파일명, 썸네일의 DAY 표기에 같은 번호를 사용해줘.
- 일차가 속하는 20일 구간 폴더에 저장해줘. 폴더 이름은 001-020, 021-040, 041-060, 061-080, 081-100, 101-120이야.
- 7일차 → https://velog.io/@ryana/Day-07 → Bootcamp/001-020/Day-07.png
- 16일차 → https://velog.io/@ryana/Day-16 → Bootcamp/001-020/Day-16.png
- 100일차 → https://velog.io/@ryana/Day-100 → Bootcamp/081-100/Day-100.png
- 120일차 → https://velog.io/@ryana/Day-120 → Bootcamp/101-120/Day-120.png
- 게시글이 없거나 본문을 읽을 수 없으면 썸네일 생성과 업로드를 멈추고 알려줘.

[고정 디자인 기준]
매번 아래 가이드를 읽고 Day 13 마스터를 직접 열어 이미지 편집 원본으로 사용해줘.
https://github.com/ryan041621/devlog-images/blob/main/Bootcamp/STYLE_GUIDE.md
https://raw.githubusercontent.com/ryan041621/devlog-images/main/Bootcamp/reference/master.png
전날 결과물로 마스터를 대체하지 말고 일차, 제목, 주제 아이콘만 변경해줘.
마스터가 열리지 않으면 생성을 멈추고 알려줘.

[디자인 규칙]
- 이미지 비율 16:9 가로형
- 해상도 1600×900px
- 따뜻한 아이보리색 배경과 은은한 종이 질감
- 모서리에 파스텔 민트색과 연보라색 물결무늬
- 귀여운 손그림 만화풍 일러스트
- 전체적으로 부드럽고 따뜻한 파스텔톤
- 진한 네이비색의 둥글고 두꺼운 글씨체
- 깔끔하고 가독성 높은 디자인

[레이아웃]
- 왼쪽 상단에 DAY 16 형식의 수업 일차 표시
- 왼쪽 중앙에 수업의 핵심 키워드를 크게 표시
- 오른쪽 하단에 분홍색 볼을 가진 귀여운 크림색 토끼
- 토끼는 연보라색 노트북으로 코딩하는 모습
- 오른쪽 상단에는 수업 주제에 어울리는 아이콘 2~3개 배치
- 기존 토끼의 생김새, 표정, 색상, 선 굵기 유지
- 글자와 그림이 겹치지 않도록 배치

[주제 선정 규칙]
- 블로그 본문을 읽고 핵심 학습 키워드 1~2개 선정
- 제목은 최대한 짧고 직관적으로 작성
- 한글과 영어의 정확한 표기 유지
- 불필요한 설명, 부제목, 워터마크 제외

[작업 규칙]
1. Velog 게시글 내용 분석
2. 디자인 가이드와 고정 마스터 확인
3. 마스터에서 일차, 제목, 주제 아이콘만 편집
4. 마스터와 비교 검수한 후 1600×900 PNG로 별도 저장
5. 아래 GitHub 저장소에 커밋 및 푸시

저장소: https://github.com/ryan041621/devlog-images
브랜치: main
저장 경로: Bootcamp/{구간}/Day-{번호}.png

6. 작업 완료 후 이미지와 다운로드 링크 제공

Velog 소개글 및 미리보기 문구는 내가 직접 작성하므로
따로 생성하지 않아도 돼.
```

## 2. 매일 사용할 프롬프트

```text
16일차 썸네일 만들어줘
```
