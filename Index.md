*1. 이름 정하기*
<pre><code>1.1 데이터베이스 명 : snspro
1.2 프로젝트 명 : sns_project
1.3 패키지 명 : com.spro.*</code></pre>


*2. 데이터베이스 설계*
<pre><code>2.1 유저(Users)
> PK 유저번호(uid / int auto_increment), 로그인ID(loginid / str 20), 비밀번호(password/ str 20), 이메일(email / str 30), 닉네임(nick / str 20)
2.2 팔로우(follow) //유저 테이블과 연결
> from_유저번호(from_uid / int not null), to_유저번호(to_uid / int not null)
2.3 포스트(Post)
> PK 포스트번호(pid/ int), 컨텐츠(contents/ str 100), FK 유저번호(user_uid/ int), 날짜(pdate / date current_timestamp()) 
2.4 댓글(Reply) //포스트 테이블과 연결
> PK 댓글번호(rid / int), FK 포스트번호(post_pid / int), FK 댓글단유저번호(rp_user_uid / int), 컨텐츠(contents / str 50), 날짜(rdate / date current_timestamp())
2.5 쪽지(Message) //유저테이블과 연결
> PK 쪽지번호(mid / int), FK from_유저번호(from_uid / int) FK to_유저번호(to_uid / int), 컨텐츠(contents / str 50), 날짜(date / date current_timestamp()), 체크(check / tinyint(1))
2.6 알림(Alarm) //유저 테이블과 댓글 테이블을 연결
> PK 알림번호(aid / int), FK to_유저번호(to_uid / int), FK 댓글번호(alarm_rid / int), 구분(division / int //1은 팔로우 알림, 2는 쪽지 알림, 3은 댓글알림, 4는 따봉알림), 체크(check / tinyint(1)) </code></pre>