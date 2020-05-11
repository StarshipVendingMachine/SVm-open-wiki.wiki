# twitch api [docs link](https://dev.twitch.tv/docs)
> 현재 v5 일명 kraken 과 new api helix가 같이 사용되고 있지만 향후 kraken은 deprecated 예정. 내용에 차이가 많아 karaken과 helix 둘다 정리. 

    
    
## IRC

#### tmi.js
스트림의 채팅정보를 가져올수있음
* 메세지
* 유저이름
* 이모티콘 및 뱃지정보

    
   

# Helix - new api

## Clips

#### 클립정보
```javascript
GET https://api.twitch.tv/helix/clips
```
* 제목
* 클립 url
* embed url
* 브로드캐스터 이름
* 큐레이터 이름
* 뷰카운트
* 썸네일


* Create Entitlement Grants Upload URL
* Get Code Status



## Game

#### 인기있는 게임
```javascript
GET https://api.twitch.tv/helix/games/top
```
* 현재 시청자수로 가장인기있는 게임의 리스트를 호출


#### id 또는 이름을 통하여 게임정보를 호출
```javascript
GET https://api.twitch.tv/helix/games
```
 

## Streams

#### 스티림 정보호출
```javascript
GET https://api.twitch.tv/helix/streams
```
* 이름
* 제목
* 시청자수
* 썸네일
* 시작시간

#### 스트림의 태그 정보를 호출
```javascript
GET https://api.twitch.tv/helix/tags/streams
```
* 태그정보


## Users

#### 유저 id를 팔로워 정보를 호출
```javascript
// 특정 id로 부터 팔로워 되는 유저들
GET https://api.twitch.tv/helix/users/follows?from_id=<user ID>

// 특정 id를 팔로우 하는 유저들
GET https://api.twitch.tv/helix/users/follows?to_id=<user ID>
```

## Videos

#### 비디오 정보를 videoId, userId, gameId 를 통하여 호출
```javascript
GET https://api.twitch.tv/helix/videos
```

* 유저이름
* 제목
* 설명
* 등록일
* url
* 뷰카운트
* 영상시간






# Kraken - v5

## Channel

#### 채널 정보
```javascript
GET https://api.twitch.tv/kraken/channels/<channel ID>
```
* 채널이름
* 팔로워수
* 로고
* 이름
* url
* 뷰카운트

#### 채널 팔로워
```javascript
GET https://api.twitch.tv/kraken/channels/<channel ID>/follows
```
* 전체 팔로워수
* 팔로워 유저정보
    * 이름
    * 로고
    * 생성일
    * 최신수정일


#### 채널 팀 정보
```javascript
GET https://api.twitch.tv/kraken/channels/<channel ID>/teams
```
* 이름
* 정보
* 로고
* 배경이미지
* 배너
* 생성일
* 수정일


#### 채널 비디오 정보
```javascript
GET https://api.twitch.tv/kraken/channels/<channel ID>/videos
```

* 제목
* 설명
* 생성일
* 수정일
* 등록일
* 뷰카운트
* url
* 채널 이름
* fps 정보
* 게임이름
* 길이
* 썸네일

    
## Chat

#### 채널의 뱃지정보
```javascript
GET https://api.twitch.tv/kraken/chat/<channel ID>/badges
```
* admin, broadcaster, global_mod, mod, staff, subscriber, turbo 의 분류로 이미지 제공
    
#### 채널의 이모티콘
```javascript
GET https://api.twitch.tv/kraken/chat/emoticons
```
* 이모티콘의 이미지 제공
    
    
## Clips

#### 클립 정보
```javascript
GET https://api.twitch.tv/kraken/clips/<slug>
```
* 영상 진행자
    * 이름, 채널url, 로고
* 큐레이터
    * 이름, 채널url, 로고
* vod
    * url
* 제목, 뷰카운트, 시간, 썸네일 정보


#### 인기있는 클립 정보
```javascript
GET https://api.twitch.tv/kraken/clips/top
```
> 특정 채널, 게임으로 필터링 가능

* 영상 진행자
    * 이름, 채널url, 로고
* 큐레이터
    * 이름, 채널url, 로고
* vod
    * url
* 제목, 뷰카운트, 시간, 썸네일 정보
    

## Game

#### 인기게임
```javascript
GET https://api.twitch.tv/kraken/games/top
```
* 총 게임수
* 게임정보
* 채널수
* 뷰어카운트


## Search

#### 채널 검색
```javascript
GET https://api.twitch.tv/kraken/search/channels?query=<URL encoded search query>
```
* 총 채널수
* 채널 이름
* 팔로워수
* 게임이름
* 프로파일 배너
* url
* 비디오 배너
* 뷰카운트
    
    
#### 게임 검색
```javascript
GET https://api.twitch.tv/kraken/search/games?query=<URL encoded search query>
```
* 게임이름
* 로고
* 썸네일

#### 스트림 검색
```javascript
GET https://api.twitch.tv/kraken/search/streams?query=<URL encoded search query>
```

* 채널정보
* 게임이름
* 프리뷰 이미지
* 뷰카운트
* 평균 fps
    
    
## Streams

#### 채널아이디를 통하여 스트림중이라면 정보를 제공
```javascript
GET https://api.twitch.tv/kraken/streams/<channel ID>
```
* 게임이름
* 생성일
* 프리뷰 이미지
* 채널 정보
    * 이름
    * 생성, 수정일
    * 로고,
    * url
    * 게임이름
    * 뷰카운트
    * 팔로워
    

#### 모든 스트림 정보
```javascript
GET https://api.twitch.tv/kraken/streams/
```
* 게임이름
* 생성일
* 프리뷰 이미지
* 채널 정보

## Teams

#### 모든 팀들의 정보
```javascript
GET https://api.twitch.tv/kraken/teams
```
* 이름
* 배너 이미지
* 로고
* 수정일

#### 특정 팀의 정보
```javascript
GET https://api.twitch.tv/kraken/teams/<team name>
```
* 이름
* 배너 이미지
* 로고
* 수정일
* 팀 유저들의 정보
    * 이름
    * 게임이름
    * url
    * 프로파일 이미지
    * 뷰카운트
    * 팔로워수

## Users

#### id를 통하여 특정 유저정보
```javascript
GET https://api.twitch.tv/kraken/users/<user ID>
``` 
* 바이오
* 이름
* 이메일
* 이메일 인증여부
* 로고
* 생성, 수정일
* 알람성정
    * 이메일
    * 푸시
* 파트너 유무
* 트위터연결정보

#### 특정유저가 팔로우 하는 채널정보
```javascript
GET https://api.twitch.tv/kraken/users/<user ID>/follows/channels
```
* 총 채널팔로우 카운트
* 채널정보


#### 특정유저가 특정채널을 팔로우 하는지 체크
```javascript
GET https://api.twitch.tv/kraken/users/<user ID>/follows/channels/<channel ID>
```
* 팔로우 하고 있다면 채널 정보를 제공
* 팔로우 하지 않는다면 404 에러


## Videos

#### 특정 비디오 정보
```javascript
GET https://api.twitch.tv/kraken/videos/<video ID>
```
* 제목
* 이름
* 설명
* 길이
* 프리뷰, 썸네일 이미지,
* 생성, 수정, 등록일
* 태그리스트
* url
* 뷰카운트
* 브로드캐스터 정보
* 채널 정보
* fps 정보


#### 인기 비디오 정보
```javascript
GET https://api.twitch.tv/kraken/videos/top
```
* 비디오 정보
