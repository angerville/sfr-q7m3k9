# 출처와 근거 (G4~K4)

## 그림·소리 에셋
- 모든 장면 그림: 이미지·에셋 프로필(Codex, gpt-6.3-astra)로 이번 작업용으로 새로 생성. 외부 이미지 사용 없음.
- 효과음·배경음: 파이썬으로 직접 합성(노이즈·사인파). 외부 음원 사용 없음.
- 자막 글꼴: 나눔스퀘어라운드 ExtraBold(로컬 설치본).

## H4 — 명화
- 작품 정보 확인: The Metropolitan Museum of Art, 공개 API 2026-12-16 조회
  - https://www.metmuseum.org/art/collection/search/45434
  - 제목: Under the Wave off Kanagawa (Kanagawa oki nami ura), also known as The Great Wave,
    from the series Thirty-six Views of Mount Fuji (Fugaku sanjūrokkei)
  - 작가: Katsushika Hokusai / 제작: ca. 1830–32 / 재료: Woodblock print; ink and color on paper / 퍼블릭 도메인
- 영상 속 "파도가 치기 10초 전" 장면은 창작 재구성이며, 화면에 "Imagined scene"으로 표시했다.
  실제 작품 정보는 마지막에 "Real print: Katsushika Hokusai, c. 1830-32"로 따로 표시했다.
- 원작 판화 이미지를 그대로 쓰지 않고 우키요에 화풍으로 새로 그린 장면을 썼다.

## I4 — 지진 안전
- Ready.gov (FEMA) Earthquakes, 2026-12-16 확인: https://www.ready.gov/earthquakes
  - "If you are inside, stay and do not run outside; avoid doorways."
  - Drop: "Drop where you are onto hands and knees."
  - Cover: "Cover your head and neck with one arm and hand. If a sturdy table or desk is nearby, crawl underneath it for shelter."
  - Hold On: "Hold until the shaking stops."
- Earthquake Country Alliance: https://www.earthquakecountry.org/dropcoverholdon/
  - "Drop, Cover, and Hold On" is the appropriate action to reduce injury and death during earthquakes.
- 영상은 그림(너구리 캐릭터)으로만 표현했고 위험 행동을 실제로 재현하지 않았다.

## K4 — 음식
- 맛 평가를 하지 않았으므로 맛을 단정하는 문구를 쓰지 않았다("Dip or skip?"처럼 질문형만 사용).
- 밀크셰이크에 우유가 들어가므로 "Contains milk" 표시.

## 중복 확인
- Dot 담당 A1~K3 33편, 지퍼·볼펜·냉장고·잼병 원리, astra 작업물 V2 16편, final/ 이전 5편과 소재 대조.
  우산 시점(G), 우키요에 파도(H), 지진(I), 우유 빙하(J), 감자튀김×셰이크(K)는 겹치지 않는다.

---

# G5~K5 (2026-12-16 추가분)

## 그림·소리
- 그림: 외부 이미지·이미지 생성 도구 없이 코드로 직접 그림(HyperFrames + 브라우저 캔버스, G5는 three.js 3D). 외부 에셋 없음.
- 효과음·배경음: 파이썬으로 직접 합성. 외부 음원 없음.

## H5 — 명화
- Art Institute of Chicago 공개 API, 2026-12-16 조회: https://api.artic.edu/api/v1/artworks/27992
  - A Sunday on La Grande Jatte — 1884 / Georges Seurat / 1884–86 (border added 1888–89) / Oil on canvas / 퍼블릭 도메인
  - 설명문: "figures and forms dissolve into dots and dashes of complementary colors laid side by side, characteristic of Seurat's pointillist technique."
  - 설명문: "Some of these, like the monkey on the leash, seem so integral to the final composition..."
- "원숭이가 뛰어 들어오는 10초 전" 장면은 창작 재구성이며 화면에 "Imagined scene"으로 표시했다. 세로 화면에 맞춰 구도를 다시 짰다.

## I5 — 이안류
- NOAA National Ocean Service: https://oceanservice.noaa.gov/facts/ripcurrent.html
  - "If caught in a rip current, don't fight it! Swim parallel to the shore and swim back to land at an angle."
- NOAA National Weather Service: https://www.weather.gov/safety/ripcurrent — "Only swim at a beach with lifeguards."

## K5 — 음식
- 맛을 단정하지 않고 질문형("Would you try it?")만 사용.

## 중복 확인
- 종이비행기 시점(G), 쇠라 점묘화(H), 이안류(I), 팬케이크 달(J), 망고×칠리(K)는 Dot 33편, V2 16편, final 5편, G4~K4와 겹치지 않는다.

# G6~K8 (2026-12-16 3차 추가분, 15편)

## 그림·소리
- 그림: 외부 이미지·이미지 생성 도구 없이 코드로 직접 그림(HyperFrames + 캔버스, G6~G8은 three.js 3D). 외부 에셋 없음.
- 효과음·배경음: 파이썬으로 직접 합성. 외부 음원 없음.
- G6~G8, J6~J8은 상상 장면이라 사실 주장이 없어 출처 해당 없음.

