# AKASHA 개인정보처리방침 / Privacy Policy

- 시행일 / Effective date: **2026-12-17** (개정 / revision 2026-12-17)
- 운영자 / Operator: **Runic Atelier (RunicAtelier)**
- 앱 / App: **AKASHA** (Windows, Android)
- 문의 / Contact: runicatelier@gmail.com
- 지원 커뮤니티 / Support community: https://discord.gg/ugwVTndHy4

---

## 한국어

이 문서는 AKASHA Windows 앱, AKASHA Android 앱(Google Play), 그리고 Runic Atelier가 직접 처리하는 지원 문의에 적용됩니다. Steam, Discord, GitHub, Google, Google Play 및 사용자가 직접 연결한 외부 도구는 각각 별도의 개인정보처리방침에 따라 운영됩니다.

## 1. 핵심 요약

AKASHA는 로컬 우선 개인 아카이브 앱입니다. AKASHA 계정이나 사용자의 개인 아카이브를 보관하는 Runic Atelier 중앙 서버를 운영하지 않습니다. 사용자가 작성한 기록과 이미지는 사용자가 선택한 폴더(Vault, 볼트)에 저장됩니다. 이 폴더는 PC의 로컬 폴더일 수도 있고, 사용자가 고른 Google 드라이브 같은 동기화 폴더일 수도 있습니다.

AKASHA는 별점·상태·한줄평이 바뀌기 전 값을 볼트 안에 남기는 "판단의 변화 기록(나이테)"을 기본으로 켜 둡니다(4절). 또 모든 볼트 안에 사용자가 연결한 외부 에이전트가 읽을 안내와 사본을 준비하는 "에이전트 창구"를 둡니다(5절). 두 기능 모두 Runic Atelier로 아무것도 보내지 않습니다.

AKASHA Android 앱은 볼트를 **사용자 본인의 Google 드라이브**에 두고, 폰 안에 그 볼트의 작업 사본을 두어 동기화합니다(6절). 이때 앱은 Google 드라이브 접근 권한을 요청하지만 사용자의 이름·이메일·프로필·연락처·캘린더·Gmail은 요청하지 않습니다. 볼트 내용은 Runic Atelier 서버로 가지 않으며, 앱은 광고·분석·추적 SDK를 쓰지 않습니다.

Steam 기능을 사용할 때는 Valve가 제공하는 플랫폼 및 Inventory 정보가 처리됩니다(8절). 포스터 이미지를 찾거나 가져올 때는 Google 또는 이미지가 있는 사이트에 연결합니다(7절). Discord나 이메일로 지원을 요청하면 사용자가 직접 보낸 내용만 Runic Atelier가 받습니다.

## 2. 적용 범위와 용어

- **볼트(Vault)**: 사용자가 AKASHA에 지정한 기록 보관 폴더. Markdown·YAML 파일과 이미지가 들어 있습니다.

- **Windows 앱**: Steam에서 배포되는 데스크톱 앱.

- **Android 앱**: Google Play에서 배포되는 폰 앱. 볼트를 Google 드라이브에 두고 폰에서 열고 기록합니다.

- **에이전트**: 사용자가 직접 연결한 외부 AI 도구나 프로그램. AKASHA가 제공하는 것이 아닙니다.

## 3. 볼트와 장치에 저장되는 정보

AKASHA는 기능 제공, 파일 안전성 및 복구를 위해 다음 정보를 사용자의 볼트 또는 장치에 저장하거나 처리할 수 있습니다.

- 사용자가 선택한 볼트 폴더 경로. Android에서는 볼트의 Google 드라이브 폴더 ID

- Markdown 및 YAML 기록, 일기, 감상, 메모, 장소, 평점, 상태, 태그

- 사용자가 보관한 원본(예: 대화 내보내기). 대화 원본에는 다른 사람이 한 말이 들어 있을 수 있습니다.

- 사용자가 추가한 포스터와 이미지

- 판단의 변화 기록(나이테, 4절)

- 에이전트 창구의 안내 파일, 준비한 사본, 받은 제안과 영수증(5절)

- 테마, 화면 구성, 언어 등 앱 설정

- 로컬 검색 인덱스, 캐시, 휴지통, 복구 초안 및 사용자가 만든 백업

- 여러 기기에서 같은 볼트를 안전하게 쓰기 위한 기기 구분용 식별자와 기기별 작업 기록 (무작위로 만든 값이며 하드웨어 정보가 아닙니다)

- 앱 버전, 시각, 오류·결과 코드, 거래 조정 상태 등 제한된 기술 진단 정보

- Steam에서 마지막으로 확인된 Echo 잔액, Support Token 수량 및 테마 소유권의 로컬 캐시 (Windows 앱)

이 정보는 사용자가 직접 백업·동기화하거나 지원 문의에 첨부하지 않는 한 Runic Atelier로 전송되지 않습니다. 볼트를 동기화 폴더나 Google 드라이브에 두면 그 안의 모든 파일(나이테와 창구 파일 포함)이 그 서비스의 정책에 따라 함께 동기화됩니다. 앱 제거만으로 사용자가 선택한 볼트 폴더와 별도 백업이 자동 삭제되지 않을 수 있습니다.

## 4. 판단의 변화 기록 (나이테)

- **무엇을 남기나요.** 작품·시리즈의 별점, 나의 상태, 명예의 전당, 한줄평, 그리고 인물·대상의 평점과 상태가 앱에서 바뀌면, 바뀌기 전 값과 바뀐 값을 볼트 안 `system/history/judgement_rings/` 폴더에 한 줄씩 남깁니다. 작품 화면의 "그때와 지금"에서 볼 수 있고, 값에 따라 예전 값으로 되돌릴 수 있습니다.

