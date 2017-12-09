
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

*2. Management 데이터베이스*
<pre><code>create database snspro;</code></pre>
<br>

*2.4 reply 테이블*
<pre><code>create or replace table reply (
           rid int, 
           post_pid int, 
           rp_user_uid int, 
           contents varchar(50), 
           rdate date current_timestamp(),
           primary key(rid),
           foreign key(post_pid) references post(pid)
           foreign key(rp_user_uid) references users(uid)
           );
</code></pre>
<br>

*2.5 message 테이블*
<pre><code>create or replace table message (
           mid int,
           from_uid int,
           to_uid int,
           contents varchar(50),
           date current_timestamp(),
           check tinyint(1),
           primary key(mid),
           foreign key(from_uid) references users(uid),
           foreign key(to_uid) references users(uid)
           );
</code></pre>
<br>

*2.6 Alarm 테이블*
<pre><code>create or replace table Alarm (
          aid int,
          to_uid int,
          alarm_rid int,
          division int(5),
          check tinyint(1),
          aid primary key,
          foreign key(to_uid) references users(uid),
          foreign key(alarm_rid) references reply(rid)
           );
</code></pre>  