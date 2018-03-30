
*1. USER 생성*
<pre><code>show databases;
use —;

create database snspro;
drop database snspro;

create user 'bluecoco'@'localhost' identified by 'tiger';
drop user username [cascade : 삭제할 계정에 관련된 모든 스키마가 삭제];

GRANT ALL PRIVILEGES ON snspro.* TO username@localhost;
REVOKE ALL PRIVILEGES ON snspro.* FROM username@localhost;

flush privileges; </code></pre><br>

*2. snspro 데이터베이스*
<pre><code>create database snspro;</code></pre>
<br>

*2.1 Users 테이블*
<pre><code>create or replace table users( -- 유저 테이블 
           uid int primary key auto_increment, -- 유저번호
           loginid varchar(20), -- 로그인ID
           password varchar(60), -- 비밀번호
           email varchar(20), -- 이메일
           nick varchar(20), -- 닉네임
           user_del enum('N','Y') not null default 'N' -- 회원탈퇴 여부
           );
</code></pre>
<br>

*2.2 follow 테이블*
<pre><code>create or replace table follow( -- 팔로우
           from_uid int not null, -- from_유저번호
           to_uid int not null, -- to_유저번호
           foreign key(from_uid) references users(uid), 
           foreign key(to_uid) references users(uid)
           );
</code></pre>
<br>

*2.3 Post 테이블*
<pre><code>create or replace table post( -- 포스트 테이블
           pid int primary key auto_increment, -- 포스트 번호
           contents varchar(100), -- 컨텐츠
           user_uid int, -- 유저번호
           pdate datetime default current_timestamp, -- 날짜
           foreign key(user_uid) references users(uid)
           );
</code></pre>
<br>

*2.3.1 Post_file 테이블*
<pre><code>create or replace table post_file ( -- 포스트 파일 관리 테이블
	pid int(10) not null,  -- 포스트 번호
	group_key varchar(32) not null,  -- 그룹키
	file_key int(11) unsigned zerofill not null,  -- 파일키
	file_realname varchar(200) null default null,  -- 실제파일명
	file_name varchar(200) null default null,  -- 파일명
	file_path varchar(200) null default null,  -- 파일경로
	file_length int(11) null default null,  -- 파일용량
	file_type varchar(200) null default null,  -- 파일타입
	del_yn varchar(1) null default null,  -- 삭제유무
	reg_id varchar(30) null default null,  -- 등록자ID
	reg_date date null default null,  -- 등록일자
	chg_id varchar(30) null default null,  -- 수정자ID
	chg_date date null default null,  -- 수정일자
	primary key(group_key, file_key),
	foreign key(pid) references post(pid)
);  </code></pre>
<br>

*2.4 reply 테이블*
<pre><code>create or replace table reply ( -- 댓글 테이블
           rid int auto_increment,  -- 댓글 번호
           post_pid int, -- 포스트 번호
           rp_user_uid int, -- 댓글단유저번호
           contents varchar(50), -- 댓글컨텐츠
           rdate datetime  default current_timestamp, -- 날짜
           primary key(rid),
           foreign key(post_pid) references post(pid),
           foreign key(rp_user_uid) references users(uid)
           );
</code></pre>
<br>

*2.4.1 reply_file 테이블*
<pre><code>create or replace table reply_file ( -- 댓글 파일 관리 테이블
	rid int(10) not null,  -- 댓글 번호
	group_key varchar(32) not null,  -- 그룹키
	file_key int(11) unsigned zerofill not null,  -- 파일키
	file_realname varchar(200) null default null,  -- 실제파일명
	file_name varchar(200) null default null,  -- 파일명
	file_path varchar(200) null default null,  -- 파일경로
	file_length int(11) null default null,  -- 파일용량
	file_type varchar(200) null default null,  -- 파일타입
	del_yn varchar(1) null default null,  -- 삭제유무
	reg_id varchar(30) null default null,  -- 등록자ID
	reg_date date null default null,  -- 등록일자
	chg_id varchar(30) null default null,  -- 수정자ID
	chg_date date null default null,  -- 수정일자
	primary key(group_key, file_key),
	foreign key(rid) references reply(rid)
);
</code></pre>
<br>

*2.5 Message 테이블*
<pre><code>create or replace table message ( -- 쪽지 테이블
           mid int auto_increment, -- 쪽지 번호
           from_uid int, -- from_유저번호
           to_uid int, -- to_유저번호
           from_del enum('N','Y') not null default 'N', -- from 삭제여부
           to_del enum('N','Y') not null default 'N', -- to 삭제여부
	   contents varchar(300), -- 쪽지컨텐츠
           mdate datetime default current_timestamp, -- 날짜
           primary key(mid),
           foreign key(from_uid) references users(uid),
           foreign key(to_uid) references users(uid)
           );
</code></pre>
<br>

*2.6 Alarm 테이블*
<pre><code>create or replace table alarm ( -- 알림 테이블
          aid int, -- 알림 번호
          to_uid int, -- to_유저번호
          alarm_rid int, -- 댓글번호
          division int(5), -- 구분
          checking tinyint(1), -- 체크
          primary key(aid),
          foreign key(to_uid) references users(uid),
          foreign key(alarm_rid) references reply(rid)
          );
</code></pre>  