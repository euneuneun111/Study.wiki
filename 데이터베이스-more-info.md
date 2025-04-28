* VIEW 를 조회하는 이유
VIEW 는 SELECT 쿼리 결과를 가상의 테이블로 만들어 놓은 것
복잡한 쿼리를 단순화, 재사용이 편하고 보안성을 강하게 하기 위함

* 인덱스의 원리
B - TREE 알고리즘으로 별도의 객체를 만들어 검색 속도를 향상

* 인덱스 설계시 조건
자주 사용되거나 데이터의 중복도가 낮은 컬럼을 인덱스로 쓰는 것이 바람직 

* VIEW 를 생성하는 SQL 
CREATE VIEW VIEW_HONG AS
SELECT *
FROM MEBERS 
WHERE NAME = '홍길동';

* VIEW 를 조회하는 SQL
SELECT * 
FROM VIEW_HONG;

* 데이터 딕셔너리의 테이블 조회
SELECT *
FROM INFORMATION_SCHEMA.TABLES 
WHERE TABLE_SCHEMA = DATABASE();


* 데이터 딕셔너리의 컬럼 정보 조회
SELECT *
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_NAME = 'DEPT_T'

* 3 테이블 조인
SELECT u.name AS user_name, o.order_date, p.product_name
FROM users u
JOIN orders o 
ON u.user_id = o.user_id
JOIN products p 
ON o.order_id = p.order_id;

* 제약조건 추가
ALTER TABLE DEPT_T
ADD CONSTRAINT UNQ_EMAIL UNIQUE (EMAIL);

* 제약조건 제거
ALTER TABLE DEPT_T
DROP CONSTRAINT UNQ_EMAIL;

* 트랙잭션
BEGIN;
UPDATE EMP_T
SET EMP_NAME = '홍길동'
WHERE EMP_ID = 101;


