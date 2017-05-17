Bad Bot blocking and rate liming configuration outlined [here](https://community.centminmod.com/threads/blocking-bad-or-aggressive-bots.6433/)

Doing siege tests using blcoked user agent HTTPtack

with Cloudflare returns 520 http status code as Cloudflare would receive 444 status from Centmin Mod Nginx backend which is no response
```
 siege -vb -c1 -r5 -A "HTTrack" http://domain.com
** SIEGE 4.0.2
** Preparing 1 concurrent users for battle.
The server is now under siege...
HTTP/1.1 520     0.45 secs:    6051 bytes ==> GET  /
HTTP/1.1 520     0.46 secs:    6051 bytes ==> GET  /
HTTP/1.1 520     0.44 secs:    6051 bytes ==> GET  /
HTTP/1.1 520     0.45 secs:    6051 bytes ==> GET  /
HTTP/1.1 520     0.44 secs:    6051 bytes ==> GET  /

Transactions:                      5 hits
Availability:                 100.00 %
Elapsed time:                   2.24 secs
Data transferred:               0.03 MB
Response time:                  0.45 secs
Transaction rate:               2.23 trans/sec
Throughput:                     0.01 MB/sec
Concurrency:                    1.00
Successful transactions:           0
Failed transactions:               0
Longest transaction:            0.46
Shortest transaction:           0.00
```

without Cloudflare

```
siege -vb -c1 -r5 -A "HTTrack" http://domain.com
** SIEGE 4.0.2
** Preparing 1 concurrent users for battle.
The server is now under siege...
[error] socket: 1899767552 connection timed out.: Connection timed out
[error] socket: 1899767552 connection timed out.: Connection timed out

Transactions:                      0 hits
Availability:                   0.00 %
Elapsed time:                  31.46 secs
Data transferred:               0.00 MB
Response time:                  0.00 secs
Transaction rate:               0.00 trans/sec
Throughput:                     0.00 MB/sec
Concurrency:                    0.00
Successful transactions:           0
Failed transactions:               5
Longest transaction:            0.00
Shortest transaction:           0.00
```


```
grep ' 444 ' /home/nginx/domains/domain.com/log/access.log                      
149.xxx.xxx.xxx - - [17/May/2017:13:19:23 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:19:24 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:19:24 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:20:17 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:20:17 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:20:18 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:20:18 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:20:19 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:20:58 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:20:59 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:20:59 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:21:00 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:21:00 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:21:27 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:21:27 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:21:28 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:21:28 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:21:28 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:26:07 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:26:07 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:26:08 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:26:08 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:26:09 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:28:03 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:28:03 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
149.xxx.xxx.xxx - - [17/May/2017:13:28:04 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
```
```
fail2ban-regex /home/nginx/domains/domain.com/log/access.log /etc/fail2ban/filter.d/nginx-badrequests.conf --print-all-matched

Running tests
=============

Use   failregex filter file : nginx-badrequests, basedir: /etc/fail2ban
Use         log file : /home/nginx/domains/domain.com/log/access.log
Use         encoding : UTF-8


Results
=======

Failregex: 18 total
|-  #) [# of hits] regular expression
|   1) [18] ^<HOST> - .* "(GET|POST|HEAD).*HTTP.*" 444 0 ".+" ".+"$
`-

Ignoreregex: 0 total

Date template hits:
|- [# of hits] date format
|  [60] Day(?P<_sep>[-/])MON(?P=_sep)ExYear[ :]?24hour:Minute:Second(?:\.Microseconds)?(?: Zone offset)?
`-

Lines: 60 lines, 0 ignored, 18 matched, 42 missed
[processed in 0.10 sec]

|- Matched line(s):
|  149.xxx.xxx.xxx - - [17/May/2017:13:19:23 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
|  149.xxx.xxx.xxx - - [17/May/2017:13:19:24 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
|  149.xxx.xxx.xxx - - [17/May/2017:13:19:24 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
|  149.xxx.xxx.xxx - - [17/May/2017:13:20:17 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
|  149.xxx.xxx.xxx - - [17/May/2017:13:20:17 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
|  149.xxx.xxx.xxx - - [17/May/2017:13:20:18 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
|  149.xxx.xxx.xxx - - [17/May/2017:13:20:18 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
|  149.xxx.xxx.xxx - - [17/May/2017:13:20:19 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
|  149.xxx.xxx.xxx - - [17/May/2017:13:20:58 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
|  149.xxx.xxx.xxx - - [17/May/2017:13:20:59 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
|  149.xxx.xxx.xxx - - [17/May/2017:13:20:59 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
|  149.xxx.xxx.xxx - - [17/May/2017:13:21:00 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
|  149.xxx.xxx.xxx - - [17/May/2017:13:21:00 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
|  149.xxx.xxx.xxx - - [17/May/2017:13:21:27 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
|  149.xxx.xxx.xxx - - [17/May/2017:13:21:27 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
|  149.xxx.xxx.xxx - - [17/May/2017:13:21:28 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
|  149.xxx.xxx.xxx - - [17/May/2017:13:21:28 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
|  149.xxx.xxx.xxx - - [17/May/2017:13:21:28 +0000] "GET / HTTP/1.1" 444 0 "-" "HTTrack"
`-
Missed line(s): too many to print.  Use --print-all-missed to print all 42 lines
```
```
./fail2ban.sh status    
---------------------------------------
nginx-auth parameters: 
maxretry: 3 findtime: 600 bantime: 3600
allow rate: 288 hits/day
filter last modified: Sun May 14 20:59:55 UTC 2017
Status for the jail: nginx-auth
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     0
|  `- File list:        /usr/local/nginx/logs/access.log /home/nginx/domains/demodomain.com/log/access.log /home/nginx/domains/domain.com/log/access.log
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
---------------------------------------
nginx-auth-main parameters: 
maxretry: 3 findtime: 600 bantime: 3600
allow rate: 288 hits/day
filter last modified: Sun May 14 20:59:54 UTC 2017
Status for the jail: nginx-auth-main
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     0
|  `- File list:        /usr/local/nginx/logs/error.log
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
---------------------------------------
nginx-badrequests parameters: 
maxretry: 1 findtime: 600 bantime: 604800
allow rate: 144 hits/day
filter last modified: Wed May 17 13:23:48 UTC 2017
Status for the jail: nginx-badrequests
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     26
|  `- File list:        /usr/local/nginx/logs/access.log /home/nginx/domains/demodomain.com/log/access.log /home/nginx/domains/domain.com/log/access.log
`- Actions
   |- Currently banned: 1
   |- Total banned:     1
   `- Banned IP list:   149.xxx.xxx.xxx
---------------------------------------
nginx-botsearch parameters: 
maxretry: 2 findtime: 600 bantime: 600
allow rate: 144 hits/day
filter last modified: Sun May 14 21:00:02 UTC 2017
Status for the jail: nginx-botsearch
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     0
|  `- File list:        /usr/local/nginx/logs/access.log /home/nginx/domains/demodomain.com/log/access.log /home/nginx/domains/domain.com/log/access.log
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
---------------------------------------
nginx-common parameters: 
maxretry: 1 findtime: 43200 bantime: 604800
allow rate: 2 hits/day
filter last modified: Sun May 14 20:59:56 UTC 2017
Status for the jail: nginx-common
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     0
|  `- File list:        /usr/local/nginx/logs/access.log /var/log/nginx/localhost_ssl.access.log /home/nginx/domains/demodomain.com/log/access.log /home/nginx/domains/domain.com/log/access.log
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
---------------------------------------
nginx-conn-limit parameters: 
maxretry: 5 findtime: 600 bantime: 7200
allow rate: 576 hits/day
filter last modified: Sun May 14 21:00:03 UTC 2017
Status for the jail: nginx-conn-limit
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     0
|  `- File list:        /home/nginx/domains/domain.com/log/error.log /home/nginx/domains/demodomain.com/log/error.log
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
---------------------------------------
nginx-get-f5 parameters: 
maxretry: 15 findtime: 1 bantime: 600
allow rate: 1209600 hits/day
filter last modified: Sun May 14 21:00:05 UTC 2017
Status for the jail: nginx-get-f5
|- Filter
|  |- Currently failed: 1
|  |- Total failed:     3
|  `- File list:        /usr/local/nginx/logs/access.log /home/nginx/domains/demodomain.com/log/access.log /home/nginx/domains/domain.com/log/access.log
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
---------------------------------------
nginx-req-limit parameters: 
maxretry: 5 findtime: 600 bantime: 7200
allow rate: 576 hits/day
filter last modified: Sun May 14 21:00:07 UTC 2017
Status for the jail: nginx-req-limit
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     0
|  `- File list:        /home/nginx/domains/domain.com/log/error.log /home/nginx/domains/demodomain.com/log/error.log
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
---------------------------------------
nginx-req-limit-main parameters: 
maxretry: 5 findtime: 600 bantime: 7200
allow rate: 576 hits/day
filter last modified: Sun May 14 21:00:06 UTC 2017
Status for the jail: nginx-req-limit-main
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     0
|  `- File list:        /usr/local/nginx/logs/error.log
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
---------------------------------------
nginx-req-limit-repeat parameters: 
maxretry: 5 findtime: 21600 bantime: 259200
allow rate: 16 hits/day
filter last modified: Sun May 14 21:00:08 UTC 2017
Status for the jail: nginx-req-limit-repeat
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     0
|  `- File list:        /var/log/fail2ban.log
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
---------------------------------------
nginx-xmlrpc parameters: 
maxretry: 6 findtime: 60 bantime: 600
allow rate: 7200 hits/day
filter last modified: Sun May 14 21:00:10 UTC 2017
Status for the jail: nginx-xmlrpc
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     0
|  `- File list:        /usr/local/nginx/logs/access.log /home/nginx/domains/demodomain.com/log/access.log /home/nginx/domains/domain.com/log/access.log
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
---------------------------------------
shells parameters: 
maxretry: 1 findtime: 86400 bantime: 604800
allow rate: 1 hits/day
filter last modified: Sun May 14 21:00:25 UTC 2017
Status for the jail: shells
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     0
|  `- File list:        /usr/local/nginx/logs/access.log /var/log/nginx/localhost_ssl.access.log /home/nginx/domains/demodomain.com/log/access.log /home/nginx/domains/domain.com/log/access.log
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
---------------------------------------
vbulletin parameters: 
maxretry: 3 findtime: 60 bantime: 28800
allow rate: 2880 hits/day
filter last modified: Sun May 14 21:00:14 UTC 2017
Status for the jail: vbulletin
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     0
|  `- File list:        /usr/local/nginx/logs/access.log /home/nginx/domains/demodomain.com/log/access.log /home/nginx/domains/domain.com/log/access.log
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
---------------------------------------
wordpress-auth parameters: 
maxretry: 3 findtime: 60 bantime: 600
allow rate: 2880 hits/day
filter last modified: Sun May 14 21:00:15 UTC 2017
Status for the jail: wordpress-auth
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     0
|  `- File list:        /usr/local/nginx/logs/access.log /home/nginx/domains/demodomain.com/log/access.log /home/nginx/domains/domain.com/log/access.log
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
---------------------------------------
wordpress-comment parameters: 
maxretry: 5 findtime: 60 bantime: 3600
allow rate: 5760 hits/day
filter last modified: Sun May 14 21:00:16 UTC 2017
Status for the jail: wordpress-comment
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     0
|  `- File list:        /usr/local/nginx/logs/access.log /home/nginx/domains/demodomain.com/log/access.log /home/nginx/domains/domain.com/log/access.log
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
---------------------------------------
wordpress-fail2ban-plugin parameters: 
maxretry: 1 findtime: 7200 bantime: 259200
allow rate: 12 hits/day
filter last modified: Sun May 14 21:00:23 UTC 2017
Status for the jail: wordpress-fail2ban-plugin
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     0
|  `- File list:        /var/log/secure
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
---------------------------------------
wordpress-pingback parameters: 
maxretry: 1 findtime: 1 bantime: 86400
allow rate: 1 hits/day
filter last modified: Sun May 14 21:00:17 UTC 2017
Status for the jail: wordpress-pingback
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     0
|  `- File list:        /usr/local/nginx/logs/access.log /home/nginx/domains/demodomain.com/log/access.log /home/nginx/domains/domain.com/log/access.log
`- Actions
   |- Currently banned: 2
   |- Total banned:     2
   `- Banned IP list:   104.237.xxx.xxx 45.xxx.xxx.xxx
---------------------------------------
wordpress-pingback-repeat parameters: 
maxretry: 5 findtime: 21600 bantime: 259200
allow rate: 16 hits/day
filter last modified: Sun May 14 21:00:19 UTC 2017
Status for the jail: wordpress-pingback-repeat
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     0
|  `- File list:        /var/log/fail2ban.log
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
---------------------------------------
All Time: Top 10 Banned IP Addresses:
      5 149.xxx.xxx.xxx [nginx-req-limit]
      3 149.xxx.xxx.xxx [wordpress-auth]
      3 104.237.xxx.xxx [wordpress-pingback]
      2 149.xxx.xxx.xxx [http-xensec]
      1 45.xxx.xxx.xxx [wordpress-pingback]
      1 149.xxx.xxx.xxx [nginx-get-f5]
      1 149.xxx.xxx.xxx [nginx-badrequests]
---------------------------------------
All Time: Top 10 Restored Banned IP Addresses:
     42 104.237.xxx.xxx [wordpress-pingback]
      3 45.xxx.xxx.xxx [wordpress-pingback]
      2 149.xxx.xxx.xxx [nginx-req-limit]
---------------------------------------
Yesterday: Top 10 Banned IP Addresses:
---------------------------------------
Yesterday: Top 10 Restored Banned IP Addresses:
---------------------------------------
Today: Top 10 Banned IP Addresses:
      1 45.xxx.xxx.xxx [wordpress-pingback]
      1 149.xxx.xxx.xxx [nginx-badrequests]
---------------------------------------
Today: Top 10 Restored Banned IP Addresses:
      3 45.xxx.xxx.xxx [wordpress-pingback]
      3 104.237.xxx.xxx [wordpress-pingback]
---------------------------------------
1 hr ago: Top 10 Banned IP Addresses:
---------------------------------------
1 hr ago: Top 10 Restored Banned IP Addresses:
---------------------------------------
```
