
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
<pre><code>Create table Users( 
           uid int not null auto_increment primary key, 
           loginid varchar(20), 
           password varchar(20), 
           email varchar(20), 
           nick varchar(20)
           );
</code></pre>
<br>

*2.2 follow 테이블*
<pre><code>Create table follow(
           from_uid int not null, 
           to_uid int not null, 
           constraint fkfk 
           foreign key(from_uid) references users(uid)
           foreign key(to_uid) references users(uid)
           );
</code></pre>
<br>
*2.3 Post 테이블*
<pre><code>Create table Post(
           pid int not null primary key, 
           contents varchar(100), 
           user_uid int,
           pdate date default current_timestamp); 
           foreign key(user_uid) references users(uid)
           );
</code></pre>
<br>

*2.4 reply 테이블*
<pre><code>create or replace table reply ( -- 댓글 테이블
           rid int,  -- 댓글 번호
           post_pid int, -- 포스트 번호
           rp_user_uid int, -- 댓글단유저번호
           contents varchar(50), -- 댓글컨텐츠
           rdate date current_timestamp(), -- 날짜
           primary key(rid),
           foreign key(post_pid) references post(pid)
           foreign key(rp_user_uid) references users(uid)
           );
</code></pre>
<br>

*2.5 message 테이블*
<pre><code>create or replace table message ( -- 쪽지 테이블
           mid int, -- 쪽지 번호
           from_uid int, -- from_유저번호
           to_uid int, -- to_유저번호
           contents varchar(50), -- 쪽지컨텐츠
           date current_timestamp(), -- 날짜
           check tinyint(1), -- 체크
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
          check tinyint(1), -- 체크
          aid primary key,
          foreign key(to_uid) references users(uid),
          foreign key(alarm_rid) references reply(rid)
          );
</code></pre>  