## H6 — 페르메이르 〈우유 따르는 여인〉
- Rijksmuseum 공개 API: https://id.rijksmuseum.nl/200108369 (SK-A-2344, Johannes Vermeer, c. 1660)
  - "A maidservant pours milk, entirely absorbed in her work. Except for the stream of milk, everything else is still."
  - 작품 설명(네덜란드어)에 오른쪽 벽 아래 "een stoofje"(발 난로)가 있음 → 화면 "Spot the foot warmer on the floor?"

## H7 — 모네 〈인상, 해돋이〉
- Musée Marmottan Monet: https://www.marmottan.fr/en/notice/4014/ (1872, inv. 4014)
  - "The rowboats of ferrymen in the foreground and the bright orange sun and its reflections were added at the end..."
  - 제목 "Impression"에서 루이 르루아의 기사 제목과 그룹 이름이 나왔다는 설명 → 화면 "This title named Impressionism"

## H8 — 〈이카로스의 추락이 있는 풍경〉
- 벨기에 왕립미술관: https://fine-arts-museum.be/fr/la-collection/pieter-i-bruegel-la-chute-d-icare (작가 표기 "Pieter I Bruegel (?)", 연도 표기 없음)
- 미술관 영문 보도자료: https://fine-arts-museum.be/uploads/releases/files/bruegel_unseen_masterpieces_press_file_en.pdf (물 위로 다리만 보이고 아무도 신경 쓰지 않는다는 설명)
- H6~H8의 "10초 전" 장면은 창작 재구성이며 화면에 "Imagined scene"으로 표시했다. 원본 이미지는 쓰지 않고 구도를 근사하게 다시 그렸다.

## I6 — 토네이도
- Ready.gov: https://www.ready.gov/tornadoes ("lowest level", 창문 없는 작은 방, 팔로 머리·목 보호)
- NWS: https://www.weather.gov/safety/tornado-during

## I7 — 침수 도로
- NWS: https://www.weather.gov/safety/flood-turn-around-dont-drown ("Turn Around, Don't Drown", 도로가 물 밑에서 무너졌을 수 있음, 흐르는 물 12인치면 대부분의 차가 떠내려감)

## I8 — 일산화탄소 경보
- U.S. CPSC: https://www.cpsc.gov/Safety-Education/Safety-Education-Centers/Carbon-Monoxide-Information-Center
  - "If you suspect CO poisoning, get outside to fresh air immediately, and then call 911." / "a colorless, odorless, poisonous gas"
  - Q&A 쪽 인용은 글자 단위로 대조하지 못함.

## K6~K8 — 음식
- 맛·유래·영양 주장 없이 질문형("Would you try it?")만 사용.
- 알레르기 표시(K6 "Contains wheat, milk", K7 "Chocolate may contain milk, soy. Check the label.", K8 "Contains wheat, egg, milk")는 일반 레시피 재료 기준이며 외부 출처로 확인하지 않았다.

## 중복 확인
- 동전·얼음·풍선 시점(G), 우유 따르는 여인·인상 해돋이·이카로스(H), 토네이도·침수 도로·CO 경보(I), 바다 마개·책 도시·욕조 등대(J), 사과파이×체다·초콜릿무스×아보카도·치킨와플×시럽(K)은 Dot 33편, V2 16편, final 5편, G4~K5와 겹치지 않도록 브리프에서 골랐다. Dot 원본과 글자 단위로 다시 대조하지는 않았다.

# G9~K11 (2026-12-17 4차 추가분, 15편) + J7·K8 수정

## 그림·소리
- 그림: 외부 이미지·이미지 생성 도구 없이 코드로 직접 그림(G9~G11은 three.js 3D). 소리는 파이썬 합성. 외부 에셋 없음.
- G9~G11, J9~J11은 상상 장면이라 사실 주장이 없어 출처 해당 없음.
- J7(해·열기구 위치), K8(시럽 병 위치)은 제목과 겹치지 않게 위치만 고쳐 다시 렌더.