- **예전 문장도 남습니다.** 한줄평을 고치거나 지워도 고치기 전 문장이 이 기록에 남습니다.

- **작품을 지워도 남습니다.** 작품을 지우면 화면에서는 그 기록을 숨기지만 파일은 볼트에 남습니다.

- **끄는 방법.** PC 앱 설정의 "이 PC에서 판단의 변화 기록하기"를 끄면 그 PC에서 새 기록만 멈춥니다. 이미 남은 기록은 지워지지 않습니다. 여러 기기에서 같은 볼트를 쓰면 기기마다 꺼야 합니다.

- **Android 앱의 현재 상태.** Android 앱의 첫 버전에는 이 스위치가 아직 없습니다. 폰에서 같은 볼트를 열어 기록을 바꾸면 그 기록이 남습니다. 스위치를 원하시면 앱 설정에 추가하기 전까지, 폰에서 남기고 싶지 않은 기록은 폰에서 바꾸지 않는 편이 좋습니다.

- **지우는 방법.** 지금은 앱 안에서 이 기록을 지우는 기능이 없습니다. 앱은 이 기록을 스스로 고치거나 지우지 않습니다. 사용자는 볼트의 다른 파일처럼 이 폴더의 파일을 직접 지울 수 있습니다.

- **밖으로 나가지 않습니다.** 이 기록은 볼트 안에만 있고 Runic Atelier나 다른 곳으로 보내지 않습니다. 에이전트 창구가 준비하는 사본에도 들어가지 않으며, 볼트 안내 파일은 에이전트에게 이 폴더를 읽지 말라고 적습니다.

## 5. 에이전트 창구와 외부 도구

AKASHA 자체는 사용자의 기록을 AI 서비스로 보내지 않습니다. 다만 사용자는 직접 고른 외부 도구(AI 에이전트 등)가 볼트를 읽거나 기록을 제안하도록 연결할 수 있습니다.

- **창구는 모든 볼트에 있습니다.** 앱이 쓸 수 있는 볼트를 열면 그 안에 안내 파일(`00_AKASHA_START_HERE.txt`)과 `.agent-desk/` 폴더를 만듭니다. 안내 파일에는 볼트 폴더 이름, 볼트 ID, 앱이 마지막으로 연 날짜, 앱 버전과 창구 상태가 적힙니다. 창구를 쓰지 않으려면 잠시 멈출 수 있습니다.

- **준비해 두는 사본.** 에이전트가 읽기 쉽도록 `.agent-desk/map/`에 사본을 만듭니다. 기본으로 켜진 것은 서재 목록(제목, 분류, 평점, 상태, 태그, 연도)과 일기가 있는 날짜입니다. 최근 일기 본문, 감상 본문, 장소 이름과 태그는 기본으로 꺼져 있고 사용자가 켤 때만 준비합니다. 한줄평, 인용, 보관한 원본, 판단의 변화 기록, 이미지는 준비하지 않습니다. 민감한 정보로 보이는 줄은 빼고, 꺼진 항목의 사본은 비웁니다.

- **에이전트가 남기는 것.** 에이전트는 `.agent-desk/inbox/`에 파일을 넣어 사용자 대신 기록을 남기거나 고칩니다. 새로 남기는 것은 일기, 감상, 작품 메모, 장소, 작품(제목, 분류, 크레딧, 기간, 태그, 작품 상태, 사용자가 말한 상태와 평점), 아이디어·프로젝트 같은 주제, 작품의 포스터 그림입니다. 이미 있는 기록에서는 작품 본문을 쓰거나 덧붙이거나 바꾸고, 일기·메모에 덧붙이거나 바꾸고(제목 포함), 포스터를 바꾸고, 작품·일기·메모·주제를 휴지통으로 옮기고, 일기·메모·주제를 휴지통에서 되살립니다. 앱은 이를 설정에 따라 저장하거나(모든 에이전트를 합쳐 24시간마다 사용자가 정한 한도까지, 기본 300개) 사용자의 확인을 기다리고, 결과를 `.agent-desk/receipts/`에 남깁니다. 에이전트가 바꾼 것은 그 뒤로 기록이 다시 바뀌지 않았다면 사용자가 앱에서 하나씩 되돌릴 수 있습니다. 창구는 기록을 영구 삭제하지 않습니다. 포스터는 에이전트가 넣은 그림 파일로만 받고 이미지 주소는 받지 않습니다. 안내 파일은 에이전트에게 주소, 전화번호, 이메일, 카드·계좌 번호, 비밀번호를 쓰지 말라고 적습니다.

- **볼트가 Google 드라이브에 있으면.** 폰의 AKASHA는 드라이브에서 창구 파일을 읽어 그 제안을 기록으로 반영합니다(Android 첫 버전은 확인을 거쳐 반영). 반대로 에이전트가 사용자의 Google 드라이브에 연결되어 있으면, 그 에이전트는 창구만이 아니라 그 드라이브에 있는 볼트 전체를 보고 바꿀 수 있습니다. AKASHA는 이를 막을 수 없습니다. 에이전트가 앱 밖에서 기록 파일을 바꾸면 앱이 알아채고 "앱 밖에서 바뀐 기록"으로 알려 드리지만 되돌리지는 않습니다. 이 알림에는 파일 이름과 개수만 나오고 내용은 나오지 않으며, 알림 목록은 볼트에 저장하지 않습니다.

