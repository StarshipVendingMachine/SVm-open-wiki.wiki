## [api docs](https://developer.vimeo.com/api/reference)
by bohyun.jo@insertcoin.me
> 자세한 response 확인은 링크를 걸어두었음<br>
> 주요 기능들 위주로 나열함 


## [가이드라인](https://developer.vimeo.com/guidelines)
> [rate-limiting 자세히 보기](https://developer.vimeo.com/guidelines/rate-limiting)


### 비디오 정보
```javascript
GET https://api.vimeo.com/videos/{video_id}
```
[비디오 정보 레퍼런스](https://developer.vimeo.com/api/reference/videos#get_video)
* 카테고리
* 사이즈
* 생성시간
* 설명
* 영상길이(초)
* 제목
* 비디오 소유자 
* 태그 ...

---
### 카테고리
```javascript
GET https://api.vimeo.com/categories/{category}
```
[카테고리 레퍼런스](https://developer.vimeo.com/api/reference/categories#get_category)
* 링크
* 상위카테고리
* 하위카테고리
* 비디오 수 ...

---
### 채널 정보
```javascript
GET https://api.vimeo.com/channels/{channel_id}
```
[채널정보 레퍼런스](https://developer.vimeo.com/api/reference/channels#get_channel)
* 링크
* 유저 수
* 비디오 수 ...

---
### 좋아요유저 정보
```javascript
GET https://api.vimeo.com/videos/{video_id}/likes
GET https://api.vimeo.com/channels/{channel_id}/videos/{video_id}/likes
```
[좋아요 레퍼런스](https://developer.vimeo.com/api/reference/likes#get_video_likes)
* 생성시간
* 성별
* 지역
* 좋아요유저 링크 ...

---
### 라이브
```javascript
GET https://api.vimeo.com/users/{user_id}/live_events/{live_event_id}
GET https://api.vimeo.com/live_events/{live_event_id}
GET https://api.vimeo.com/me/live_events/{live_event_id}
```
[라이브 레퍼런스](https://developer.vimeo.com/api/reference/live#get_live_event)
* 라이브채팅 공개 여부
* 영상 정보
* 미리보기 이미지
* 제목
* uri
* 소유자 ...


---
### 태그
```javascript
GET https://api.vimeo.com/tags/{word}
```
[태그 레퍼런스](https://developer.vimeo.com/api/reference/tags#get_tag)
* 관련 동영상 정보
* uri
* 태그에 연결된 비디오 수 ...


---
### 그룹(비메오 내 커뮤니티)
```javascript
GET https://api.vimeo.com/groups/{group_id}
```
[그룹 레퍼런스](https://developer.vimeo.com/api/reference/groups#get_group)
* 그룹설명
* 그룹 유저정보
* uri
* 비디오 수
* 그룹이미지
* 그룹소유자