## H9 — 카유보트 〈파리의 거리, 비 오는 날〉
- Art Institute of Chicago, 20684 / 1964.336 / Gustave Caillebotte (French, 1848–1894) / 1877 / 퍼블릭 도메인
- 공개 API와 작품 페이지는 이 환경에서 Cloudflare 확인 화면(403)으로 막혀, 미술관 공식 저장소(https://github.com/art-institute-of-chicago/api-data)가 안내하는 API 전체 데이터 덤프로 확인했다. API 직접 호출 결과는 아니다.
  - "instead of explicitly painting raindrops to indicate the weather, he suggests it through the incorporation of newly available retractable umbrellas and the subtle reflections on the wet cobblestones."

## H10 — 터너 〈전함 테메레르〉
- National Gallery: https://www.nationalgallery.org.uk/paintings/joseph-mallord-william-turner-the-fighting-temeraire (NG524, 1839)
  - "allowing a long plume of sooty smoke to blow backwards through the Temeraire's masts."
  - "He has also replaced the original black and yellow paintwork with white and gold"
  - "as the age of sail gives way to the age of steam."

## H11 — 브뤼헐 〈눈 속의 사냥꾼〉
- Kunsthistorisches Museum Wien: https://www.khm.at/en/artworks/hunters-in-the-snow-winter-327 ("Hunters in the Snow (Winter) 1565 | Pieter Bruegel d. Ä.")
  - "Only a single fox hangs on one of the spears slung over the men's shoulders."
  - "Delightful details such as skaters on frozen ponds have added to the picture's enormous popularity."
- H9~H11의 "10초 전" 장면은 창작 재구성이며 화면에 "Imagined scene"으로 표시했다.

## I9 — 기름 냄비 불
- USFA: https://www.usfa.fema.gov/gallery/pictographs/pictograph34.html — "slide the pan lid over the pan. Turn off the burner. Do not move the pan. To keep the fire from restarting, leave the lid on until the pan has cooled."
- American Red Cross: https://www.redcross.org/get-help/how-to-prepare-for-emergencies/types-of-emergencies/fire/home-fire-preparedness.html — "Never pour water on grease fires."
- NFPA 페이지는 본문을 받지 못해 쓰지 않았다.

## I10 — 얼음판에 빠짐
- National Park Service(Yosemite): https://home.nps.gov/yose/blogs/if-all-goes-well-there-will-be-no-swimming.htm — "Do not approach the hole they fell through; help from a distance ... Use a rope, stick, or anything long"
- NWS Boston: https://www.weather.gov/box/winter_safety — "If that does not help, call 9-1-1 before you also become a victim."
- American Red Cross: https://www.redcross.org/get-help/how-to-prepare-for-emergencies/types-of-emergencies/water-safety.html — "reach or throw, don't go" (물 안전 전반 문장)
- 화면 "Have someone call 9-1-1."은 Red Cross와 NWS 문장을 합친 표현이다.

## I11 — 더운 날 차 안 강아지
- NWS: https://www.weather.gov/safety/heat-children-pets
  - "Leaving the windows slightly open does not significantly decrease the heating rate."
  - "a dark dashboard or seat can easily reach temperatures in the range of 180 to over 200°F."
- NHTSA 페이지는 접속이 막혀(403) 쓰지 않았다. B 보기 "Bring your dog along."은 "차에 두지 말라"의 반대 행동으로 쓴 표현이다.

## K9~K11 — 음식
- 맛·유래·영양 주장 없이 질문형만 사용. 알레르기 표시(K9 "Contains wheat, milk", K10 "Contains peanuts, wheat", K11 "Contains milk")는 일반 재료 기준이며 외부 출처로 확인하지 않았다.

## 중복 확인
- 연필·볼링공·단풍잎(G), 카유보트·터너·눈 속의 사냥꾼(H), 기름 불·얼음판·차 안 강아지(I), 구름 솜사탕·화산 케이크·무지개 미끄럼틀(J), 피자×파인애플·땅콩버터×피클·핫초코×치즈(K)는 Dot 33편, V2 16편(파일 이름), final 5편, G4~K8과 소재 수준에서 대조해 겹치지 않게 골랐다.

# G12~K14 (2026-12-18 5차 추가분)
- 다른 세션(sf-review-a3c9135e)의 G4~K12 목록과 대조해 겹친 5편(빗방울·이삭 줍는 여인들·낯선 개·별 스티커·감자칩×초콜릿)은 연·작은 거리·세제 캡슐·구름 양떼·오이×꿀로 바꿨다.
- J12~J14는 상상 장면이라 출처 해당 없음.

## I12 — 세탁 세제 캡슐
- America's Poison Centers: https://poisoncenters.org/track/laundry-detergent-packets (CPSC는 자동 접속 차단 403)
- 화면 "Touched one? Call Poison Help 1-800-222-1222". "CANDY?"는 질문형 제목이며 원문 주장은 아니다. B 보기 "TELL AN ADULT"는 원문 문장이 아니라 연출상 행동이다.

## I13 — 끊어진 전깃줄
- American Red Cross: https://www.redcross.org/get-help/how-to-prepare-for-emergencies/types-of-emergencies/power-outage.html
- NWS: https://www.weather.gov/safety/wind-during / Ready.gov: https://www.ready.gov/thunderstorms-lightning, https://www.ready.gov/tornadoes ("Stay clear of fallen power lines or broken utility lines.")
- 마지막 문구 "Call 911 and report it right away."는 적십자와 Ready.gov 문장을 합친 표현이다.

## I14 — 더위 속 어지러움
- NWS: https://www.weather.gov/safety/heat-illness, https://www.weather.gov/safety/heat-during ("Rest and cool down in the shade during breaks") (CDC는 자동 접속 차단 403)
