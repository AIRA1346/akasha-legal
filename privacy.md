# AKASHA 개인정보처리방침 / Privacy Policy

- 시행일 / Effective date: 2026-12-13
- 운영자 / Operator: RunicAtelier
- 문의 / Contact: runicatelier@gmail.com
- 지원 커뮤니티 / Support community: https://discord.gg/ugwVTndHy4

이 문서는 AKASHA Windows 데스크톱 앱과 RunicAtelier가 직접 처리하는 지원 문의에 적용됩니다. Steam, Discord, GitHub, Google 및 사용자가 직접 연결한 외부 도구는 각각 별도의 개인정보처리방침에 따라 운영됩니다.

---

## 한국어

### 1. 핵심 요약

AKASHA는 로컬 우선 개인 아카이브 앱입니다. AKASHA 계정이나 사용자의 개인 아카이브를 보관하는 RunicAtelier 중앙 서버를 운영하지 않습니다. 사용자가 작성한 기록과 이미지는 사용자가 선택한 폴더(Vault)에 저장됩니다. 이 폴더는 PC의 로컬 폴더일 수도 있고, 사용자가 고른 Google 드라이브 같은 동기화 폴더일 수도 있습니다.

AKASHA는 별점·상태·한줄평이 바뀌기 전 값을 Vault 안에 남기는 "판단의 변화 기록(나이테)"을 기본으로 켜 둡니다(3절). 또 모든 Vault 안에 사용자가 연결한 외부 에이전트가 읽을 안내와 사본을 준비하는 "에이전트 창구"를 둡니다(4절). 두 기능 모두 RunicAtelier로 아무것도 보내지 않습니다.

Steam 기능을 사용할 때는 Valve가 제공하는 플랫폼 및 Inventory 정보가 처리됩니다. 포스터 이미지를 찾거나 가져올 때는 Google 또는 이미지가 있는 사이트에 연결합니다(5절). Discord나 이메일로 지원을 요청하면 사용자가 직접 보낸 내용만 RunicAtelier가 받습니다.

### 2. Vault와 장치에 저장되는 정보

AKASHA는 기능 제공, 파일 안전성 및 복구를 위해 다음 정보를 사용자의 Vault 또는 장치에 저장하거나 처리할 수 있습니다.

- 사용자가 선택한 Vault 폴더 경로
- Markdown 및 YAML 기록, 일기, 감상, 메모, 장소, 평점, 상태, 태그
- 사용자가 보관한 원본(예: 대화 내보내기). 대화 원본에는 다른 사람이 한 말이 들어 있을 수 있습니다.
- 사용자가 추가한 포스터와 이미지
- 판단의 변화 기록(나이테, 3절)
- 에이전트 창구의 안내 파일, 준비한 사본, 받은 제안과 영수증(4절)
- 테마, 화면 구성, 언어 등 앱 설정
- 로컬 검색 인덱스, 캐시, 휴지통, 복구 초안 및 사용자가 만든 백업
- 여러 PC에서 같은 Vault를 안전하게 쓰기 위한 기기 구분용 식별자와 기기별 작업 기록 (무작위로 만든 값이며 하드웨어 정보가 아닙니다)
- 앱 버전, 시각, 오류·결과 코드, 거래 조정 상태 등 제한된 기술 진단 정보
- Steam에서 마지막으로 확인된 Echo 잔액, Support Token 수량 및 테마 소유권의 로컬 캐시

이 정보는 사용자가 직접 백업·동기화하거나 지원 문의에 첨부하지 않는 한 RunicAtelier로 전송되지 않습니다. Vault를 동기화 폴더에 두면 그 안의 모든 파일(나이테와 창구 파일 포함)이 그 동기화 서비스의 정책에 따라 함께 동기화됩니다. 앱 제거만으로 사용자가 선택한 Vault 폴더와 별도 백업이 자동 삭제되지 않을 수 있습니다.

### 3. 판단의 변화 기록 (나이테)

