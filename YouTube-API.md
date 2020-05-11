# YouTube API
by hwa.hyeon@insertcoin.me
> 유튜브 API는 할당량(Quota)이 있어서 계산하고 써야함

> 유튜브 실시간라이브/시청/채널 에서 할 수 있는 기능은 거의다 가능함

## Data 
(https://developers.google.com/youtube/v3/docs)

**1. Channels**
* list
  * by channel ID 
  * by YouTube username 
  * my channel

**2. ChannelSections**
: 채널 내 섹션
* list
  * by channel ID
  * my channel

**3. CommentThreads**
: 댓글답글 묶음
* list
  * by video ID
  * by channel ID

**4. Comment**
: 개별 댓글/답글
* list
  * by ID
  * by parent ID

**5. Playlists**
: 재생목록
* list
  * by ID
  * by channel ID
  * my playlist
* insert
* delete

**6. PlaylistItems**
: 재생목록 내 아이템
* list
  * by ID
  * my playlist ID
* insert
* delete

**7. Search**
* list

**8. Subscriptions**
: 구독
* list
  * by channel ID
  * by ID
  * mine
  * my Subscribers

**9. Videos**
: 개별 비디오
* list
* rate : 좋아요/싫어요/해제
* reportAbuse : 신고


## LiveStreaming 
(https://developers.google.com/youtube/v3/live/docs)

**1. LiveBroadcasts**
: 라이브 스트리밍 이벤트
* list
  * by ID
  * by broadcast status
  * my broadcasts
* control

**2. LiveChatBans**
: 채팅에서 특정 사용자 참여금지/해제
* insert
  * Permanently : 영구정지
  * Temporarily : 일시정지
* delete

**3. LiveChatMessages**
: 채팅, 라이브스트리밍 종료되면 사용 불가
* list
* insert
* delete

**4. LiveChatModerators**
: 채팅 중재자 설정, 채팅 소유자만 가능
* list
* insert
* delete

**5. SuperChatEvents**
: 슈퍼챗, 30일 전 데이터까지 불러올 수 있음
* list