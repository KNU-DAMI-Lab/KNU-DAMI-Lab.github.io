# DAMI Lab Homepage

https://knu-dami-lab.github.io

## 내용 수정하기 (HTML 몰라도 됨)
| 바꿀 것 | 파일 |
|---|---|
| 공지사항 (Home) | `_data/news.yml` |
| 구성원 (People) | `_data/people.yml` |
| 논문 (Publications) | `_data/publications.yml`, 블로그 글은 `_data/blog_posts.yml` |
| 갤러리 사진 | `_data/gallery.yml` + 사진은 `assets/images/gallery/` |
| 연구 분야 카드 / 연구 주제 태그 | `_data/research_areas.yml`, `_data/research_topics.yml` |
| 연락처, 메뉴, 로고, 대표 사진 | `_config.yml` |
| Contact 페이지 문구 | `contact.md` |
| 색·폰트 | `_sass/_tokens.scss` |

사진 경로를 비워 두면 회색 상자가 나오고, `assets/images/...` 경로를 적으면 사진이 들어갑니다.

## 반영하기
```
git add -A
git commit -m "무엇을 바꿨는지"
git push
```
1~2분 뒤 사이트에 반영됩니다 (Actions 탭에서 진행 확인).

## 로컬에서 미리보기
```
bundle install
bundle exec jekyll serve
```
→ http://localhost:4000
