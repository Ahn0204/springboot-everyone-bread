<div align="center">

# 🥖 오늘의빵 (Today Bread)

### 동네빵집 기반 주문 · 배송 관리 플랫폼

사용자 주문 흐름과 판매자 관리 기능을 중심으로  
주문 · 판매 · 배송 상태를 통합 관리할 수 있도록 구현한  
Spring Boot 기반 역할 분리형 웹 서비스입니다.

<br>

<img src="https://img.shields.io/badge/Java-17-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?style=for-the-badge">
<img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge">
<img src="https://img.shields.io/badge/JPA-Hibernate-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/MyBatis-black?style=for-the-badge">
<img src="https://img.shields.io/badge/Oracle_DB-F80000?style=for-the-badge">
<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge">
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge">

<br><br>

![GitHub last commit](https://img.shields.io/github/last-commit/Ahn0204/springboot-everyone-bread)
![GitHub repo size](https://img.shields.io/github/repo-size/Ahn0204/springboot-everyone-bread)
![GitHub commit activity](https://img.shields.io/github/commit-activity/m/Ahn0204/springboot-everyone-bread)

<br>

### 🛠 Spring Boot 기반 역할 분리형 웹 서비스 프로젝트

</div>

---

# 📌 Project Introduction

오늘의빵은  
사용자와 판매자를 연결하여 주문 · 판매 · 배송 흐름을 관리할 수 있도록 구현한  
동네빵집 기반 웹 서비스 프로젝트입니다.

단순 CRUD 구현을 넘어  
회원 인증, 판매자 주문 처리, 권한 분리, 마이페이지 구조까지 고려하여  
실제 서비스 흐름 중심으로 설계 및 구현했습니다.

특히 Spring Security 기반 인증 구조와  
역할 기반(User / Shop / Admin) 접근 제어를 적용하며  
서비스 구조와 사용자 흐름을 고려한 백엔드 개발 경험을 목표로 진행했습니다.

---

# 👨‍💻 Project Overview

| 항목 | 내용 |
|---|---|
| 프로젝트명 | 오늘의빵 |
| 개발 기간 | 2025.07 ~ 2025.09 |
| 개발 인원 | 5인 팀 프로젝트 |
| 참여 인원 | 맹재희 / 안병주 / 안성진 / 윤예솔 / 이우현 |
| 담당 역할 | 회원 인증 시스템 / 판매자 주문 관리 / 마이페이지 / 권한 기반 서비스 구조 설계 |
| 개발 환경 | Spring Boot 기반 웹 서비스 |

---

# ✨ Key Features

| 기능 | 설명 |
|---|---|
| 🔐 인증 시스템 | Spring Security 기반 로그인 및 권한 처리 |
| 👤 회원 시스템 | 회원가입, 자동 로그인, 비밀번호 찾기 |
| 🛒 주문 관리 | 주문 및 배송 상태 관리 |
| 🏪 판매자 시스템 | 판매자 전용 상품 및 주문 관리 |
| 📦 마이페이지 | 주문/배송/리뷰/배송지 통합 관리 |
| 📊 판매 통계 | 판매 내역 및 매출 통계 제공 |

---

# 🛠 Tech Stack

<div align="center">

| Backend | Frontend | Database | Infra |
|---|---|---|---|
| Java 17 | HTML5 | Oracle DB | AWS EC2 |
| Spring Boot | CSS3 | JPA | GitHub |
| Spring Security | JavaScript | MyBatis | Git |
| Hibernate | jQuery |  |  |
|  | Thymeleaf |  |  |

</div>

---

# 📌 Service Architecture

```text
USER / SHOP / ADMIN

        ↓

Spring Security 기반 인증 및 권한 처리

        ↓

Controller → Service → Repository

        ↓

Oracle DB
```

---

# 📂 Project Structure

```text
com.ex
 ┣ admin
 ┣ alert
 ┣ center
 ┣ common
 ┣ member
 ┣ order
 ┣ product
 ┣ shop
 ┣ webSocket
```

---

# 🧩 Service Flow

## 👤 사용자 흐름

회원가입  
→ 로그인  
→ 상품 조회  
→ 주문 진행  
→ 배송 상태 조회  
→ 리뷰 작성

---

## 🏪 판매자 흐름

판매자 로그인  
→ 상품 등록 및 관리  
→ 주문 확인  
→ 주문 수락 / 거절 처리  
→ 배송 상태 관리  
→ 판매 통계 확인

---

# 👨‍💻 My Focus

프로젝트에서  
회원 인증 시스템, 판매자 기능, 마이페이지, 권한 처리 구조를 중심으로 개발했습니다.

실제 서비스 흐름을 고려하여  
사용자와 판매자 역할에 따라 기능과 접근 권한을 분리해 개발했습니다.

특히 아래 기능 구현에 집중했습니다.

- Spring Security 기반 인증 흐름 구성
- 회원가입 / 로그인 / 자동 로그인 기능 구현
- 판매자 주문 처리 로직 구성
- 역할 기반 접근 제어
- 주문 및 배송 상태 흐름 처리
- AJAX + CSRF 환경 처리
- 마이페이지 기능 구조화

---

# 📌 Main Features

## 👤 회원 기능

- 회원가입 / 로그인 / 로그아웃
- 자동 로그인 기능
- 아이디 / 비밀번호 찾기
- 임시 비밀번호 발급 기능
- BCrypt 기반 비밀번호 암호화
- 회원 상태 및 제재 처리

---

## 📦 마이페이지 기능

- 주문 내역 및 배송 조회
- 찜 목록 및 장바구니 기능
- 사용자 중심 배송지 관리 기능 구성
- 리뷰 작성 및 관리 기능
- 회원 정보 관리 기능

---

## 🏪 판매자 기능

- 판매자 전용 마이페이지
- 상품 등록 / 수정 / 삭제
- 주문 상태 흐름 기반 판매 처리 로직 구성
- 배송 상태 관리
- 공지사항 관리
- 판매 통계 및 주문 관리

---

## 🔐 인증 및 보안

- Spring Security 기반 인증/인가 처리
- ROLE 기반 접근 제어
- BCrypt 비밀번호 암호화
- CSRF 보안 처리

---

# 🔥 Trouble Shooting

## 1️⃣ CSRF 403 오류 해결

### 문제
AJAX POST 요청 시  
403 Forbidden 오류 발생

### 원인
Spring Security의 CSRF 토큰 누락

### 해결
meta 태그 기반 CSRF 토큰 저장 후  
AJAX Header에 CSRF 토큰을 포함하도록 수정

### 결과
보안 설정을 유지하면서  
비동기 요청 정상 처리

---

## 2️⃣ 주문 조회 성능 개선

### 문제
주문 목록 조회 시  
연관 데이터 반복 조회 발생

### 원인
연관 엔티티 조회 과정에서  
불필요한 쿼리 반복 발생

### 해결
Fetch Join 기반 조회 구조로 개선

### 결과
불필요한 쿼리 감소 및  
조회 성능 개선

---

# 📚 What I Learned

- Spring Security 기반 인증 및 권한 처리 구조 이해
- 역할 기반(User / Shop / Admin) 서비스 설계 경험
- JPA 연관관계 및 조회 성능 개선 경험
- AJAX + CSRF 환경에서의 비동기 처리 경험
- 실제 서비스 흐름 기반 상태 관리 경험
- Git/GitHub 기반 협업 및 브랜치 관리 경험

---

# 🚀 Result

단순 기능 구현을 넘어  
회원 인증, 판매자 주문 관리, 권한 분리, 주문 상태 흐름까지 고려하며  
실제 서비스 형태의 웹 프로젝트를 경험했습니다.

특히 Spring Security 기반 인증 구조와  
역할 기반 서비스 흐름 설계를 직접 구현하며  
백엔드 서비스 구조에 대한 이해를 높일 수 있었습니다.

또한 사용자와 판매자 관점에서의 기능 흐름을 함께 고려하며  
서비스 구조와 유지보수성을 고민하는 경험을 할 수 있었습니다.
