# Writing brief: 온브리드 자산관리 시스템 도입

You write one post.md per platform folder below, in the user's own voice, from this source only. Then run `build`.
First fill editorial-brief.md (run `brief`): who reads this, what it is for, the claims you must keep, what may be public, and the one next action. Every post follows it.

## Rules
- Only what is in the source. No number, result, price, date or promise that is not in source/source.txt. `check` fails on numbers it cannot find there.
- The user's voice, not an AI's: read the voice sheet (none given; write plainly, first person, spoken). No phrases from banned.json.
- No emoji, no corner brackets, no long dash (em dash). Use commas, periods, colons.
- Every post has pictures, made from real material only: frames of the user's video, quote cards with their exact words, stat cards with numbers from the source, simple step diagrams, their own page. Never a made-up person, screenshot or number.
- Nothing is posted by writing. Posting is a separate step the user starts.

## Pictures (one line each, where the picture goes)
- `[image: frame 03:12]` a sharp frame from the video near 03:12 (this source has no video, so do not use frames). Add a "caption" to put a line under it.
- `[image: quote "exact words from source.txt" 03:12]` a quote card
- `[image: stat "15" "what the number is" 11:49]` a number card (the number must be in the source)
- `[image: title "headline" "small line"]` a cover
- `[image: steps "one" "two" "three"]` a simple diagram
- `[image: page https://their.site "caption"]` a screenshot of the user's own page (a local page only from this run folder)
- `[image: file their-photo.jpg "caption"]` the user's own picture (it must be in this run folder: give it with --files when you start)

## Platforms
### Threads (threads/post.md)
- A thread: posts separated by a line with only ---. Each post up to 500 characters, up to 10 pictures, 10 posts at most.
- Picture size 1080x1350 (4:5). Language: ko.
- Short spoken lines. The first post is the hook and has the best image. One idea per post in the chain. A link, if any, goes in the last post.
- First line: about 60 characters show before "more". Put the point there.
### Naver blog (naver/post.md)
- An article: "# Title", "## Heading" sections, a picture between paragraphs (at least 3), 800+ characters, "tags: a, b" at the end (up to 30).
- Picture size 1600x900 (16:9). Language: ko.
- Long form. A clear title with the search words. Short paragraphs with a heading every few paragraphs, a picture between paragraphs. Tags at the end.
- Add a line "keyword: <search words>" (not posted). Title 12 to 40 characters with the words near the front; the words once in the first paragraph and in one heading.
### X (x/post.md)
- A thread: posts separated by a line with only ---. Each post up to 280 weighted characters (Korean letters count 2, a link 23), up to 4 pictures, 8 posts at most.
- Picture size 1600x900 (16:9). Language: ko.
- Very short. Korean letters count 2 and every link counts 23 (weighted length), so a Korean post holds about 140 letters.
- First line: about 70 characters show before "more". Put the point there.
### LinkedIn (linkedin/post.md)
- One post up to 3000 characters, pictures in [image: ...] lines, up to 3 hashtags in "tags:".
- Picture size 1200x1200 (1:1). Language: en.
- First person, plain, a little more work-like. The first two lines show before 'see more', so the point goes there.
- First line: about 150 characters show before "more". Put the point there.
### Instagram (instagram/post.md)
- Slides = the [image: ...] lines in order (up to 20). Caption up to 2200 characters. Up to 5 hashtags in "tags:".
- Picture size 1080x1350 (4:5). Language: ko.
- The pictures carry the post: slide 1 is the hook, the last slide says what to do. The caption is short; the first line shows in the feed.
- First line: about 60 characters show before "more". Put the point there.

## Research
This post is built from a research folder: C:\GITHUB\ONBRID\sns_writer\out\20261202_온브리드-자산관리-시스템-도입-research
- Read its facts.md (every fact has its source id) and research.html. Use only those facts and the source texts in source/source.txt.
- You may mark where a fact came from with [S1] in the text (it shows as [1]). Articles and newsletters end with "## 출처" (or "## Sources"): one line per source you used, title, site, date, link. Link nothing you did not read.
- Sources: S1 ONBRID | 자산관리 시스템 전문기업 (onbrid.com) https://www.onbrid.com/; S2 ONBRID | 자산관리 시스템 전문기업 (onbrid.com) https://www.onbrid.com/; S3 RFID 자산관리시스템·RFID 물품관리시스템 | (주)온브리드 (onbrid.com) https://www.onbrid.com/solutions/rfid-asset-management; S4 자산관리시스템 | Docu (docugroup.kr) https://www.docugroup.kr/asset.html; S5 유스엠(주) | 고객지원 - [구축사례] 포시즌 호텔 서울, RFID 고정자산관리 시스템 구축 및 재물조사용역 실시 완료_2016 (ussm.co.kr) https://www.ussm.co.kr/notice/view?noticeId=38

## Source
research. Full text with times: source/source.txt (214 lines).
