# ERD Diagram(MVP)
![image](https://github.com/CodeMentor-CodingSite/JavaServer/assets/113500771/badbd5e7-13a4-4798-9ed0-ca80643c276b)



## 비정규화 상태
![image](https://github.com/CodeMentor-CodingSite/JavaServer/assets/113500771/30d7a8f6-7364-4254-bd81-efd476121b36)

## 1차 정규화 상태
![image](https://github.com/CodeMentor-CodingSite/JavaServer/assets/113500771/b2b0bf21-0c7d-414c-a6c8-f86373be9fa3)
![image](https://github.com/CodeMentor-CodingSite/JavaServer/assets/113500771/9bd62542-69d0-4070-b607-4c825ff5d009)


### 1차 정규화(First Normal Form, 1NF) 과정:
- 각 컬럼에 원자 값만 포함.
- 각 로우가 유일한 키로 식별.
- 테이블 내에서 반복되는 그룹이 없다.
- 테이블간의 관계를 정의하는 외래키를 사용하여 데이터 중복을 최소화한다.
- 각 테이블이 특정 엔티티의 정보만을 담도록 구성하여 무결성을 유지하고, 쿼리의 효율성을 높이고, 데이터 관리를 용이하게 한다.


## 2차 정규화 상태
![image](https://github.com/CodeMentor-CodingSite/JavaServer/assets/113500771/6ad85fde-ac4e-4238-a9b5-1e4585c06b37)
![image](https://github.com/CodeMentor-CodingSite/JavaServer/assets/113500771/6db71bb9-092d-42c9-86e2-8f770f5dca6c)

### 2차 정규화(Second Normal Form, 2NF) 과정:
- 1차 정규화를 기반. 
- 모든 비주요 속성이 완전 함수적 종속성을 만족해야한다. 
- 복합 키를 가진 테이블에서 각 비주요 속성이 그 키의 모든 부분에 대해 종속적이어야 한다. 
- 이를 위해 복합 키의 일부에만 종속적인 속성들을 분리하여 새로운 테이블을 만든다.
- 테이블 내에서 부분적 종속성을 제거하여 각 데이터 피스가 한 번만 나타나도록 함으로써 데이터 중복을 줄이고 무결성을 향상시킨다.

## 3차 정규화 상태
![image](https://github.com/CodeMentor-CodingSite/JavaServer/assets/113500771/717594c6-3285-4505-8739-9ef8f985f909)
![image](https://github.com/CodeMentor-CodingSite/JavaServer/assets/113500771/5876406f-3bf7-449f-b3da-32f019dc83b7)

### 3차 정규화(Third Normal Form, 3NF) 과정:
- 모든 비주요 속성이 기본 키에만 종속되어야 한다.
- 이행적 종속성을 제거하여 어떤 비주요 속성도 기본 키가 아닌 다른 비주요 속성에 종속되지 않아야 한다. 
- 이 변환은 모든 속성이 해당 기본 키에 직접적으로 종속되고, 어떤 비주요 속성도 다른 비주요 속성에 종속되지 않도록 보장하여 데이터 중복을 최소화하고 무결성을 향상시킵니다. 3차 정규화는 데이터베이스의 유지보수를 간소화하고, 업데이트 이상 현상을 줄이며, 데이터의 논리적 구조를 향상시킵니다.