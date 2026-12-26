무지개교회 · DTS 성경과 찬송 (v1.1 · 2026-12-26)
================================================
정적 PWA(Progressive Web App)입니다. 이 폴더를 그대로 아무 정적 호스팅(https)에 올리면 바로 동작합니다.

[폴더 구성]
- index.html             앱 본체 (성경 37장 · 찰리 커크 말씀 16편 · 예배·주보 · 찬송·악보 9곡 · 내 노트)
- manifest.webmanifest   홈 화면 설치 정보 (이름·색·아이콘, theme #234E3F / bg #FAF8F3)
- sw.js                  서비스 워커 — 첫 방문 뒤 인터넷 없이도 열림
- icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon-180.png
- scores/h173.png, h115.png, h109.png, h122.png, h305.png, h310.png, h412.png, h545.png, h542.png  (찬송 악보 9장)
- qa_mobile.png, qa_sheet.png, qa_bulletin.png, qa_bulletin_full.png   검증용 스크린샷

[2026-12-26 주보 업그레이드 (v1.1)]
- 첫 화면(성경 탭) 맨 위에 ‘⛪ 무지개교회 이번 주 말씀 · 주보’ 카드를 두었습니다.
  · 이번 주 말씀: 성도는 반드시 성령의 지시를 받게 된다 (누가복음 2:25–26) — 개역한글 본문 그대로, 버튼을 누르면 성경 누가복음 2장 25절로 이동합니다.
  · 예배 탭에는 주보 전문이 있습니다: 공과나눔 6단계(Welcome·Worship·Word·Witness·Work·다과),
    우리들의 기도제목 4개(체크하면 이 기기에 저장), 교회 소식·예배 시간표·교회 연락처.
- 머리띠에 교회 표어를 두고, 7색 무지개 아치 헤어라인(로즈·황동·이끼·세이지·청록·안개하늘·연보라)을 더했습니다. 남색·주황은 쓰지 않았습니다.
- 찬송 173장(새찬송가 184장) 〈불길 같은 성신여〉를 찬송 탭 맨 앞에 더했습니다 (가사·악보·유튜브 링크).
- 주보에 있던 예물 명단·목장 보고·성도/교역자/청년 이름은 개인정보 보호를 위해 싣지 않았습니다. 담임목사(신순심)와 교회 연락처·예배 안내만 담았습니다.

[올리는 방법 예시]
1) GitHub Pages : github.com 에서 새 저장소(예: rainbow-church-bible) → 이 폴더의 내용을 그대로 업로드(맨 위에 index.html) → Settings → Pages → Branch: main / (root) → Save
   → https://<아이디>.github.io/rainbow-church-bible/ 주소 생성
2) Cloudflare Pages : dash.cloudflare.com → Workers & Pages → Create → Pages → Upload assets → 이 폴더를 통째로 끌어다 놓기
3) Netlify Drop : app.netlify.com/drop 에 이 폴더를 끌어다 놓기
※ 주소가 https 여야 ‘홈 화면 설치’와 ‘오프라인 캐시’가 동작합니다. (localhost 테스트는 http도 가능)

[성도에게 안내할 말]
- 안드로이드 크롬 / 삼성 인터넷 : 메뉴(⋮ 또는 ≡) → ‘앱 설치’ 또는 ‘홈 화면에 추가’
- 아이폰 사파리 : 아래 공유 버튼(□↑) → ‘홈 화면에 추가’ → ‘추가’
- 앱 안의 ‘📱 홈 화면에 앱 설치’ 버튼을 누르면 기기별 순서가 그림처럼 안내됩니다.

[저작권 안내 — 모두 공용(퍼블릭 도메인)]
- 성경 : 성경전서 개역한글판(개역성경, 1961) + King James Version. 위키문헌 개역한글판과 getbible.net korean 공개 데이터로 한 절씩 교차 확인.
- 찬송 가사 : 구찬송가(전통 번역) 기준 9곡. 173장 〈불길 같은 성신여〉는 통일찬송가 173장 전통 번역.
- 악보 : The Open Hymnal Project(openhymnal.org) 6장 · Mobile Hymns(mobilehymns.org) 2장 · Small Church Music(smallchurchmusic.com) 1장(h173).
  Open Hymnal·Mobile Hymns 악보에는 ‘copyright: public domain’ / ‘Public Domain’ 표기를 확인했습니다.
  173장은 원곡 ‘Come, Thou Burning Spirit, Come’(Charles W. Fry, 1882년 별세) · 곡 Old English Air로 곡조·영어 가사 모두 퍼블릭 도메인이며,
  Hymnary.org 곡조 페이지(come_lord_in_thy_spirit_come_55172)에 ‘Copyright: Public Domain’으로 등록되어 있습니다. 악보는 Hymnary 경유 SCM #5068입니다.
- 예배 탭 교독문·주기도문·사도신경: 개역한글판 본문과 한국 교회 전통본.
- 싣지 않은 것 : 개역개정(대한성서공회) 본문과 소제목, 새찬송가 79장(How Great Thou Art, Stuart Hine d. 1989),
  현대 찬양 3곡(선한 능력으로 · 야곱의 축복 · 나의 가는 길)의 가사·악보, 사도신경 새번역(2007).
  현대 찬양은 유튜브 원 영상 링크만 ‘유튜브 은혜 찬양 링크’ 코너에 두었습니다.

[원본·빌드]
- 빌드 스크립트와 원문 데이터 : work/rainbow-church-bible-pwa-build/ (build_data.py, build_pwa.py, qa.py, qa_bulletin.py)
- 개역한글 원문 출처 : https://ko.wikisource.org/wiki/개역한글판 , https://api.getbible.net/v2/korean/