- **무엇을 남기나요.** 작품·시리즈의 별점, 나의 상태, 명예의 전당, 한줄평, 그리고 인물·대상의 평점과 상태가 앱에서 바뀌면, 바뀌기 전 값과 바뀐 값을 Vault 안 `system/history/judgement_rings/` 폴더에 한 줄씩 남깁니다. 작품 화면의 "그때와 지금"에서 볼 수 있고 예전 값으로 되돌릴 수 있습니다.
- **예전 문장도 남습니다.** 한줄평을 고치거나 지워도, 고치기 전 문장이 이 기록에 남습니다.
- **작품을 지워도 남습니다.** 작품을 지우면 화면에서는 그 기록을 숨기지만 파일은 Vault에 남습니다.
- **끄는 방법.** 설정의 "이 PC에서 판단의 변화 기록하기"를 끄면 그 PC에서 새 기록만 멈춥니다. 이미 남은 기록은 지워지지 않습니다. 여러 PC에서 같은 Vault를 쓰면 PC마다 꺼야 합니다.
- **지우는 방법.** 지금은 앱 안에서 이 기록을 지우는 기능이 없습니다. 앱은 이 기록을 스스로 고치거나 지우지 않습니다. 사용자는 Vault의 다른 파일처럼 이 폴더의 파일을 직접 지울 수 있습니다.
- **밖으로 나가지 않습니다.** 이 기록은 Vault 안에만 있고 RunicAtelier나 다른 곳으로 보내지 않습니다. 에이전트 창구가 준비하는 사본에도 들어가지 않으며, Vault 안내 파일은 에이전트에게 이 폴더를 읽지 말라고 적습니다.

### 4. 에이전트 창구와 외부 도구

AKASHA 자체는 사용자의 기록을 AI 서비스로 보내지 않습니다. 다만 사용자는 직접 고른 외부 도구(AI 에이전트 등)가 Vault를 읽거나 기록을 제안하도록 연결할 수 있습니다.