- **PC의 명령줄 도구.** 사용자가 PC에서 직접 실행한 도구는 AKASHA의 명령줄 기능으로 기록을 읽거나 제안할 수 있습니다. 이때 다른 사람의 말이 담긴 원본은 사용자가 원본마다 켜지 않는 한 그 부분을 빼고 보여 줍니다.

- **외부 도구의 처리.** 사용자가 연결한 에이전트나 도구가 읽은 내용을 어떻게 처리하는지는 그 서비스의 개인정보처리방침이 정합니다. Runic Atelier는 그 내용을 받지 않습니다. 원하지 않는 기록은 에이전트가 접근하는 저장소에 두지 않거나, 창구를 멈추고 준비 항목을 꺼 두세요.

- **멈추면.** 창구를 잠시 멈추면 앱은 inbox 파일을 읽거나 반영하지 않고(다시 켤 때까지 그대로 기다립니다), 기다리는 요청도 자동으로 저장하지 않습니다. 준비해 둔 일기·감상·장소 사본은 비웁니다. 서재 목록과 일기 날짜 목록, 이미 저장한 기록은 바뀌지 않습니다. 앱은 에이전트가 넣은 inbox 파일을 지우지 않습니다. 자기 영수증은 짝이 되는 inbox 파일이 없어지고 영수증이 30일보다 오래되었을 때 지웁니다.

## 6. Google 계정과 Google Drive (Android 앱)

Android 앱은 폰에 폴더 경로가 없기 때문에, 볼트를 사용자의 Google 드라이브에 두고 폰 안의 작업 사본과 동기화합니다. 이 절은 그때 처리되는 정보를 설명합니다.

### 6.1 Google에 요청하는 것

- 앱은 **Google 드라이브 접근 권한**만 요청합니다. Google 계정 화면에서 사용자가 직접 허용합니다.

- 앱은 사용자의 **이름, 이메일 주소, 프로필 사진, 연락처, 캘린더, Gmail**을 요청하지 않습니다. 앱은 사용자가 어떤 Google 계정으로 허용했는지도 별도로 저장하지 않습니다.

- 앱은 Google 비밀번호를 받지 않습니다. 로그인은 Google과 Google Play 서비스가 처리합니다.

### 6.2 드라이브에서 읽고 쓰는 범위

- 앱이 읽고 쓰는 것은 **사용자가 고르거나 앱이 만든 AKASHA 볼트 폴더와 그 하위 폴더**입니다. 그 안에서 기록 파일, 포스터·이미지, 창구 파일, 기기 표시 파일을 읽고 씁니다.

- 예외가 하나 있습니다. 이미 있는 볼트를 찾을 때 앱은 드라이브에서 사용자가 소유한 `vault_id.json`(볼트의 `system/vault_id.json`) 파일을 조회하고, 그 파일에서 볼트 ID를 읽을 수 있는 폴더만 목록에 보여 줍니다. 이 조회는 폴더를 찾기 위한 것이며, 볼트가 아닌 폴더의 내용을 열거나 보여 주지 않습니다.

- **숨기지 않고 적습니다.** Google이 허용하는 드라이브 권한은 파일 단위가 아니라 계정의 드라이브 전체를 대상으로 하는 넓은 권한입니다. AKASHA는 위에 적은 범위 밖의 파일을 읽거나 바꾸지 않도록 설계·시험되어 있고, 그 밖의 파일에 접근할 기능을 앱에 두지 않았습니다. 그래도 권한 자체의 범위는 넓다는 점을 알고 허용해 주세요.

### 6.3 데이터가 가는 곳

- 볼트 파일은 **사용자 본인의 Google 드라이브**로 갑니다. 이는 사용자가 정한 저장 위치이며, AKASHA는 그 드라이브 외의 Runic Atelier 서버로 볼트 내용을 보내지 않습니다.

