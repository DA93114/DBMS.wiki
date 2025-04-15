
# Ubuntu 22.04에 MariaDB 설치 및 설정 가이드

이 문서는 Ubuntu 22.04 환경에서 MariaDB를 설치하고 기본 보안 설정 및 사용자/데이터베이스 생성까지의 과정을 안내합니다.

---

## 1단계: 시스템 업데이트

```bash
sudo apt update && sudo apt upgrade
```

> 위 명령어는 시스템 패키지를 최신 상태로 유지합니다. 약간의 시간이 소요될 수 있습니다.

---

## 2단계: MariaDB 및 필수 패키지 설치

필수 패키지를 먼저 설치합니다:

```bash
sudo apt-get install wget software-properties-common dirmngr ca-certificates apt-transport-https -y
```

MariaDB 서버와 클라이언트를 설치합니다:

```bash
sudo apt install mariadb-server mariadb-client
```

MariaDB 버전 확인:

```bash
mariadb --version
```

MariaDB 서비스 상태 확인:

```bash
systemctl status mariadb
```

---

## 3단계: MariaDB 보안 설정

보안 스크립트를 실행하여 MariaDB 설정을 강화합니다:

```bash
sudo mysql_secure_installation
```

스크립트 중 다음과 같은 항목을 확인합니다:

- 루트 비밀번호 설정
- 익명 사용자 제거
- 원격 루트 로그인 비허용
- 테스트 데이터베이스 제거
- 권한 테이블 다시 로드

---

## MariaDB 작동 확인

MariaDB가 자동으로 실행 중인지 다시 확인:

```bash
sudo systemctl status mariadb
```

---

## MariaDB 사용 방법

### 1. MariaDB 셸 접속

```bash
sudo mariadb
```

> `MariaDB [(none)]>` 프롬프트가 나타납니다.

### 2. 관리자 계정 생성

```sql
GRANT ALL ON *.* TO 'admin'@'localhost' IDENTIFIED BY 'password' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```

> `'password'`는 원하는 비밀번호로 변경하세요.

셸 종료:

```sql
exit
```

### 3. 새 데이터베이스 생성

```sql
CREATE DATABASE TestDB;
SHOW DATABASES;
```

> `TestDB` 대신 원하는 데이터베이스 이름을 입력하세요.

---

## MariaDB 제거 방법

MariaDB를 완전히 제거하려면 다음 명령어를 실행하세요:

```bash
sudo apt-get purge mariadb-*
```

> 프롬프트에 따라 **예(Y)** 를 선택하면 모든 관련 파일이 삭제됩니다.

---

## 참고

MariaDB는 안정적이고 강력한 오픈소스 데이터베이스로, Facebook, Google 등 많은 기업에서 사용 중입니다. PostgreSQL과 함께 오픈소스 DBMS의 강력한 대안으로 떠오르고 있습니다.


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

