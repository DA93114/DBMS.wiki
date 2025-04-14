## Python을 이용한 MariaDB → Excel 데이터 추출

MariaDB의 데이터를 Python으로 불러와 Excel 파일로 저장하는 방법을 설명합니다.  
`pandas`, `sqlalchemy`, `pymysql`, `openpyxl` 등의 라이브러리를 사용합니다.

---

## 패키지 설치

pip install pandas openpyxl sqlalchemy pymysql

---

## MariaDB 사용자 계정 생성 및 권한 부여 (필요 시)
-- 사용자 생성
CREATE USER 'your_user'@'%' IDENTIFIED BY 'your_password';

-- 데이터베이스 권한 부여
GRANT ALL PRIVILEGES ON your_database.* TO 'your_user'@'%';

-- 권한 적용
FLUSH PRIVILEGES;

## Python 코드 예제 (Excel로 저장)
import pandas as pd
from sqlalchemy import create_engine

## MariaDB 연결 정보
user = 'your_user'
password = 'your_password'
host = 'localhost'
port = 3306
database = 'your_database'

## SQLAlchemy 엔진 생성
engine = create_engine(f'mysql+pymysql://{user}:{password}@{host}:{port}/{database}')

## 쿼리 실행
query = "SELECT * FROM your_table"
df = pd.read_sql(query, engine)

## Excel로 저장
df.to_excel('output.xlsx', index=False, engine='openpyxl')

## 여러 시트를 Excel에 저장 (예시)
with pd.ExcelWriter('multi_sheet_output.xlsx', engine='openpyxl') as writer:
    df1 = pd.read_sql("SELECT * FROM table1", engine)
    df2 = pd.read_sql("SELECT * FROM table2", engine)
    df1.to_excel(writer, sheet_name='Table1', index=False)
    df2.to_excel(writer, sheet_name='Table2', index=False)

## 자주 사용하는 SQL 쿼리 (MariaDB 기준)
-- 조건 검색
SELECT * FROM your_table WHERE status = 'active';

-- 날짜 필터링
SELECT * FROM your_table WHERE created_at >= '2023-01-01';

-- 정렬 및 제한
SELECT * FROM your_table ORDER BY created_at DESC LIMIT 100;

-- 특정 컬럼 조회
SELECT name, email, created_at FROM your_table;

-- 테이블 조인
SELECT a.name, b.order_date
FROM customers a
JOIN orders b ON a.customer_id = b.customer_id;

-- 테이블 목록 확인
SHOW TABLES;

-- 테이블 구조 확인
DESCRIBE your_table;