- Google은 그 파일을 Google의 약관과 [Google 개인정보처리방침](https://policies.google.com/privacy)에 따라 처리합니다.

- AKASHA의 Google API 사용: **AKASHA는 Google API에서 받은 정보를 Google API Services User Data Policy를 포함한 Limited Use 요구사항에 따라 사용합니다.** (English: AKASHA's use of information received from Google APIs will adhere to the Google API Services User Data Policy, including the Limited Use requirements.)

### 6.4 폰에 남는 작업 사본과 동기화 기록

- 앱은 폰의 앱 전용 저장소에 볼트의 작업 사본(미러)을 두고, 그 옆에 동기화 장부(파일별 Drive 파일 ID, 기준 해시·리비전, 로컬 크기·수정 시각), 삭제 기록, 첫 동기화 표시 파일을 둡니다. 이 파일들은 앱만 읽을 수 있습니다.

- 기기 표시 파일에는 무작위로 만든 기기 ID와 기기별 작업 기록이 들어 있고, 서명용 기기 키는 Android Keystore에 둡니다.

- 이 작업 사본과 동기화 장부, 기기 파일은 **Android 자동 백업과 기기 간 이전에서 제외**합니다. 그래서 백업에서 복원한 폰은 이전 폰의 복제본이 아니라 새 기기로 동작합니다.

- **앱을 지우면 폰의 작업 사본이 지워집니다.** 아직 드라이브에 올리지 못한 변경이 있으면 그 변경은 폰과 함께 사라집니다. 앱은 그런 변경이 남아 있는 동안 화면에 알립니다.

- 볼트 자체(드라이브의 파일)는 앱을 지워도 남습니다. 지우려면 Google 드라이브에서 직접 지우세요.

### 6.5 Google 접근 토큰과 연결 해지

- 앱은 드라이브에 접근할 때마다 Google에 **그 요청에만 쓰는 짧은 수명의 접근 토큰**을 요청합니다. AKASHA는 이 토큰을 파일로 저장하거나 기록에 남기지 않습니다.

- 화면이 꺼져 있거나 백그라운드일 때는 동의 화면을 열지 않습니다. 권한이 없으면 동기화를 멈추고 사용자가 앱을 열었을 때 다시 요청합니다.

- 연결을 끊으려면 [Google 계정의 앱 권한 페이지](https://myaccount.google.com/permissions)에서 AKASHA의 접근을 삭제하세요. 앱을 지워도 같은 효과가 있습니다. 연결이 끊기면 동기화가 멈추고, 폰에 있던 작업 사본과 드라이브의 볼트는 그대로 남습니다.

### 6.6 Google Play

Android 앱은 Google Play를 통해 배포됩니다. 설치·업데이트·기기 정보 등 Google Play가 처리하는 정보에는 [Google 개인정보처리방침](https://policies.google.com/privacy)과 Google Play 서비스 약관이 적용됩니다. Android 첫 버전에는 인앱 결제가 없습니다.

## 7. 포스터 검색과 이미지 가져오기

- 사용자가 포스터 찾기를 실행하면, 앱은 사용자가 입력한 검색어로 Google 이미지 검색 페이지를 앱 안의 비공개 창(Windows: InPrivate 창)에서 엽니다. 이때 검색어와 사용자의 IP 주소 등 일반적인 접속 정보가 Google에 전달되며, [Google 개인정보처리방침](https://policies.google.com/privacy)이 적용됩니다. 이 창은 사용자의 브라우저 프로필과 분리되어 있습니다.

- "브라우저에서 찾기"를 누르면 사용자의 기본 브라우저에서 Google 또는 Pinterest 검색이 열립니다. 이후는 그 브라우저와 사이트의 정책에 따릅니다.

- 사용자가 고른 이미지나, 사용자 또는 연결된 도구가 제안한 이미지 주소의 그림을 가져올 때 앱은 그 이미지가 있는 사이트에 직접 연결합니다. 그 사이트는 일반적인 접속 정보(IP 주소 등)를 받을 수 있습니다. 앱은 공개 인터넷 주소의 이미지만 가져오며, 가져온 이미지는 볼트에 저장합니다.

- 검색어는 작품이나 시리즈 제목으로 미리 채워지며 사용자가 고칠 수 있습니다. 이 기능들은 검색어 외에 사용자의 기록 내용을 보내지 않습니다.

## 8. Steam을 통해 처리되는 정보 (Windows 앱)

Steam 버전의 AKASHA는 설치, 업데이트, 앱 소유 상태, 가격, Steam Inventory 및 선택적 거래 기능을 위해 Steamworks를 사용합니다. Android 앱은 Steam을 사용하지 않습니다. AKASHA는 Steam이 제공하는 다음과 같은 신호를 처리할 수 있습니다.

- Steam 초기화·로그인·앱 이용 권한 상태

- Echo 잔액, Support Token 수량 및 테마 소유권

- 현지화된 가격과 구매·취소·실패 결과

- 거래 확인과 복구에 필요한 주문·거래 식별자 및 상태

Steam Inventory는 Echo, Support Token 및 테마 소유권의 계정 기준 정보입니다. 볼트와 로컬 설정은 결제 또는 소유권의 기준으로 사용되지 않습니다.

Support Token 판매가 활성화되는 경우 결제는 Steam Wallet에서 Valve가 처리합니다. Runic Atelier는 카드번호, 은행계좌 또는 그 밖의 결제수단 정보를 받지 않습니다. Support Token은 자발적 후원의 기록이며 Echo, 테마, 기능, 등급, 배지 또는 그 밖의 혜택을 제공하지 않습니다. Echo는 현금으로 판매되지 않으며 테마는 Echo로만 해금됩니다. Astra는 판매되거나 사용되지 않는 과거 Inventory 잔여 항목일 수 있습니다.

Steam의 개인정보 처리에는 [Valve 개인정보처리방침](https://store.steampowered.com/privacy_agreement/)이 적용됩니다.

## 9. 수집하거나 전송하지 않는 정보

현재 AKASHA는 다음을 하지 않습니다.

- Runic Atelier 서버로 볼트 내용 업로드

- 광고, 행동 분석 또는 사용자 추적 SDK 사용

- 사용 통계나 원격 텔레메트리 전송, 오류 보고의 자동 전송

- 앱이 직접 개인 기록을 외부 AI 서비스로 전송 (사용자가 연결한 외부 도구는 5절)

- 개인 데이터를 판매하거나 대여

- Google API에서 받은 정보를 광고, 신용 평가, 데이터 중개에 사용하거나 제3자에게 넘기는 행위

생성형 AI는 개발 과정에서 일부 프로그래밍과 시각 자산 제작에 사용되었지만, 앱 실행 중 사용자의 기록을 AI 서비스로 보내지는 않습니다.

## 10. 지원 문의와 제3자 서비스

지원은 Discord와 이메일을 통해 제공됩니다.

- Discord 공개 채널에 작성한 내용은 서버 참여자에게 보일 수 있습니다. 볼트 원문, 개인 식별정보, 결제정보 또는 민감한 진단 자료를 공개 채널에 게시하지 마세요.

- 민감한 문의는 [runicatelier@gmail.com](mailto:runicatelier@gmail.com)으로 보내세요. 사용자가 지원을 위해 직접 보낸 메시지와 첨부파일은 문의 처리, 보안·오용 방지 및 법적 의무 이행에 합리적으로 필요한 기간 동안만 보관합니다.

- Discord 사용에는 [Discord 개인정보처리방침](https://discord.com/privacy)이 적용됩니다.

- 이 정책 문서는 공개 웹페이지로 게시되며, 해당 페이지 이용에는 그 호스팅 사업자의 정책이 적용됩니다.

## 11. 보관, 삭제 및 사용자의 선택

- **로컬 데이터.** 사용자가 삭제할 때까지 사용자의 볼트나 장치에 남습니다. 사용자는 볼트와 백업 파일을 직접 열람, 수정, 복사 또는 삭제할 수 있습니다.

- **Google 드라이브의 볼트.** Android 앱이 쓰는 볼트는 사용자의 드라이브에 있으므로, Google 드라이브에서 직접 지우면 됩니다. 앱이 삭제한 기록은 앱의 휴지통을 거치고, 드라이브의 휴지통은 Google 정책에 따라 비워집니다.

- **폰의 작업 사본.** Android 설정에서 앱 데이터를 지우거나 앱을 제거하면 지워집니다. 아직 올리지 못한 변경이 있으면 함께 사라집니다(6.4절).

- **판단의 변화 기록.** 작품을 지워도 남으며, 끄고 지우는 방법은 4절에 있습니다.

- **에이전트 창구.** 멈추는 방법과 창구 파일의 보관은 5절에 있습니다.

- **계정.** AKASHA는 자체 계정을 만들지 않으므로 삭제할 AKASHA 계정이 없습니다. Google 연결은 6.5절의 방법으로 끊을 수 있습니다.

- **지원 자료.** Runic Atelier가 보유한 지원 이메일이나 첨부파일의 열람, 정정 또는 삭제를 요청하려면 [runicatelier@gmail.com](mailto:runicatelier@gmail.com)으로 연락하세요. 법적 보존 의무나 보안상 필요한 예외가 있을 수 있습니다.

- Steam Inventory와 거래 기록의 보관·삭제는 Valve의 정책과 법적 의무에 따릅니다. Discord 데이터는 Discord의 정책과 서버 설정에 따릅니다.

## 12. 보안

AKASHA는 개인 볼트를 중앙 서버에 모으지 않아 서버 유출 범위를 줄입니다. 드라이브와의 통신은 HTTPS로 이뤄지고, 접근 토큰은 요청마다 받아 그 요청에만 씁니다. 다만 장치, 운영체제 계정, 사용자가 선택한 동기화 서비스(Google 드라이브 포함), 백업, 그리고 볼트에 연결한 외부 도구의 보안은 사용자가 관리해야 합니다. 공유 장치나 공개 폴더에는 민감한 기록을 보관하지 않는 것이 좋습니다.

## 13. 아동의 개인정보

AKASHA는 만 13세 미만의 아동을 대상으로 하지 않으며, Runic Atelier는 만 13세 미만 아동의 개인정보를 고의로 수집하지 않습니다. Steam, Google Play 및 거주 지역의 연령 제한이 별도로 적용될 수 있습니다.

## 14. 정책 변경

AKASHA의 데이터 처리 방식이 변경되면 이 문서와 시행일을 갱신합니다. 중앙 서버, 분석, 클라우드 저장 또는 새로운 외부 데이터 처리가 추가되는 경우 공개 전에 정책을 수정합니다. Google 사용자 데이터의 사용 방식이 바뀌면 사용자에게 알리고 새 정책에 대한 동의를 받은 뒤 사용합니다.

## 15. 문의

운영자: Runic Atelier (RunicAtelier)  
이메일: [runicatelier@gmail.com](mailto:runicatelier@gmail.com)  
지원 커뮤니티: [Discord](https://discord.gg/ugwVTndHy4)

---

## English

This document applies to the AKASHA Windows application, the AKASHA Android application (Google Play), and support requests that Runic Atelier handles directly. Steam, Discord, GitHub, Google, Google Play, and any external tools the user connects are each governed by their own privacy policies.

## 1. Summary

AKASHA is a local-first personal archive application. It does not require an AKASHA account, and Runic Atelier does not operate a central server that stores users' personal archives. Records and images created by the user are stored in a folder the user selects (the Vault). This may be a local folder on the PC or a synchronization folder the user chooses, such as Google Drive.

AKASHA keeps the value a rating, status or one-line review had before it changed, in the Vault, as the "judgement history (rings)", on by default (section 4). Every Vault also has an "agent desk" that prepares a guide and copies for external agents the user connects (section 5). Neither feature sends anything to Runic Atelier.

The AKASHA Android app keeps the Vault in **the user's own Google Drive** and keeps a working copy of it on the phone to synchronize (section 6). The app asks for Google Drive access, but it does not ask for the user's name, email address, profile, contacts, calendar, or Gmail. Vault content is not sent to a Runic Atelier server, and the app uses no advertising, analytics, or tracking SDKs.

When Steam features are used, AKASHA processes platform and Inventory information made available by Valve (section 8). When the user searches for or imports a poster image, AKASHA connects to Google or to the site hosting the image (section 7). If a user requests support through Discord or email, Runic Atelier receives only the information the user chooses to send.

## 2. Scope and terms

- **Vault**: the record folder the user gives AKASHA. It holds Markdown and YAML files and images.

- **Windows app**: the desktop application distributed on Steam.

- **Android app**: the phone application distributed on Google Play. It keeps the Vault in Google Drive and opens and records it on the phone.

- **Agent**: an external AI tool or program the user connects. It is not provided by AKASHA.

## 3. Information stored in the Vault and on the device

AKASHA may store or process the following information in the user's Vault or on the user's device to provide features, protect files, and support recovery:

- the path to the Vault folder selected by the user; on Android, the Drive folder ID of the Vault;

- Markdown and YAML records, diaries, reflections, notes, places, ratings, status, and tags;

- originals the user chooses to keep (for example, a conversation export), which may contain other people's words;

- posters and images added by the user;

- the judgement history (rings, section 4);

- agent desk guide files, prepared copies, received proposals, and receipts (section 5);

- application preferences such as theme, layout, and language;

- local search indexes, caches, trash, recovery drafts, and backups created by the user;

- device identifiers and per-device operation records used to share one Vault safely across devices (randomly generated, not hardware information);

- limited technical diagnostics such as application version, timestamps, error or result codes, and transaction-reconciliation state; and

- a local cache of the last Steam-verified Echo balance, Support Token count, and theme entitlements (Windows app).

This information is not transmitted to Runic Atelier unless the user independently backs it up or synchronizes it through another service, or chooses to attach it to a support request. If the Vault is in a synchronization folder or Google Drive, every file in it, including the judgement history and agent desk files, is synchronized under that service's policies. Uninstalling the application may not automatically delete a separately selected Vault folder or backups.

## 4. Judgement history (rings)

- **What is kept.** When a rating, my status, hall-of-fame mark or one-line review of a Work or Series, or the rating or state of a person or subject, changes in the app, AKASHA appends the earlier and new values to the `system/history/judgement_rings/` folder inside the Vault. The user can view them under "Then and now" and, depending on the value, restore an earlier one.

- **Earlier wording is kept.** If the user edits or removes a one-line review, the earlier text remains in this history.

- **It outlives deleting a Work.** When a Work is deleted, the app hides its history, but the files remain in the Vault.

- **Turning it off.** Turning off "Record judgement changes on this PC" in the Windows app's Settings stops new entries on that PC only. Existing entries are not deleted. If several devices use the same Vault, it must be turned off on each device.

- **Current state on Android.** The first version of the Android app does not yet have this switch. Changing a record on the phone for a Vault opened there records the change. Until the switch is added to the app's settings, avoid changing on the phone any record whose history you do not want to keep.

- **Deleting it.** The app currently has no in-app way to delete this history, and the app never edits or deletes it on its own. The user can delete the files in this folder directly, like any other Vault file.

- **It stays in the Vault.** This history is not sent to Runic Atelier or anywhere else. It is not included in the copies prepared for the agent desk, and the Vault's guide file tells agents not to read this folder.

## 5. Agent desk and external tools

AKASHA itself does not send the user's records to any AI service. The user may, however, connect external tools of their choice (such as AI agents) to read the Vault or propose records.

- **Every Vault has the desk.** When AKASHA opens a Vault it can write to, it creates a guide file (`00_AKASHA_START_HERE.txt`) and a `.agent-desk/` folder in it. The guide file shows the Vault folder name, Vault ID, the date AKASHA last opened it, the app version and the desk's state. A user who does not want the desk can pause it.

- **Prepared copies.** To make reading easier for agents, AKASHA writes copies to `.agent-desk/map/`. On by default: the library list (titles, categories, ratings, statuses, tags, years) and the dates that have diary entries. Off by default and prepared only if the user turns them on: recent diary text, reflection text, and place names and tags. One-line reviews, quotes, kept originals, the judgement history, and images are never prepared. Lines that look sensitive are left out, and copies of items that are turned off are emptied.

- **What agents leave.** By putting a file into `.agent-desk/inbox/`, an agent records or changes things on the user's behalf. New records it can leave are diaries, reflections, notes on a work, places, works (title, categories, credits, years, tags, the work's status, and the status and rating the user stated), subjects such as ideas or projects, and a work's poster picture. On existing records it can write, append to or replace a work's main text, append to or replace a diary or memo (including its title), replace a poster, move a work, diary, memo or subject to the trash, and bring a diary, memo or subject back from the trash. AKASHA saves each request according to the user's settings (within one limit on automatic saves in any 24 hours that the user sets for all agents together, 300 by default) or waits for the user's review, and writes the outcome to `.agent-desk/receipts/`. The user can undo each agent change in the app as long as the record has not changed since. The desk never permanently deletes a record. Posters are accepted only as picture files the agent leaves, never as image addresses. The guide tells agents not to write addresses, phone numbers, e-mail, card or account numbers, or passwords.

- **When the Vault is in Google Drive.** AKASHA on the phone reads the desk files from Drive and turns those proposals into records (the first Android version applies them after review). Conversely, if an agent is connected to the user's Google Drive, it can see and change the whole Vault in that Drive, not only the desk. AKASHA cannot prevent this. If an agent changes record files outside the app, AKASHA notices and reports "records changed outside the app," but does not revert them. These notices show file names and counts only, never content, and the list is not saved to the Vault.

- **Command-line tools on the PC.** Tools the user runs on the PC can read or propose records through AKASHA's command-line features. Other people's words in kept originals are withheld from those answers unless the user turns sharing on for that original.

- **Processing by external tools.** How a connected agent or tool handles what it reads is governed by that service's privacy policy. Runic Atelier does not receive that content. Keep records you do not want an agent to see out of storage it can access, or pause the desk and turn its prepared items off.

- **Pausing it.** While the desk is paused, AKASHA does not read or apply files in the inbox (they wait until the desk is resumed) and does not save waiting requests automatically. It empties the prepared diary, reflection and place copies; the library list, the list of diary days and records already saved do not change. AKASHA does not delete the inbox files agents leave; it deletes one of its own receipts once the matching inbox file is gone and the receipt is more than 30 days old.

## 6. Google account and Google Drive (Android app)

A phone has no folder path, so the Android app keeps the Vault in the user's Google Drive and synchronizes it with a working copy on the phone. This section explains the information involved.

### 6.1 What the app asks Google for

- The app requests **Google Drive access only**, which the user grants on Google's own screen.

- The app does not request the user's **name, email address, profile photo, contacts, calendar, or Gmail**, and it does not separately store which Google account granted access.

- The app never receives the Google password. Google and Google Play services handle signing in.

### 6.2 What the app reads and writes in Drive

- The app reads and writes only the **AKASHA Vault folder the user picks or the app creates, and its subfolders**. Inside it, it reads and writes record files, posters and images, desk files, and device files.

- There is one exception. When finding an existing Vault, the app queries Drive for files named `vault_id.json` (a Vault's `system/vault_id.json`) that the user owns, and lists only folders whose Vault ID it can read from that file. This lookup exists to find the folder; it does not open or show the contents of folders that are not Vaults.

- **Stated plainly.** The Drive permission Google grants covers the account's whole Drive, not single files. AKASHA is designed and tested not to read or change anything outside the scope described above, and the app has no feature that reaches other files. Even so, the permission itself is broad, and the user should grant it knowing that.

### 6.3 Where the data goes

- Vault files go to **the user's own Google Drive**. That is the storage location the user chose; AKASHA does not send Vault content to a Runic Atelier server or any other server.

- Google processes those files under Google's terms and the [Google Privacy Policy](https://policies.google.com/privacy).

- AKASHA's use of Google APIs: **AKASHA's use of information received from Google APIs will adhere to the Google API Services User Data Policy, including the Limited Use requirements.**

### 6.4 The working copy and sync records on the phone

- The app keeps a working copy (mirror) of the Vault in app-private storage on the phone, with a sync table beside it (each file's Drive file ID, base hash and revision, local size and modification time), a record of deletes, and a first-sync marker file. Only the app can read these files.

- Device marker files hold a randomly generated device ID and per-device operation records, and the signing device key is kept in the Android Keystore.

- The mirror, sync records, and device files are **excluded from Android Auto Backup and device-to-device transfer**, so a phone restored from a backup behaves as a new device rather than a copy of the old one.

- **Uninstalling the app deletes the working copy on the phone.** Changes not yet uploaded to Drive are lost with it. The app warns on screen while such changes exist.

- The Vault itself (the files in Drive) remains after the app is removed. To delete it, delete it in Google Drive.

### 6.5 Google access tokens and disconnecting

- Each time the app talks to Drive, it asks Google for a **short-lived access token for that request only**. AKASHA does not store the token in a file or in a record.

- While the screen is off or the app is in the background, the app does not open a consent screen. Without permission it stops syncing and asks again when the user opens the app.

- To disconnect, remove AKASHA's access on the [Google Account third-party access page](https://myaccount.google.com/permissions). Uninstalling the app has the same effect. Once disconnected, syncing stops, and the working copy on the phone and the Vault in Drive remain.

### 6.6 Google Play

The Android app is distributed through Google Play. Information that Google Play processes, such as installation, updates, and device information, is governed by the [Google Privacy Policy](https://policies.google.com/privacy) and the Google Play Terms of Service. The first Android version has no in-app purchases.

## 7. Poster search and image import

- When the user runs a poster search, AKASHA opens a Google Images search page for the user's search term in a private in-app window (an InPrivate window on Windows). The search term and ordinary connection information, such as the user's IP address, are sent to Google, and the [Google Privacy Policy](https://policies.google.com/privacy) applies. This window is separate from the user's browser profile.

- "Search in browser" opens a Google or Pinterest search in the user's default browser, which is then governed by that browser's and site's policies.

- When AKASHA imports an image the user picked, or an image address proposed by the user or a connected tool, it connects directly to the site hosting the image. That site may receive ordinary connection information such as the IP address. AKASHA imports images only from public internet addresses and saves them in the Vault.

- The search term is prefilled from the Work or Series title and can be edited by the user. Apart from the search term, these features do not send the content of the user's records.

## 8. Information processed through Steam (Windows app)

The Steam version of AKASHA uses Steamworks for installation, updates, application ownership, prices, Steam Inventory, and optional transaction features. The Android app does not use Steam. AKASHA may process signals made available by Steam, including:

- Steam initialization, login, and application-entitlement status;

- Echo balance, Support Token count, and theme entitlements;

- localized prices and purchase, cancellation, or failure results; and

- order or transaction identifiers and status needed for confirmation and recovery.

Steam Inventory is the account authority for Echo, Support Tokens, and theme entitlements. The Vault and local preferences are not payment or entitlement authority.

If Support Token sales are enabled, Valve processes payment through Steam Wallet. Runic Atelier does not receive payment-card, bank-account, or other payment-instrument details. Support Tokens are receipts of voluntary support and grant no Echo, theme, feature, rank, badge, or other benefit. Echo is not sold for money, themes are unlocked only with Echo, and Astra may remain only as retired legacy Inventory residue that is neither sold nor spent.

Steam processing is governed by [Valve's Privacy Policy](https://store.steampowered.com/privacy_agreement/).

## 9. Information AKASHA does not collect or transmit

AKASHA currently does not:

- upload Vault content to a Runic Atelier server;

- use advertising, behavioral analytics, or user-tracking SDKs;

- transmit usage analytics or remote telemetry, or send error reports automatically;

- itself send personal records to an external AI service (for external tools the user connects, see section 5);

- sell or rent personal data; or

- use information received from Google APIs for advertising, credit assessment, or data brokerage, or transfer it to third parties.

Generative AI was used during development for some programming and visual assets, but the running application does not send users' records to an AI service.

## 10. Support requests and third-party services

Support is provided through Discord and email.

- Messages posted in a public Discord channel may be visible to server participants. Do not post Vault contents, personal identifiers, payment information, or sensitive diagnostics in a public channel.

- Send sensitive requests to [runicatelier@gmail.com](mailto:runicatelier@gmail.com). Messages and attachments voluntarily sent for support are retained only as long as reasonably necessary to handle the request, prevent abuse or security incidents, and satisfy legal obligations.

- Discord use is governed by the [Discord Privacy Policy](https://discord.com/privacy).

- This policy is published as a public web page, and use of that page is governed by its hosting provider's policy.

## 11. Retention, deletion, and user choices

- **Local data.** Remains in the user's Vault or on the device until the user deletes it. Users can directly inspect, edit, copy, or delete their Vault and backup files.

- **The Vault in Google Drive.** A Vault used by the Android app lives in the user's Drive; delete it there. Records deleted in the app pass through the app's trash, and Drive's own trash is emptied under Google's policies.

- **The working copy on the phone.** Cleared by clearing the app's data in Android settings or uninstalling the app. Changes not yet uploaded are lost with it (section 6.4).

- **The judgement history.** Remains after a Work is deleted; section 4 explains how to turn it off and delete it.

- **The agent desk.** How to pause it and how its files are kept is in section 5.

- **Accounts.** AKASHA creates no account of its own, so there is no AKASHA account to delete. Google access can be ended as described in section 6.5.

- **Support material.** To request access to, correction of, or deletion of support emails or attachments held by Runic Atelier, contact [runicatelier@gmail.com](mailto:runicatelier@gmail.com). Legal-retention or security exceptions may apply.

- Retention and deletion of Steam Inventory and transaction records are governed by Valve's policies and legal obligations. Discord data is governed by Discord's policies and the server's settings.

## 12. Security

AKASHA reduces central-server exposure by not collecting personal Vaults on a Runic Atelier server. Communication with Drive uses HTTPS, and access tokens are obtained per request and used only for that request. Users remain responsible for the security of their device, operating-system account, selected synchronization services (including Google Drive), backups, and any external tools they connect to the Vault. Sensitive records should not be stored in shared devices or public folders.

## 13. Children's privacy

AKASHA is not directed to children under 13, and Runic Atelier does not knowingly collect personal information from children under 13. Steam, Google Play, and local age restrictions may also apply.

## 14. Changes to this policy

If AKASHA's data practices change, this document and its effective date will be updated. The policy will be revised before introducing a central server, analytics, cloud storage, or other new external data processing. If the way AKASHA uses Google user data changes, users will be notified and asked to consent before the new use begins.

## 15. Contact

Operator: Runic Atelier (RunicAtelier)  
Email: [runicatelier@gmail.com](mailto:runicatelier@gmail.com)  
Support community: [Discord](https://discord.gg/ugwVTndHy4)

## 변경 이력 / Change history
| 시행일 / Effective | 내용 / Summary |
| --- | --- |
| 2026-12-17 | 6.2절의 볼트 식별 파일명을 실제 동작에 맞게 정정(`vault_id.json`), 7절에서 Android 포스터 검색 문구 삭제(첫 Android 버전은 포스터 검색 미지원). / Corrected the Vault identity filename in section 6.2 to `vault_id.json` as the app actually queries it, and removed the Android poster-search wording from section 7 (the first Android version has no poster search). |
| 2026-12-16 | Android 앱(Google Play)과 Google Drive 연동 추가 — 6절 신설(요청 권한, 접근 범위, 데이터 위치, 폰의 작업 사본과 동기화 기록, 접근 토큰과 연결 해지, Google Play), Google API Limited Use 문구, 나이테의 Android 현재 상태(4절), 포스터 검색의 Android 웹뷰(7절), Steam 절은 Windows 앱으로 한정(8절), 계정 삭제 안내(11절). / Android app (Google Play) and Google Drive integration added — new section 6 (permissions requested, access scope, where data goes, working copy and sync records on the phone, access tokens and disconnecting, Google Play), the Google API Limited Use statement, the judgement history's current state on Android (section 4), poster search in the Android WebView (section 7), Steam scoped to the Windows app (section 8), and account-deletion guidance (section 11). |
| 2026-12-13 | 에이전트 창구 문구를 실제 동작(모든 볼트에 존재, 끄는 대신 멈춤)에 맞춤. / Agent desk wording aligned with the shipped behaviour (present in every Vault; paused rather than switched off). |
| 2026-12-10 | 에이전트가 남길 수 있는 것(작품 메모, 작품 휴지통 이동)과 24시간 자동 저장 한도(기본 300) 반영. / Agent desk grant v2 and the daily automatic-save limit. |
| 2026-12-09 | 판단의 변화 기록(나이테), 에이전트 창구, 포스터 검색·이미지 가져오기 절 신설. / Judgement history, agent desk, and poster search sections added. |
| 2026-08-03 | Steam Inventory·Echo·테마 소유권 기준 정리. / Steam Inventory as the entitlement authority. |