- **창구는 모든 Vault에 있습니다.** 앱이 쓸 수 있는 Vault를 열면 그 안에 안내 파일(`00_AKASHA_START_HERE.txt`)과 `.agent-desk/` 폴더를 만듭니다. 안내 파일에는 Vault 폴더 이름, Vault ID, 앱이 마지막으로 연 날짜, 앱 버전과 창구 상태가 적힙니다. 창구를 쓰지 않으려면 잠시 멈출 수 있습니다.
- **준비해 두는 사본.** 에이전트가 읽기 쉽도록 `.agent-desk/map/`에 사본을 만듭니다. 기본으로 켜진 것은 서재 목록(제목, 분류, 평점, 상태, 태그, 연도)과 일기가 있는 날짜입니다. 최근 일기 본문, 감상 본문, 장소 이름과 태그는 기본으로 꺼져 있고 사용자가 켤 때만 준비합니다. 한줄평, 인용, 보관한 원본, 판단의 변화 기록, 이미지는 준비하지 않습니다. 민감한 정보로 보이는 줄은 빼고, 꺼진 항목의 사본은 비웁니다.
- **에이전트가 남기는 것.** 에이전트는 `.agent-desk/inbox/`에 파일을 넣어 사용자 대신 기록을 남기거나 고칩니다. 새로 남기는 것은 일기, 감상, 작품 메모, 장소, 작품(제목, 분류, 크레딧, 기간, 태그, 작품 상태, 사용자가 말한 상태와 평점), 아이디어·프로젝트 같은 주제, 작품의 포스터 그림입니다. 이미 있는 기록에서는 작품 본문을 쓰거나 덧붙이거나 바꾸고, 일기·메모에 덧붙이거나 바꾸고(제목 포함), 포스터를 바꾸고, 작품·일기·메모·주제(인물, 장소, 아이디어 등)를 휴지통으로 옮기고(작품을 옮기면 그 작품에만 속한 기록도 함께 옮겨집니다), 일기·메모·주제를 휴지통에서 되살립니다. 앱은 이를 설정에 따라 저장하거나(모든 에이전트를 합쳐 24시간마다 사용자가 정한 한도까지, 기본 300개) 사용자의 확인을 기다리고, 결과를 `.agent-desk/receipts/`에 남깁니다. 에이전트가 바꾼 것은 그 뒤로 기록이 다시 바뀌지 않았다면 사용자가 앱에서 하나씩 되돌릴 수 있습니다. 바뀌기 전 포스터는 그대로 남고, 휴지통으로 옮긴 것은 휴지통에서 되살릴 수 있습니다. 창구는 기록을 영구 삭제하지 않습니다. 포스터는 에이전트가 넣은 그림 파일로만 받고 이미지 주소는 받지 않습니다. 안내 파일은 에이전트에게 주소, 전화번호, 이메일, 카드·계좌 번호, 비밀번호를 쓰지 말라고 적습니다.
- **창구는 잠금이 아닙니다.** 에이전트를 사용자의 Google 드라이브 같은 저장소에 연결하면, 그 에이전트는 창구만이 아니라 그 저장소에 있는 Vault 전체를 보고 바꿀 수 있습니다. AKASHA는 이를 막을 수 없습니다. 에이전트가 앱 밖에서 기록 파일을 바꾸면 앱이 알아채고 "앱 밖에서 바뀐 기록"으로 알려 드리지만, 되돌리지는 않습니다. 이 알림에는 파일 이름과 개수만 나오고 내용은 나오지 않으며, 알림 목록은 Vault에 저장하지 않습니다.
- **PC의 명령줄 도구.** 사용자가 PC에서 직접 실행한 도구는 AKASHA의 명령줄 기능으로 기록을 읽거나 제안할 수 있습니다. 이때 다른 사람의 말이 담긴 원본은 사용자가 원본마다 켜지 않는 한 그 부분을 빼고 보여 줍니다.
- **외부 도구의 처리.** 사용자가 연결한 에이전트나 도구가 읽은 내용을 어떻게 처리하는지는 그 서비스의 개인정보처리방침이 정합니다. RunicAtelier는 그 내용을 받지 않습니다. 원하지 않는 기록은 에이전트가 접근하는 저장소에 두지 않거나, 창구를 멈추고 준비 항목을 꺼 두세요.
- **멈추면.** 창구를 잠시 멈추면 앱은 inbox 파일을 읽거나 반영하지 않고(다시 켤 때까지 그대로 기다립니다), 기다리는 요청도 자동으로 저장하지 않습니다. 준비해 둔 일기·감상·장소 사본은 비웁니다. 서재 목록과 일기 날짜 목록, 이미 저장한 기록은 바뀌지 않습니다. 앱은 에이전트가 넣은 inbox 파일을 지우지 않습니다. 자기 영수증은 짝이 되는 inbox 파일이 없어지고 영수증이 30일보다 오래되었을 때 지웁니다.

### 5. 포스터 검색과 이미지 가져오기

