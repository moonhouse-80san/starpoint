# 게시글 별 평점 (starpoint) 1.5.2

게시글에 별모양 평점을 부여하는 모듈입니다. (V1 계열)

| 항목 | 내용 |
| --- | --- |
| 종류 | 라이믹스 모듈 (Rhymix 2.x) |
| 버전 | 1.5.2 (2026-01-26) |
| 설치 경로 | **`/modules/starpoint`** |
| 자료실 | https://moonhouse.co.kr/xemy/598200 |
| 적용 예 | https://moonhouse.co.kr/xemy |
| 저작자 | 얼음조각티 (기초 틀) · 80san (모듈화·디자인) |
| 라이선스 | GPL v2 |

> ⚠ **V2(`starpoint2`)와 같은 폴더를 씁니다.**
> 이 모듈과 게시글 별 평점 Ⅱ(V2, `starpoint2`)는 둘 다 `/modules/starpoint`에 설치되므로 **동시에 설치할 수 없습니다.** 하나만 고르세요.

## 두 버전 중 무엇을 쓸까

| 구분 | V1.5.2 (이 저장소) | V2 (`starpoint2`) |
| --- | --- | --- |
| 스킨 코드 수정 | 게시판 스킨의 `skin.xml`·`_read.html`에 코드 추가 필요 | **불필요** (관리자 설정에서 선택) |
| 게시판별 다른 색·형태 | 게시판마다 따로 지정 가능 | 공통 설정 |
| SketchBook5 MH 연동 | **V3.5 이상에서 잘 맞음** (특히 프로필 부분) | 지원 |
| PHP | 8.0 이상 | 8.4 기준 |

## 주요 기능

- 게시글마다 별 1~5개 평점, 평균 표시
- 스킨 4종: `simple`(기본), `default`, `black_simple`, `black_default`
- 평가 회원 출력: 전체 공개 / 관리자만 / 출력 안 함, 형태 Simple·Default·Simple+Default
- 본인 글은 평가할 수 없음
- 별 위에 마우스를 올리면 평가 점수 표시
- **V1.5.2 추가**: 평가 취소 버튼, 모듈 설정에 설치 메뉴얼, `vote_members.html`을 모듈 폴더로 이동

## 설치

1. 내려받은 모듈을 `/modules/starpoint` 에 업로드합니다. (관리자 설정 없음)
2. 적용할 게시판 **스킨 폴더**의 `skin.xml` 에 아래 코드를 추가합니다.
   (예: `/modules/board/skins/sketchbook5/skin.xml`)

   ![skin.xml 예시](https://github.com/user-attachments/assets/7790ba54-73b1-42ed-aa8b-54ccf958c6a4)

3. 같은 스킨 폴더의 `_read.html` 적당한 위치에 아래 코드를 추가합니다.

   ![\_read.html 예시](https://github.com/user-attachments/assets/67a5b52a-5ad1-4554-ac2b-09fc44e9b315)

4. 게시판 스킨 설정에서 **게시글 별 평점 모듈 사용**을 "모듈 설치"로 선택합니다.
5. 관리자 > 캐시파일 재생성.

> SketchBook5 계열이 아닌 스킨이면 `_read.html` 맨 위에 `{@ $mi = $module_info; }` 를 먼저 넣어야 합니다. `$module_info`로 쓰면 starpoint 모듈 설정을 읽으려 해서 제목 변경이 되지 않습니다.

## 주의 사항

- **V1.5 이전 버전에서 올라오면 게시판 설정을 다시 해야 합니다.** (기본 스킨이 Simple로 바뀌었습니다)
- V1.1 이하에서 올라온 사이트는 `rx_document_star` 테이블에 날짜 컬럼이 없어 DB 오류가 날 수 있습니다. 테이블을 삭제하고 다시 만들면 되지만 **기존 평가는 사라집니다.** 기존 평가를 지키려면 `/modules/starpoint/queries/insertStarRate.xml`에서 `regdate` 줄을 지우세요.
- 평점 스킨의 이미지 경로는 CSS 파일에서 지정합니다. HTML `<style>` 안에 넣으면 경로가 어긋납니다.
- **모듈을 설치하지 않은 상태에서 스킨 코드를 넣으면 DB 오류로 페이지가 열리지 않습니다.** 모듈 설치를 먼저 하세요.
- V2로 옮기려면 https://moonhouse.co.kr/xemy/601737 을 참고하세요.

## 관련 자료

- 게시글 별 평점 Ⅱ (V2): https://github.com/moonhouse-80san/starpoint2
- SketchBook5 MH 게시판 스킨: https://github.com/moonhouse-80san/SketchBook5_MH
