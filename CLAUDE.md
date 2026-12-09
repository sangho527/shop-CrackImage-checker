# CLAUDE.md — 쇼핑몰 깨진 이미지 검사기 (Shop Image Checker)

> 이 파일은 Claude Code가 이 폴더에서 시작할 때 자동으로 읽습니다.
> 사용자는 비개발자입니다. **답은 한국어로, 결과부터 짧게.** 사용자가 무엇을 하면 되는지를 먼저 말해 주세요.

## 1. 이 도구는

- 카페24 자사몰(vivacious.kr, avandress.com 등)의 모든 상품 페이지를 돌며 **깨진 상품 이미지**(엑박, 404, 잘린 파일, 0바이트, 서버 만료 등)를 찾아 엑셀로 정리
- 배포: `ShopImageChecker.exe` — main에 코드가 push되면 GitHub Actions가 빌드해 **Releases**에 올림 (파이썬 설치 불필요)
- 현재 버전: **v1.3** (2026-10-29), 완료 상태. 전체 설명·버전별 수정 내역은 `README.md`

## 2. 파일 구성

| 파일 | 내용 |
|---|---|
| `shop_image_check.py` | 검사 엔진 (상품 수집 → 이미지 내려받아 끝까지 디코딩 → 엑셀) |
| `image_checker_app.py` | 화면(GUI) 프로그램 |
| `build_exe.bat` | exe 직접 빌드 (Microsoft Store 가짜 python 감지 포함) |
| `run_check.bat` | 명령어 버전 더블클릭 실행 |
| `generic_image_checker.py` | 카페24 아닌 일반 사이트용 (CSV·HTML 리포트) |
| `docs/사용방법.txt` | 팀원 배포용 설명서 |
| `.github/workflows/build-exe.yml` | `shop_image_check.py`, `image_checker_app.py`, `requirements.txt`, 워크플로 파일이 바뀌어 main에 push되면 빌드 (README만 바뀌면 빌드 안 함) |

## 3. 실행

```bat
pip install -r requirements.txt
python shop_image_check.py https://vivacious.kr/                  REM 전체
python shop_image_check.py "<상품 링크>"                           REM 상품 1개
python shop_image_check.py https://vivacious.kr/ --limit 30       REM 시험 30개
python image_checker_app.py                                       REM 화면 버전
```
옵션: `--workers`(기본 6, 서버 부담 시 낮춤), `--delay`(기본 0.2초), `--out`

## 4. 꼭 지킬 것

- 검사는 **읽기만** 함. 쇼핑몰 관리자 화면을 수정하는 기능을 넣을 때는 "이 상품에 이 파일을 올리겠다" 목록을 먼저 보여 주고 확인받은 뒤 실행 (README 6장 계획).
- 늦게 불러오는 이미지(`ec-data-src`, `data-src`)까지 수집, 아이콘·배너·추천상품 썸네일은 제외.
- '하단 회색 띠'(잘린 채 재저장된 이미지)는 의심 표시일 뿐 — 최종 판단은 사람.
- 버전을 올리면 README 8장 수정 내역에 **왜 / 어떻게**를 나눠 최신이 위로 오게 적음.
- 커밋은 main에 바로 올려 왔음.

## 5. 앞으로 (README 6장)

1. **정기 자동 검수 (1주일 / 1달)**: 깨진 이미지가 있을 때만 알림, 지난 검사 대비 새로 깨진 것만 표시. GitHub Actions 예약 실행 vs 윈도우 작업 스케줄러 검토.
2. **깨진 이미지 자동 교체**: 주소 만료 이미지는 상세설명 주소만 교체, 누락·손상은 원본 폴더에서 찾아 재업로드 (파일 이름에 상품번호 규칙 필요).
3. 카페24 개발자 API vs 관리자 화면 자동 조작 검토.
