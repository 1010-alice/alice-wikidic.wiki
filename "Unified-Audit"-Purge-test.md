testdb 에서 unified audit 삭제 스케줄러 테스트

>### 기존 unified audit status

* MAX

       select max(event_timestamp) from UNIFIED_AUDIT_TRAIL;
       --10/15/2019 10:05:13.246882 

* MIN

       select min(event_timestamp) from UNIFIED_AUDIT_TRAIL;
       --5/14/2019 11:30:02.158454 PM