- 사용자가 포스터 찾기를 실행하면, 앱은 사용자가 입력한 검색어로 Google 이미지 검색 페이지를 앱 안의 비공개(InPrivate) 창에서 엽니다. 이때 검색어와 사용자의 IP 주소 등 일반적인 접속 정보가 Google에 전달되며, [Google 개인정보처리방침](https://policies.google.com/privacy)이 적용됩니다. 이 창은 사용자의 브라우저 프로필과 분리되어 있습니다.
- "브라우저에서 찾기"를 누르면 사용자의 기본 브라우저에서 Google 또는 Pinterest 검색이 열립니다. 이후는 그 브라우저와 사이트의 정책에 따릅니다.
- 사용자가 고른 이미지나, 사용자 또는 연결된 도구가 제안한 이미지 주소의 그림을 가져올 때 앱은 그 이미지가 있는 사이트에 직접 연결합니다. 그 사이트는 일반적인 접속 정보(IP 주소 등)를 받을 수 있습니다. 앱은 공개 인터넷 주소의 이미지만 가져오며, 가져온 이미지는 Vault에 저장합니다.
- 검색어는 작품이나 시리즈 제목으로 미리 채워지며 사용자가 고칠 수 있습니다. 이 기능들은 검색어 외에 사용자의 기록 내용을 보내지 않습니다.

### 6. Steam을 통해 처리되는 정보

Steam 버전의 AKASHA는 설치, 업데이트, 앱 소유 상태, 가격, Steam Inventory 및 선택적 거래 기능을 위해 Steamworks를 사용합니다. AKASHA는 Steam이 제공하는 다음과 같은 신호를 처리할 수 있습니다.

- Steam 초기화·로그인·앱 이용 권한 상태
- Echo 잔액, Support Token 수량 및 테마 소유권
- 현지화된 가격과 구매·취소·실패 결과
- 거래 확인과 복구에 필요한 주문·거래 식별자 및 상태

Steam Inventory는 Echo, Support Token 및 테마 소유권의 계정 기준 정보입니다. Vault와 로컬 설정은 결제 또는 소유권의 기준으로 사용되지 않습니다.

Support Token 판매가 활성화되는 경우 결제는 Steam Wallet에서 Valve가 처리합니다. RunicAtelier는 카드번호, 은행계좌 또는 그 밖의 결제수단 정보를 받지 않습니다. Support Token은 자발적 후원의 기록이며 Echo, 테마, 기능, 등급, 배지 또는 그 밖의 혜택을 제공하지 않습니다. Echo는 현금으로 판매되지 않으며 테마는 Echo로만 해금됩니다. Astra는 판매되거나 사용되지 않는 과거 Inventory 잔여 항목일 수 있습니다.

Steam의 개인정보 처리에는 [Valve 개인정보처리방침](https://store.steampowered.com/privacy_agreement/)이 적용됩니다.

### 7. 수집하거나 전송하지 않는 정보

현재 AKASHA는 다음을 하지 않습니다.

- RunicAtelier 서버로 Vault 내용 업로드
- 광고, 행동 분석 또는 사용자 추적 SDK 사용
- 사용 통계나 원격 텔레메트리 전송
- 앱이 직접 개인 기록을 외부 AI 서비스로 전송 (사용자가 연결한 외부 도구는 4절)
- 개인 데이터를 판매하거나 대여

생성형 AI는 개발 과정에서 일부 프로그래밍과 시각 자산 제작에 사용되었지만, 앱 실행 중 사용자의 기록을 AI 서비스로 보내지는 않습니다.

### 8. 지원 문의와 제3자 서비스

지원은 Discord와 이메일을 통해 제공됩니다.

- Discord 공개 채널에 작성한 내용은 서버 참여자에게 보일 수 있습니다. Vault 원문, 개인 식별정보, 결제정보 또는 민감한 진단 자료를 공개 채널에 게시하지 마세요.
- 민감한 문의는 runicatelier@gmail.com으로 보내세요. 사용자가 지원을 위해 직접 보낸 메시지와 첨부파일은 문의 처리, 보안·오용 방지 및 법적 의무 이행에 합리적으로 필요한 기간 동안만 보관합니다.
- Discord 사용에는 [Discord 개인정보처리방침](https://discord.com/privacy)이 적용됩니다.
- 이 정책 문서는 GitHub에 공개되어 있으며, 해당 페이지 이용에는 GitHub의 개인정보처리방침이 적용됩니다.

### 9. 보관, 삭제 및 사용자의 선택

로컬 데이터는 사용자가 삭제할 때까지 사용자의 Vault나 장치에 남습니다. 사용자는 Vault와 백업 파일을 직접 열람, 수정, 복사 또는 삭제할 수 있습니다. 판단의 변화 기록은 작품을 지워도 남으며, 끄고 지우는 방법은 3절에 있습니다. 에이전트 창구를 멈추는 방법과 창구 파일의 보관은 4절에 있습니다.

Steam Inventory와 거래 기록의 보관·삭제는 Valve의 정책과 법적 의무에 따릅니다. Discord 데이터는 Discord의 정책과 서버 설정에 따릅니다.

RunicAtelier가 보유한 지원 이메일이나 첨부파일의 열람, 정정 또는 삭제를 요청하려면 runicatelier@gmail.com으로 연락하세요. 법적 보존 의무나 보안상 필요한 예외가 있을 수 있습니다.

### 10. 보안

AKASHA는 개인 Vault를 중앙 서버에 모으지 않아 서버 유출 범위를 줄입니다. 다만 장치, 운영체제 계정, 사용자가 선택한 동기화 서비스, 백업, 그리고 Vault에 연결한 외부 도구의 보안은 사용자가 관리해야 합니다. 공유 장치나 공개 폴더에는 민감한 기록을 보관하지 않는 것이 좋습니다.

### 11. 아동의 개인정보

AKASHA는 만 13세 미만의 아동을 대상으로 하지 않으며, RunicAtelier는 만 13세 미만 아동의 개인정보를 고의로 수집하지 않습니다. Steam 및 거주 지역의 연령 제한이 별도로 적용될 수 있습니다.

### 12. 정책 변경

AKASHA의 데이터 처리 방식이 변경되면 이 문서와 시행일을 갱신합니다. 중앙 서버, 분석, 클라우드 저장 또는 새로운 외부 데이터 처리가 추가되는 경우 공개 전에 정책을 수정합니다.

---

## English

### 1. Summary

AKASHA is a local-first personal archive application. It does not require an AKASHA account, and RunicAtelier does not operate a central server that stores users' personal archives. Records and images created by the user are stored in a folder the user selects (the Vault). This may be a local folder on the PC or a synchronization folder the user chooses, such as Google Drive.

AKASHA keeps the value a rating, status or one-line review had before it changed, in the Vault, as the "judgement history (rings)", on by default (section 3). Every Vault also has an "agent desk" that prepares a guide and copies for external agents the user connects (section 4). Neither feature sends anything to RunicAtelier.

When Steam features are used, AKASHA processes platform and Inventory information made available by Valve. When the user searches for or imports a poster image, AKASHA connects to Google or to the site hosting the image (section 5). If a user requests support through Discord or email, RunicAtelier receives only the information the user chooses to send.

### 2. Information stored in the Vault and on the device

AKASHA may store or process the following information in the user's Vault or on the user's device to provide features, protect files, and support recovery:

- the path to the Vault folder selected by the user;
- Markdown and YAML records, diaries, reflections, notes, places, ratings, status, and tags;
- originals the user chooses to keep (for example, a conversation export), which may contain other people's words;
- posters and images added by the user;
- the judgement history (rings, section 3);
- agent desk guide files, prepared copies, received proposals, and receipts (section 4);
- application preferences such as theme, layout, and language;
- local search indexes, caches, trash, recovery drafts, and backups created by the user;
- device identifiers and per-device operation records used to share one Vault safely across several PCs (randomly generated, not hardware information);
- limited technical diagnostics such as application version, timestamps, error or result codes, and transaction-reconciliation state; and
- a local cache of the last Steam-verified Echo balance, Support Token count, and theme entitlements.

This information is not transmitted to RunicAtelier unless the user independently backs it up or synchronizes it through another service, or chooses to attach it to a support request. If the Vault is in a synchronization folder, every file in it, including the judgement history and agent desk files, is synchronized under that service's policies. Uninstalling the application may not automatically delete a separately selected Vault folder or backups.

### 3. Judgement history (rings)

- **What is kept.** When a rating, my status, hall-of-fame mark or one-line review of a Work or Series, or the rating or state of a person or subject, changes in the app, AKASHA appends the earlier and new values to the `system/history/judgement_rings/` folder inside the Vault. The user can view them under "Then and now" and restore an earlier value.
- **Earlier wording is kept.** If the user edits or removes a one-line review, the earlier text remains in this history.
- **It outlives deleting a Work.** When a Work is deleted, the app hides its history, but the files remain in the Vault.
- **Turning it off.** Turning off "Record judgement changes on this PC" in Settings stops new entries on that PC only. Existing entries are not deleted. If several PCs use the same Vault, it must be turned off on each PC.
- **Deleting it.** The app currently has no in-app way to delete this history, and the app never edits or deletes it on its own. The user can delete the files in this folder directly, like any other Vault file.
- **It stays in the Vault.** This history is not sent to RunicAtelier or anywhere else. It is not included in the copies prepared for the agent desk, and the Vault's guide file tells agents not to read this folder.

### 4. Agent desk and external tools

AKASHA itself does not send the user's records to any AI service. The user may, however, connect external tools of their choice (such as AI agents) to read the Vault or propose records.

- **Every Vault has the desk.** When AKASHA opens a Vault it can write to, it creates a guide file (`00_AKASHA_START_HERE.txt`) and a `.agent-desk/` folder in it. The guide file shows the Vault folder name, Vault ID, the date AKASHA last opened it, the app version and the desk's state. A user who does not want the desk can pause it.
- **Prepared copies.** To make reading easier for agents, AKASHA writes copies to `.agent-desk/map/`. On by default: the library list (titles, categories, ratings, statuses, tags, years) and the dates that have diary entries. Off by default and prepared only if the user turns them on: recent diary text, reflection text, and place names and tags. One-line reviews, quotes, kept originals, the judgement history, and images are never prepared. Lines that look sensitive are left out, and copies of items that are turned off are emptied.
- **What agents leave.** By putting a file into `.agent-desk/inbox/`, an agent records or changes things on the user's behalf. New records it can leave are diaries, reflections, notes on a work, places, works (title, categories, credits, years, tags, the work's status, and the status and rating the user stated), subjects such as ideas or projects, and a work's poster picture. On existing records it can write, append to or replace a work's main text, append to or replace a diary or memo (including its title), replace a poster, move a work, diary, memo or subject (such as a person, place or idea) to the trash (trashing a work also trashes the records that belong only to it), and bring a diary, memo or subject back from the trash. AKASHA saves each request according to the user's settings (within one limit on automatic saves in any 24 hours that the user sets for all agents together, 300 by default) or waits for the user's review, and writes the outcome to `.agent-desk/receipts/`. The user can undo each agent change in the app as long as the record has not changed since. The earlier poster stays, and anything moved to the trash can be restored from the trash; the desk never permanently deletes a record. Posters are accepted only as picture files the agent leaves, never as image addresses. The guide tells agents not to write addresses, phone numbers, e-mail, card or account numbers, or passwords.
- **The desk is not a lock.** If an agent is connected to storage such as the user's Google Drive, it can see and change the whole Vault in that storage, not only the desk. AKASHA cannot prevent this. If an agent changes record files outside the app, AKASHA notices and reports "records changed outside the app," but does not revert them. These notices show file names and counts only, never content, and the list of notices is not saved to the Vault.
- **Command-line tools on the PC.** Tools the user runs on the PC can read or propose records through AKASHA's command-line features. Other people's words in kept originals are withheld from those answers unless the user turns sharing on for that original.
- **Processing by external tools.** How a connected agent or tool handles what it reads is governed by that service's privacy policy. RunicAtelier does not receive that content. Keep records you do not want an agent to see out of storage it can access, or pause the desk and turn its prepared items off.
- **Pausing it.** While the desk is paused, AKASHA does not read or apply files in the inbox (they wait until the desk is resumed) and does not save waiting requests automatically. It empties the prepared diary, reflection and place copies; the library list, the list of diary days and records already saved do not change. AKASHA does not delete the inbox files agents leave; it deletes one of its own receipts once the matching inbox file is gone and the receipt is more than 30 days old.

### 5. Poster search and image import

- When the user runs a poster search, AKASHA opens a Google Images search page for the user's search term in a private (InPrivate) in-app window. The search term and ordinary connection information, such as the user's IP address, are sent to Google, and [Google's Privacy Policy](https://policies.google.com/privacy) applies. This window is separate from the user's browser profile.
- "Search in browser" opens a Google or Pinterest search in the user's default browser, which is then governed by that browser's and site's policies.
- When AKASHA imports an image the user picked, or an image address proposed by the user or a connected tool, it connects directly to the site hosting the image. That site may receive ordinary connection information such as the IP address. AKASHA imports images only from public internet addresses and saves them in the Vault.
- The search term is prefilled from the Work or Series title and can be edited by the user. Apart from the search term, these features do not send the content of the user's records.

### 6. Information processed through Steam

The Steam version of AKASHA uses Steamworks for installation, updates, application ownership, prices, Steam Inventory, and optional transaction features. AKASHA may process signals made available by Steam, including:

- Steam initialization, login, and application-entitlement status;
- Echo balance, Support Token count, and theme entitlements;
- localized prices and purchase, cancellation, or failure results; and
- order or transaction identifiers and status needed for confirmation and recovery.

Steam Inventory is the account authority for Echo, Support Tokens, and theme entitlements. The Vault and local preferences are not payment or entitlement authority.

If Support Token sales are enabled, Valve processes payment through Steam Wallet. RunicAtelier does not receive payment-card, bank-account, or other payment-instrument details. Support Tokens are receipts of voluntary support and grant no Echo, theme, feature, rank, badge, or other benefit. Echo is not sold for money, themes are unlocked only with Echo, and Astra may remain only as retired legacy Inventory residue that is neither sold nor spent.

Steam processing is governed by [Valve's Privacy Policy](https://store.steampowered.com/privacy_agreement/).

### 7. Information AKASHA does not collect or transmit

AKASHA currently does not:

- upload Vault content to a RunicAtelier server;
- use advertising, behavioral analytics, or user-tracking SDKs;
- transmit usage analytics or remote telemetry;
- itself send personal records to an external AI service (for external tools the user connects, see section 4); or
- sell or rent personal data.

Generative AI was used during development for some programming and visual assets, but the running application does not send users' records to an AI service.

### 8. Support requests and third-party services

Support is provided through Discord and email.

- Messages posted in a public Discord channel may be visible to server participants. Do not post Vault contents, personal identifiers, payment information, or sensitive diagnostics in a public channel.
- Send sensitive requests to runicatelier@gmail.com. Messages and attachments voluntarily sent for support are retained only as long as reasonably necessary to handle the request, prevent abuse or security incidents, and satisfy legal obligations.
- Discord use is governed by the [Discord Privacy Policy](https://discord.com/privacy).
- This policy is publicly hosted on GitHub, and use of the hosting page is governed by GitHub's privacy policy.

### 9. Retention, deletion, and user choices

Local data remains in the user's Vault or on the device until the user deletes it. Users can directly inspect, edit, copy, or delete their Vault and backup files. The judgement history remains after a Work is deleted; section 3 explains how to turn it off and delete it. How to pause the agent desk and how its files are kept is in section 4.

Retention and deletion of Steam Inventory and transaction records are governed by Valve's policies and legal obligations. Discord data is governed by Discord's policies and the server's settings.

To request access to, correction of, or deletion of support emails or attachments held by RunicAtelier, contact runicatelier@gmail.com. Legal-retention or security exceptions may apply.

### 10. Security

AKASHA reduces central-server exposure by not collecting personal Vaults on a RunicAtelier server. Users remain responsible for the security of their device, operating-system account, selected synchronization services, backups, and any external tools they connect to the Vault. Sensitive records should not be stored in shared devices or public folders.

### 11. Children's privacy

AKASHA is not directed to children under 13, and RunicAtelier does not knowingly collect personal information from children under 13. Steam and local age restrictions may also apply.

### 12. Changes to this policy

If AKASHA's data practices change, this document and its effective date will be updated. The policy will be revised before introducing a central server, analytics, cloud storage, or other new external data processing.
