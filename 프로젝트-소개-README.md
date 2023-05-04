![logo](https://user-images.githubusercontent.com/124985978/235605573-8e9883a8-5f1b-4e1f-b517-cb1a87a283bc.png)

<details>
<summary> 👉🏻 Contents  </summary>
  
- [🚀 프로젝트 개요]
- [🎮 기술 스택]
  - [✨ Front-End]
  - [💻 Back-End]
  - [🫡 협업툴]
- [🚀 서비스 소개]
- [🚀 주요기능]
  - [회원 정보와 관련된 전반적인 CRUD]
  - [관리자 전용 페이지와 공지사항 및 FAQ]
  - [상품 구매 및 장바구니]
  - [Paging 처리]
  - [검색 기능]
- [🚀 프로젝트 합성 이미지]

</details>

## 



## 🚀 프로젝트 개요
- *모든 팀원이 풀스택으로 개발에 참여했으며, 주 포지션은 아래와 같습니다.*
<br>

|   Name   | 김현우 | 전대영 | 이치승 | 김미정 | 강민정 |
| :------: | --- | --- | --- | --- | --- |
| Profile  | ![김현우](https://user-images.githubusercontent.com/124985978/235606009-bea5abaf-c900-4092-9687-03930e111394.jpg) |![전대영](https://user-images.githubusercontent.com/124985978/235606071-17540786-c7f3-4646-954e-b747edf0f8a9.png) |![이치승](https://user-images.githubusercontent.com/124985978/235606141-63d3c857-b6b1-4156-9c1c-b61774f25d3f.png) |![김미정](https://user-images.githubusercontent.com/124985978/235606169-c42c8b1a-2eb0-46ae-a886-8a4248d4ae52.jpg) |![강민정](https://user-images.githubusercontent.com/124985978/235606203-c0c77adb-8df0-4faa-bb87-29e5b9bfd1a8.jpg) |
| Position | 팀장 & Backend & UI | Backend & UI | Backend & UI | Backend & UI | Backend & UI |

- 프로젝트 기간: 2023년 4월 21일 ~ 2023년 5월 3일
- 소개 및 시연 영상: https://user-images.githubusercontent.com/124985978/235829350-0fa7a132-8b19-4d15-82c6-196bfd91407b.mp4








<br> 

## 🎮 기술 스택

### ✨ Front-End

<details>
    <summary>⚡️ FE 자세히 살펴보기</summary>
    <ul>
        <li>springboot(javascript) : 4.18.0 </li>
        <li>bootstrap : 5.1.3 </li>
        <li>bootstrap : 4.6.2 </li>
    </ul>
</details>

### 💻 Back-End

<details>
      <summary>⚡️ BE 자세히 살펴보기</summary>
      <ul>
          <li>springboot : 4.18.0 </li>
          <li>MySQL : 8.0.32 </li>
          <li>jdk : 11.0.17 </li>
          <li>lombok </li>
      </ul>
  </details>
  

### 🙌🏻 Collaboration
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=Jira&logoColor=white"/> <img src="https://img.shields.io/badge/SpringBoot-6DB33F?style=flat&logo=Slack&logoColor=white"/> <img src="https://img.shields.io/badge/Github-181717?style=flat&logo=Github&logoColor=white"/> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=Notion&logoColor=white"/>

<br>


## 🚀 서비스 소개

> 누구나 쉽게 거래하고 함께 즐길 수 있도록 치열하게 고민하고 빠르게 실행합니다.
> <br> *_KREAM SERVICE*

<br>

## 🚀 주요기능

### 1️⃣ 회원 정보와 관련된 전반적인 CRUD

💬 *회원가입을 통해 SQL로 올라간 값을 비교해 각종 예외처리를 구현하였습니다.*

<table border="0" >
    <tr>
        <td>    <img width="400" src="https://user-images.githubusercontent.com/124985978/235808655-d5813d65-7ea0-4274-add8-37c02b49db30.png"> </img></td>
        <td>    <img width="400" src="https://user-images.githubusercontent.com/124985978/235808666-c693b8f0-5b68-4585-bc25-8d3b819a9b18.png"> </img></td>
   </tr>
</table>
<details>
<summary> 👉🏻 login.jsp  </summary>
  
```java
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<%@ include file="/WEB-INF/view/layout/header.jsp"%>
<link href='https://fonts.googleapis.com/css?family=Noto Sans' rel='stylesheet'>
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/css/bootstrap.min.css" rel="stylesheet"
   integrity="sha384-1BmE4kWBq78iYhFldvKuhfTAU6auU8tT94WrHftjDbrCEXSU1oBoqyl2QvZ6jIW3" crossorigin="anonymous">
<!-- 나의 스타일 추가 -->
<link rel="stylesheet" href="/static/css/login.css">
<div class="text-center">
   <!--  html 전체 영역을 지정하는 container -->
   <div id="container">
      <!--  login 폼 영역을 : loginBox -->
      <div id="loginBox">
         <!-- 로그인 페이지 타이틀 -->
         <div id="loginBoxTitle" style="margin-top: 100px;"><h1>로그인</h1></div>
         <!-- 아이디, 비번, 버튼 박스 -->
         <div id="inputBox">
            <form action="/user/sign-in" method="POST">
               <div class="input-form-box">
                  <span class="input-form-login-box">아이디 <input type="text" class="form-control" id="username" name="username" required="required"></span>
                  <span class="input-form-login-box">비밀번호 <input type="password" class="form-control" id="password" name="password" required="required"></span>
               </div>
               <div class="button-login-box">
                  <button type="submit" class="btn btn-primary btn-xs">로그인</button>
               </div>
            </form>
            <form action="/user/sign-up">
               <div class="button-login-box">
                  <button type="submit" class="btn btn-primary btn-xs">회원가입</button>
               </div>
            </form>
         </div>
      </div>
   </div>
   <!-- Bootstrap Bundle with Popper -->
   <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/js/bootstrap.bundle.min.js"
      integrity="sha384-ka7Sk0Gln4gmtz2MlQnikT1wXgYsOg+OMhuP+IlRH9sENBO0LRn5q+8nbTov4+1p" crossorigin="anonymous">
   </script>
</div>
<%@ include file="/WEB-INF/view/layout/footer.jsp"%>

```
</details>
<details>
<summary> 👉🏻 join.jsp  </summary>
  
```java
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<%@ include file="/WEB-INF/view/layout/header.jsp"%>
<link rel="stylesheet" href="/static/css/join.css">
<link href='https://fonts.googleapis.com/css?family=Noto Sans' rel='stylesheet'>
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/css/bootstrap.min.css" rel="stylesheet"
   integrity="sha384-1BmE4kWBq78iYhFldvKuhfTAU6auU8tT94WrHftjDbrCEXSU1oBoqyl2QvZ6jIW3" crossorigin="anonymous">

<div class="text-center">
   <!--  html 전체 영역을 지정하는 container -->
      <div id="container">
         <!--  login 폼 영역을 : loginBox -->
         <div id="loginBox">
            <!-- 로그인 페이지 타이틀 -->
            <div id="loginBoxTitle">
               <h1>회원가입</h1>
            </div>
            <!-- 아이디, 비번, 버튼 박스 -->
            <div id="inputBox">
               <form action="/user/sign-up" method="POST">
               <div class="join--all--wrap">
                  <div class="input-form-box">
                     <span class="input-form-login-box" style="font-weight: 900;">아이디*</span>
                     <input type="text" class="form-control" id="username" name="username" required>
                  </div>
                  <div class="input-form-box">
                     <span class="input-form-login-box" style="font-weight: 900;">비밀번호* </span>
                     <input type="password" class="form-control" id="password" name="password" required>
                  </div>
                  <div class="input-form-box">
                     <span class="input-form-login-box" style="font-weight: 900;">전화번호* </span>
                     <input type="text" class="form-control" id="tel" name="tel" required>
                  </div>
                  <div class="input-form-box">
                     <span class="input-form-login-box" style="font-weight: 900;">주소* </span>
                     <input type="text" class="form-control" id="address" name="address" required>
                  </div>
                  <div class="input-form-box">
                     <span class="input-form-login-box" style="font-weight: 900;">이메일 주소* </span>
                     <input type="email" class="form-control" id="email" name="email" required>
                  </div>
                  <div class="input-form-box">
                     <span class="input-form-login-box" style="font-weight: 900;">성* </span>
                     <input type="text" class="form-control" id="firstName" name="firstName" required>
                  </div>
                  <div class="input-form-box">
                     <span class="input-form-login-box" style="font-weight: 900;">이름* </span>
                     <input type="text" class="form-control" id="lastName" name="lastName" required>
                  </div>
                  <div class="input-form-box">
                     <span class="input-form-login-box" style="font-weight: 900;">관리자코드 </span>
                     <input type="text" class="form-control" id="role" name="role">
                  </div>
               </div>

                  <div class="button-login-box">
                     <button type="submit" class="btn btn-primary btn-xs" style="width: 100%">가입하기</button>
                  </div>
            </form>

            </div>
         </div>
   </div>
   <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/js/bootstrap.bundle.min.js"
      integrity="sha384-ka7Sk0Gln4gmtz2MlQnikT1wXgYsOg+OMhuP+IlRH9sENBO0LRn5q+8nbTov4+1p" crossorigin="anonymous">
   </script>
</div>
<%@ include file="/WEB-INF/view/layout/footer.jsp"%>

```
</details>
<details>
<summary> 👉🏻 delete.jsp  </summary>
  
```java
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<%@ include file="/WEB-INF/view/layout/myInfoHeader.jsp"%>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
<style>
body {
	width: 1183px;
	margin: 0 auto;
}

.content--area {
	color: #222;
	box-sizing: border-box;
	margin: 0;
	padding: 0px;
}

.content--title {
	width: 950px;
	color: #222;
	box-sizing: border-box;
	font-size: 17px;
	margin-left: 50px;
	color: #222;
	padding: 20px;
}

.terms--title {
	font-size: 20px;
}

.withdraw--title {
	margin-bottom: 30px;
	font-weight: bold;
}

.withdrawal-title--h2 {
	margin-bottom: 30px;
	font-weight: bold;
}

.checkbox--item {
	font-size: 18px;
	margin-bottom: 15px;
	margin-top: 15px;
}

.terms--item--first {
	font-size: 16px;
}

.terms--item {
	list-style-type: disc;
	list-style-position: inside;
	font-size: 14px;
}

.terms--subtitle {
	font-size: 16px;
	margin-top: 10px;
	margin-bottom: 10px;
	font-weight: bold;
}

.withdrawal--check {
	margin-bottom: 20px;
	margin-top: 20px;
}

.title--title--h2 {
	border: 1px solid #dcdcdc;
	padding: 20px;
}

.btn--checkbox {
	display: flex;
	text-align: center;
	justify-content: center;
	text-align: center;
}

.terms--box {
	margin-bottom: 30px;
	margin-top: 30px;
}

.btn--outlinegrey {
	box-sizing: border-box;
	text-decoration: none;
	display: inline-flex;
	cursor: pointer;
	align-items: center;
	justify-content: center;
	text-align: center;
	padding: 0 18px;
	height: 42px;
	border-radius: 12px;
	font-size: 14px;
	border: 1px solid #d3d3d3;
	width: 120px;
	background-color: #fff;
	color: black;
}

.btn--outlineblack {
	box-sizing: border-box;
	text-decoration: none;
	display: inline-flex;
	cursor: pointer;
	align-items: center;
	justify-content: center;
	text-align: center;
	padding: 0 18px;
	height: 42px;
	border-radius: 12px;
	font-size: 14px;
	border: 1px solid #d3d3d3;
	background-color: #222;
	font-weight: 700;
	width: 120px;
	color: #fff;
	margin-left: 8px;
}

.btn--border {
	height: 150px;
}

.btn--outlineblack:hover {
	color: #fff;
	font-size: 15px;
	text-decoration: none;
}

.btn--outlinegrey:hover {
	color: black;
	font-size: 15px;
	text-decoration: none;
	font-size: 15px;
}

.check--label:hover {
	color: black;
	cursor: pointer;
}

.blind--check {
	color: black;
	accent-color: black;
	zoom: 1.5;
}

.check--label {
	font-size: 18px;
	font-weight: bold;
}
</style>
<div class="content--area">
	<div class="mywith-drawal">
		<div class="content--title">
			<h2 class="withdraw--title">회원 탈퇴</h2>
			<div class="title--title--h2">
				<h3 class="withdrawal-title--h3">회원탈퇴에 앞서 아래 내용을 반드시 확인해 주세요.</h3>
				<div class="terms-box">
					<h5 class="terms--title">
						<div class="checkbox--item">
							<input id="check1" type="checkbox" name="open" class="blind--check" required> <label for="check1" class="check--label"> TencoShop을 탈퇴하면 회원 정보 및 서비스 이용 기록이 삭제됩니다. </label>
						</div>
					</h5>
					<div class="terms_detail">
						<ul class="terms_list">
							<li class="terms--item--first">내 프로필, 거래내역(구매/판매), 관심상품, 보유상품, STYLE 게시물(게시물/댓글), 미사용 보유 포인트 등 사용자의 모든 정보가 사라지며 재가입 하더라도 복구가 불가능합니다.</li>
							<li class="terms--item--first">탈퇴 14일 이내 재가입할 수 없으며, 탈퇴 후 동일 이메일로 재가입할 수 없습니다</li>
						</ul>
					</div>
				</div>
				<div class="terms--box">
					<h5 class="terms--title">
						<div class="checkbox--item">
							<input id="check2" type="checkbox" name="open" class="blind--check" required> <label for="check2" class="check--label"> <span class="label-txt"> 관련 법령 및 내부 기준에 따라 별도 보관하는
									경우에는 일부 정보가 보관될 수 있습니다. </span>
							</label>
						</div>
					</h5>

					<div class="terms-detail">
						<h6 class="terms--subtitle">1. 전자상거래 등 소비자 보호에 관한 법률</h6>
						<ul class="terms-list">
							<li class="terms--item">계약 또는 청약철회 등에 관한 기록: 5년 보관</li>
							<li class="terms--item">대금결제 및 재화 등의 공급에 관한 기록: 5년 보관</li>
							<li class="terms--item">소비자의 불만 또는 분쟁처리에 관한 기록: 3년 보관</li>
						</ul>
					</div>
					<div class="terms-detail">
						<h6 class="terms--subtitle">2. 통신비밀보호법</h6>
						<ul class="terms-list">
							<li class="terms--item">접속 로그 기록: 3개월 보관</li>
						</ul>
					</div>

					<div class="terms-detail">
						<h6 class="terms--subtitle">3. 내부 기준에 따라 별도 보관</h6>
						<ul class="terms-list">
							<li class="terms--item">부정이용 방지를 위해 이름, 이메일(로그인ID), 휴대전화번호, CI/DI: 3년 보관</li>
						</ul>
					</div>
				</div>

				<div class="terms--box">
					<h5 class="terms--title">
						<div class="checkbox--item">
							<input id="check3" type="checkbox" name="open" class="blind--check" required> <label for="check3" class="check--label"> <span class="label--txt"> TencoShop 탈퇴가 제한된 경우에는
									아래 내용을 참고하시기 바랍니다. </span>
							</label>
						</div>
					</h5>
					<div class="terms-detail">
						<ul class="terms-list">
							<li class="terms--item">진행 중인 거래(판매/구매)가 있을 경우: 해당 거래 종료 후 탈퇴 가능</li>
							<li class="terms--item">진행 중인 입찰(판매/구매)가 있을 경우: 해당 입찰 삭제 후 탈퇴 가능</li>
							<li class="terms--item">미납 수수료(착불 발송비/페널티)가 있을 경우: 해당 결제 완료 후 탈퇴 가능</li>
							<li class="terms--item">이용 정지 상태인 경우: 이용 정지 해제 후 탈퇴 가능</li>
						</ul>
					</div>
				</div>
			</div>
			<div class="withdrawal--check">
				<div class="checkbox_item">
					<input id="check4" type="checkbox" name="open" class="blind--check" required> <label for="check4" class="check--label"><span class="label--txt"> 회원탈퇴 안내를 모두 확인하였으며 탈퇴에
							동의합니다. </span> </label>
				</div>
			</div>
			<div class="btn--border">
				<div class="btn--checkbox">
					<a href="/user/realwithdrawal" class="btn--outlinegrey"
						onclick="if(document.querySelectorAll('#check1:checked,#check2:checked,#check3:checked,#check4:checked').length === 4) { 
                  return true; 
                } else { 
                  alert('약관에 동의해주세요');
                  return false; 
                }">탈퇴하기
					</a> <a href="/user/myinfo" class="btn--outlineblack"> 취소하기 </a>
				</div>
			</div>
		</div>
	</div>

	<%@ include file="/WEB-INF/view/layout/footer.jsp"%>
</div>

```
</details>
<details>
<summary> 👉🏻 realWithdrawal.jsp  </summary>
  
```java
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<%@ include file="/WEB-INF/view/layout/myInfoHeader.jsp"%>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
<style>
body {
	width: 1183px;
	margin: 0 auto;
}

.container {
	display: block;
	top: 50%;
	left: 50%;
	background-color: #fff;
	width: 500px;
	border-radius: 16px;
	border: 1px solid black;
	height: 500px;
	margin-top: 30px;
	justify-content: center;
}

.none--withdrawal {
	box-sizing: border-box;
	display: inline-flex;
	cursor: pointer;
	align-items: center;
	justify-content: center;
	text-align: center;
	padding: 0 18px;
	height: 42px;
	border-radius: 12px;
	font-size: 14px;
	background-color: #222;
	font-weight: 700;
	width: 120px;
}

.none--withdrawal a {
	color: #fff;
}

.btn-layer-close {
	top: 18px;
	right: 20px;
	cursor: pointer;
}

h2 {
	margin-block-start: 0.83em;
	margin-block-end: 0.83em;
	font-weight: bold;
	margin-block-end: 0.83em;
}

.real-withdrawal--header {
	display: flex;
	justify-content: center;
	align-items: center;
}

.content {
	padding-top: 12px;
	line-height: 19px;
	font-size: 14px;
	text-align: center;
	font-size: 14px;
}

.content--footer {
	padding-top: 24px;
	text-align: center;
	font-size: 0;
}

.content-footer-check {
	margin-bottom: 20px;
}

.withdrawal-check {
	color: black;
	accent-color: black;
	zoom: 1.5;
}

.check-label {
	position: relative;
	cursor: pointer;
	display: inline-block;
	justify-content: center;
	align-items: center;
}

.label-txt {
	font-size: 13px;
	color: #B2B2B2;
	margin-left: 3px;
	margin-bottom: 5px;
}

.withdrawal a {
	color: #B2B2B2;
}

.withdrawal--border {
	margin-top: 20px;
	margin-bottom: 20px;
}

#withdrawalUser {
	font-size: 13px;
	text-decoration: underline;
	cursor: pointer;
}

.none--withdrawal-a:hover {
	text-decoration: none;
}

.none--withdrawal:active {
	background-color: #666666;
}
</style>
<div class="container">
	<a href="#" class="btn-layer-close"></a>
	<div class="real-withdrawal--header">
		<h2>정말 탈퇴하시겠습니까?</h2>
	</div>
	<div class="content">
		<p>탈퇴하기 클릭 시 바로 탈퇴 처리됩니다.</p>
		<p>탈퇴 후 14일 이내 재가입할 수 없으며,</p>
		<p>재가입 시 동일 이메일을 사용할 수 없습니다.</p>
		<div class="content--footer">
			<div class="content-footer-check">
				<input type="checkbox" class="withdrawal-check" id="check1" name="open"> <label for="check1" class="check-label"><span class="label-txt">TENCO 회원을 탈퇴하겠습니다.</span></label>
			</div>
			<div class="none--withdrawal">
				<a href="/user/withdraw" class="none--withdrawal-a">탈퇴 안 할래요</a>
			</div>
			<form action="/user/withdraw" method="post" class="withdrawal--border">
				<label for="withdrawalUser" class="withdrawal">
					<button type="submit" id="withdrawalUser"
						onclick="if(document.querySelectorAll('#check1:checked').length === 1) { 
                  alert('탈퇴가 완료되었습니다.');
                  return true;
                } else { 
                  alert('약관에 동의해주세요');
                  return false; 
                }">
						탈퇴하기</button>
				</label>

			</form>
		</div>
	</div>
</div>
</div>

<%@ include file="/WEB-INF/view/layout/footer.jsp"%>

```
</details>
<details>
<summary> 👉🏻 myInfoEditor.jsp  </summary>
  
```java
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<%@ include file="/WEB-INF/view/layout/myInfoHeader.jsp"%>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
<link href='https://fonts.googleapis.com/css?family=Noto Sans' rel='stylesheet'>
<style>
body {
	width: 1183px;
	margin: 0 auto;
}

.content {
	font-family: 'Noto Sans';
}

.header {
	display: flex;
	margin-bottom: 40px;
	padding: 20px;
	justify-content: space-between;
}

.body {
	display: flex;
}

.side {
	margin: 30px;
}

.side a {
	color: gray;
	text-decoration-line: none;
}

.side a:hover {
	color: black;
}

.side div {
	margin-bottom: 25px;
}

.content_1 {
	border-radius: 10px;
	margin: 20px;
	padding: 20px;
	display: flex;
	flex-direction: column;
}

.content_1 div {
	display: flex;
}

.content_1 button {
	border-color: #ccc;
	border-radius: 10px;
	margin: 15px 2px 10px 4px;
	border-radius: 10px;
}

.title {
	border-bottom: 3px solid black;
	margin-bottom: 50px;
}

.content {
	display: flex;
	flex-direction: column;
	width: 950px;
}

.myInfo {
	border-bottom: 1px solid #ccc;
	margin-bottom: 50px;
}

.myImage {
	margin-right: 20px;
}

.userGrade {
	border-right: 1px solid #ccc;
	justify-content: center;
	flex: 1;
}

.userPoint {
	flex: 1;
	justify-content: center;
}

.buylist {
	display: flex;
	justify-content: space-between;
}

.buylist a {
	color: #6A6A6A;
	font-size: 13px;
}

.buylist a:hover {
	text-decoration: none;
}

#profileediter {
	display: flex;
	flex-direction: column;
}

#profileediter button:hover {
	background-color: white;
	color: black;
}

#profileediter div button:focus {
	background-color: #EBEBEB;
}

.buyProgress {
	display: flex;
	border: 1px solid #ccc;
	border-radius: 20px;
	background-color: #f8f6f6;
	border-style: none;
	justify-content: space-between;
}

.buyProgress div {
	display: flex;
	flex: 1;
	flex-direction: column;
	align-items: center;
	flex-direction: column;
}

.buyProduct {
	display: flex;
	flex: 1;
	align-items: center;
	padding: 10px;
	border-bottom: 1px solid #D2D2D2;
	display: flex;
}

.buyProduct div {
	display: flex;
	flex: auto;
	flex-direction: column;
	margin: 0 20px;
}

.buyDate {
	display: flex;
	align-items: center;
}

.side h4 {
	color: black;
}

.myInfoDetail {
	display: flex;
	flex-direction: column;
}

.myInfoLogin {
	display: flex;
	flex-direction: column;
	margin-bottom: 30px;
}

.myInfoLogin div {
	flex-direction: column;
	margin: 10px;
}

.myInfoLogin input {
	border: none;
	width: 500px;
	border-bottom: 1px solid #ccc;
}

.myInfoLogin input:focus {
	outline: none;
}

.submit {
	display: flex;
	justify-content: flex-end;
	align-items: flex-end;
	margin-left: 10px;
}

.submit input {
	border-radius: 13px;
	color: black;
	background-color: white;
	padding: 6px 10px;
	border: 1px solid #ccc;
	padding: 10px 14px;
}

.myInfoLogin select {
	appearance: none;
	border: none;
	width: 500px;
	height: 50px;
	border-bottom: 1px solid #ccc;
}

.myInfoLogin select:focus {
	outline: none;
}

.submit input:hover {
	color: #909090;
}

#result_card img {
	max-width: 100%;
	height: auto;
	display: block;
	padding: 5px;
	margin-top: 10px;
	margin: auto;
}

#result_card {
	position: relative;
}

.imgDeleteBtn {
	position: absolute;
	top: 0;
	right: 5%;
	background-color: #ef7d7d;
	color: wheat;
	font-weight: 900;
	width: 30px;
	height: 30px;
	border-radius: 50%;
	line-height: 26px;
	text-align: center;
	border: none;
	display: block;
	cursor: pointer;
}

.button {
	display: flex;
	width: 550px;
	justify-content: flex-end;
}

.userinfo {
	margin-left: 20px;
	padding: 20px;
}
</style>
<div class="content">
	<div class="content_1">
		<div class="title" style="padding-bottom: 10px;">
			<h2>프로필 정보</h2>
		</div>
		<div class="myInfo">
			<form action="/user/myinfoupdateimage" method="post" enctype="multipart/form-data" style="display: flex;">
				<div class="myImage">
					<c:choose>
						<c:when test="${principal.image!=null}">
							<label for="customFile"> <input type="file" class="cutom-file-input" id="customFile" name="file" accept=".jpg,.jpeg,.png"
								style="display: none;"> <img class="m--profile" alt="" src=" <c:url value="/images/uploads/${principal.image}"/>" width="150px"
								height="150" style="margin-top: -20px; border-radius: 150px;">
							</label>
						</c:when>
						<c:otherwise>
							<label for="customFile"><input type="file" class="cutom-file-input" id="customFile" name="file" accept=".jpg,.jpeg,.png"
								style="display: none;"> <img class="m--profile" alt="" src="/images/myinfo.png" width="150px" height="150"
								style="margin-top: -20px; border-radius: 150px;"></label>
						</c:otherwise>
					</c:choose>
					<div id="uploadResult"></div>
				</div>
				<div id="profileediter">
					<div>
						<h3>${user.username}</h3>
					</div>
					<div>
						<div>
							<button type="submit" class="btn btn-outline-dark">이미지 변경</button>
						</div>
			</form>
			<form action="/user/userInfoDeleteimage" method="post" enctype="multipart/form-data" style="display: flex;">
				<button type="submit" class="btn btn-outline-dark">삭제</button>
			</form>
		</div>
	</div>
</div>
</div>
<form action="/user/myinfoupdate" method="post" class="userinfo">
	<div class="myInfoDetail">
		<div class="myInfoLogin">
			<h4>
				<b>로그인 정보</b>
			</h4>
			<div>
				<p>이메일 주소</p>
				<input type="text" value="${user.email}" name="email">
			</div>
			<div>
				<p>비밀번호</p>
				<input type="password" value="${principal.password}" name="password">
			</div>
		</div>
	</div>
	<div class="myInfoDetail">
		<div class="myInfoLogin">
			<h4>
				<b>개인 정보</b>
			</h4>
			<div>
				<p>이름</p>
				<input type="text" value="${user.lastName}" name="lastName">
			</div>
			<div>
				<p>휴대폰 번호</p>
				<input type="text" value="${user.tel}" name="tel">
			</div>
		</div>
	</div>
	<div class="button">
		<div class="submit">
			<input type="submit" value="수정">
		</div>
</form>
<div class="submit">
	<form action="/user/withdraw" method="get">
		<input type="submit" value="탈퇴">
	</form>
</div>
</div>
</div>
</div>
</div>
<script>
	$(".custom-file-input").on(
			"change",
			function() {
				var fileName = $(this).val().split("\\").pop();
				$(this).siblings(".custom-file-label").addClass("selected")
						.html(fileName);
			});
</script>
<%@ include file="/WEB-INF/view/layout/footer.jsp"%>

```
</details>
<details>
<summary> 👉🏻 UserController.jsp 로그인  </summary>
  
```java
        @GetMapping("/sign-in")
	public String signIn() {

		return "user/login";
	}

	// 로그인
	@PostMapping("/sign-in")
	public String signInProc(@Valid LoginResponseDto loginResponseDto, BindingResult bindingResult) {

		LoginResponseDto principal = userService.readUser(loginResponseDto);
		if (principal.getRole().equals("admin")) {
			principal.setPassword(loginResponseDto.getPassword());
			session.setAttribute(Define.PRINCIPAL, principal);
			return "redirect:/admin/admin?currentPage=1&begin=0&range=5";
		}
		principal.setPassword(loginResponseDto.getPassword());
		session.setAttribute(Define.PRINCIPAL, principal);
		return "redirect:/main";
	}
```
</details>
<details>
<summary> 👉🏻 UserController.jsp 회원가입  </summary>
  
```java
        // 회원가입
	@GetMapping("/sign-up")
	public String signUp() {

		return "user/join";
	}

	@PostMapping("/sign-up")
	public String signUpProc(@Valid JoinResponseDto joinResponseDto, BindingResult bindingResult) {

		userService.createUser(joinResponseDto);

		return "user/login";
	}
```
</details>
<details>
<summary> 👉🏻 UserController.jsp 회원탈퇴  </summary>
  
```java
        // 회원탈퇴
	@GetMapping("/withdraw")
	public String withDraw() {

		return "/user/delete";
	}

	// 진짜 회원탈퇴
	@GetMapping("/realwithdrawal")
	public String realwithDrawal() {

		return "/user/realWithdrawal";
	}

	// 회원 탈퇴
	@PostMapping("/withdraw")
	public String withDrawProc(LoginResponseDto loginResponseDto) {
		LoginResponseDto principal = (LoginResponseDto) session.getAttribute(Define.PRINCIPAL);
		userService.userDelete(principal);
		session.invalidate();
		return "redirect:/main";
	}
	// 진짜 회원탈퇴
	@PostMapping("/withdrawUser")
	public String withDrawUserProc(LoginResponseDto principal) {
		userService.userDelete(principal);
		session.invalidate();
		return "redirect:/admin/userList?currentPage=1&begin=0&range=8";
	}
```
</details>
<details>
<summary> 👉🏻 UserController.jsp 로그아웃  </summary>
  
```java
        // 로그아웃
	@GetMapping("/logout")
	public String logout() {

		session.invalidate();

		return "redirect:/main";
	}
```
</details>
<details>
<summary> 👉🏻 UserController.jsp 회원정보 수정  </summary>
  
```java
        // 내 정보 수정 화면 들어가기
	@GetMapping("/myinfoEditor")
	public String myInfoEditor(Integer userId, Model model) {
		LoginResponseDto principal = (LoginResponseDto) session.getAttribute(Define.PRINCIPAL);
		User user = userService.readUserInfo(principal.getId());
		model.addAttribute("user", user);
		user.getPassword();
		return "/user/myInfoEditor";

	}

	// 내 정보 수정하기
	@PostMapping("/myinfoupdate")
	public String myInfoUpdate(@Valid UserInfoRequestDto userInfoRequestDto, BindingResult bindingResult) {
		LoginResponseDto principal = (LoginResponseDto) session.getAttribute(Define.PRINCIPAL);
		userService.updateUserInfo(userInfoRequestDto, principal.getId());
		if (principal.getPassword().equals(userInfoRequestDto.getPassword()) == false) {
			session.invalidate();
			return "redirect:/user/sign-in";
		}

		return "redirect:/user/myinfoEditor";
	}

	// 내정보 이미지 넣기
	@PostMapping("/myinfoupdateimage")
	public String myInfoImageUpdate(UserInfoRequestDto userInfoRequestDto) {
		// 이미지넣기
		MultipartFile file = userInfoRequestDto.getFile();
		if (file.isEmpty() == false) {

			if (file.getSize() > Define.MAX_FILE_SIZE) {
				throw new CustomRestfullException("파일 크기가 너무 큽니다.", HttpStatus.BAD_REQUEST);
			}
			try {
				String saveDirectory = Define.UPLOAD_DIRECTORY;

				File dir = new File(saveDirectory);
				if (dir.exists() == false) {
					dir.mkdirs();
				}
				UUID uuid = UUID.randomUUID();
				String fileName = uuid + "_" + file.getOriginalFilename();
				String uploadPath = Define.UPLOAD_DIRECTORY + File.separator + fileName;
				File destination = new File(uploadPath);
				file.transferTo(destination);

				userInfoRequestDto.setOriginFileName(file.getOriginalFilename());
				userInfoRequestDto.setUploadFileName(fileName);
			} catch (Exception e) {
				e.printStackTrace();
			}
			LoginResponseDto principal = (LoginResponseDto) session.getAttribute(Define.PRINCIPAL);
			userService.updateUserInfoImage(userInfoRequestDto, principal.getId());
			User user = userService.readUserInfo(principal.getId());
			principal.setImage(user.getImage());
			return "redirect:/user/myinfoEditor";

		}

		return "redirect:/user/myinfoEditor";
	}

	// 내정보 이미지 삭제하기
	@PostMapping("/userInfoDeleteimage")
	public String userInfoDeleteimage(UserInfoRequestDto userInfoRequestDto) {
		LoginResponseDto principal = (LoginResponseDto) session.getAttribute(Define.PRINCIPAL);
		userService.updateUserInfoImage(userInfoRequestDto, principal.getId());
		User user = userService.readUserInfo(principal.getId());
		principal.setImage(null);
		return "redirect:/user/myinfoEditor";
	}
```
</details>
<details>
<summary> 👉🏻 UserService.jsp 로그인 </summary>
  
```java
        // 로그인
	@Transactional
	public LoginResponseDto readUser(LoginResponseDto loginResponseDto) {
		User userEntity = userRepository.findByLoginDto(loginResponseDto);
		if (userEntity == null) {
			throw new CustomRestfullException("아이디 혹은 비밀번호가 틀렸습니다.", HttpStatus.INTERNAL_SERVER_ERROR);
		}
		if (userEntity.getWithdraw() == 0) {
			throw new CustomRestfullException("탈퇴한 아이디입니다.", HttpStatus.INTERNAL_SERVER_ERROR);
		}
		boolean isMatched = passwordEncoder.matches(loginResponseDto.getPassword(), userEntity.getPassword());
		if (isMatched == false) {
			throw new CustomRestfullException("아이디 혹은 비밀번호가 틀렸습니다.", HttpStatus.INTERNAL_SERVER_ERROR);
		}
		LoginResponseDto dtoResult = new LoginResponseDto();
		dtoResult.setId(userEntity.getId());
		dtoResult.setUsername(userEntity.getUsername());
		dtoResult.setPassword(userEntity.getPassword());
		dtoResult.setImage(userEntity.getImage());
		dtoResult.setRole(userEntity.getRole());
		dtoResult.setWithdraw(userEntity.getWithdraw());

		return dtoResult;
	}
```
</details>
<details>
<summary> 👉🏻 UserService.jsp 회원가입 </summary>
  
```java
        // 회원가입
	@Transactional
	public void createUser(JoinResponseDto joinResponseDto) {
		String rawPwd = joinResponseDto.getPassword();
		String hashPwd = passwordEncoder.encode(rawPwd);
		int resultAdmin = 0;
		int result = 0;

		// 중복체크 (count함수로 0이면 가입가능 1이면 가입불가능)
		if (userRepository.findDuplicatedId(joinResponseDto.getUsername()) == 1) {
			throw new CustomRestfullException("사용중인 아이디입니다.", HttpStatus.INTERNAL_SERVER_ERROR);
		}

		joinResponseDto.setPassword(hashPwd);
		if (joinResponseDto.getRole() == null || !joinResponseDto.getRole().isEmpty()) {
			if (!joinResponseDto.getRole().equals("green")) {
				throw new CustomRestfullException("관리자 비밀번호가 일치하지 않습니다.", HttpStatus.INTERNAL_SERVER_ERROR);
			} else {
				resultAdmin = userRepository.insertAdmin(joinResponseDto);
			}
		} else {
			result = userRepository.insertUser(joinResponseDto);
		}
		if (result != 1 && resultAdmin == 0) {
			throw new LoginException("회원가입 실패", HttpStatus.INTERNAL_SERVER_ERROR);
		} else if (result == 1 && resultAdmin == 0) {
		}
	}
```
</details>
<details>
<summary> 👉🏻  UserService.jsp 회원 탈퇴 </summary>
  
```java
        // 회원 탈퇴하기
	@Transactional
	public int userDelete(LoginResponseDto loginResponseDto) {
		int result = userRepository.deleteUser(loginResponseDto);
		if (result != 1) {
			throw new LoginException("회원탈퇴에 실패하였습니다.", HttpStatus.INTERNAL_SERVER_ERROR);
		}
		return result;
	}
```
</details>
<details>
<summary> 👉🏻  UserService.jsp 회원 정보 수정 및 이미지 수정</summary>
  
```java
        // myinfo에서 유저 이미지 update하기
	@Transactional
	public int updateUserInfoImage(UserInfoRequestDto userInfoRequestDto, Integer principalId) {
		LoginResponseDto user = new LoginResponseDto();
		user.setImage(userInfoRequestDto.getUploadFileName());
		user.setId(principalId);
		int result = userRepository.updateUserInfoImage(user);
		if (result != 1) {
			System.out.println("정보 수정에 실패하였습니다.");
		}
		return result;
	}
// myinfo에서 유저정보 update하기
	@Transactional
	public int updateUserInfo(UserInfoRequestDto userInfoRequestDto, Integer principalId) {
		User user = new User();
		user.setEmail(userInfoRequestDto.getEmail());
		String rawPwd = userInfoRequestDto.getPassword();
		String hashPwd = passwordEncoder.encode(rawPwd);
		user.setPassword(hashPwd);
		user.setLastName(userInfoRequestDto.getLastName());
		user.setTel(userInfoRequestDto.getTel());
		user.setId(principalId);
		int result = userRepository.updateUserInfo(user);
		if (result != 1) {
			System.out.println("정보 수정에 실패하였습니다.");
		}
		return result;
	}
```
</details>
<details>
<summary> 👉🏻  user.xml 로그인 </summary>
  
```java
        <select id="findByLoginDto" resultType="com.tenco.tencoshop.repository.model.User">
		select * from user_tb
		where username=#{username}
	</select>
```
</details>
<details>
<summary> 👉🏻 user.xml 회원가입 </summary>
  
```java
        <select id="findDuplicatedId" resultType="int">
		select count(*) from user_tb
		where username = #{username}
	</select>
```
</details>
<details>
<summary> 👉🏻 user.xml 회원 정보 이미지 수정 </summary>
  
```java
        <update id="updateUserInfoImage">
		update user_tb set
		image=#{image}
		where id=#{id}
	</update>
```
</details>
<details>
<summary> 👉🏻 user.xml 회원 정보 수정 </summary>
  
```java
	<update id="updateUserInfo">
		update user_tb set
		email=#{email},
		password=#{password},
		last_name=#{lastName},
		tel=#{tel}
		where id=#{id}
	</update>
```
</details>
<details>
<summary> 👉🏻 user.xml 회원 탈퇴 </summary>
  
```java
	<update id="deleteUser">
		update user_tb set
		withdraw = 0,
		username=#{id}000
		where id = #{id}
	</update>
```
</details>

<br>

### 2️⃣ 상품 구매 및 장바구니
💬 *내가 구매한 상품 리뷰 작성 및 삭제, 장바구니 담기가 가능합니다.*

<table border="0" >
    <tr>
        <td>    <img width="400" src="https://user-images.githubusercontent.com/124985978/235610186-c4ea3638-cf1f-467f-9942-7f5f21afa990.png"> </img></td>
        <td>    <img width="400" src="https://user-images.githubusercontent.com/124985978/235612046-c17ae348-2619-4962-94eb-8557278f568d.png"> </img></td>
        <td>    <img width="400" src="https://user-images.githubusercontent.com/124985978/235612756-972a43bb-2b9b-48b6-9a20-2b86cfb682cb.png"> </img></td>
   </tr>
</table>

- 일반 계정 로그인 시 후기 작성 가능
  - 구매확정을 누르면 배송 상태가 배송 완료로 변경됩니다.
  - 장바구니에 담은 상품은 바로 구매가 가능합니다.
- 관리자는 작성된 후기에 답글을 남길 수 있습니다.


<br>

### 3️⃣ Paging 처리
💬 *상품이 너무 많을 때는 페이지를 이용하여 깔끔하게 정리할 수 있습니다.*

![paging](https://user-images.githubusercontent.com/124985978/235826694-d612aa17-4b4a-4d1d-afa2-fa3ffe42240f.png)


- 페이지를 숫자를 눌러 편하게 이동할 수 있습니다.

<details>
<summary> 👉🏻   </summary>
  
```java

```
</details>

<br>

### 4️⃣ 검색 기능
💬 *찾고싶은 상품이 있을 때 검색기능을 이용하여 쉽게 찾을 수 있습니다.*

![search](https://user-images.githubusercontent.com/124985978/235826706-d6cc388b-021c-49fd-93d6-dd9ca7df0ec6.png)

- 페이지가 너무 많아 상품을 찾기 힘들 때 검색 기능을 이용할 수 있습니다.

<details>
<summary> 👉🏻   </summary>
  
```java

```
</details>

<br>

### 5️⃣ 공지사항 및 FAQ
💬 *서비스를 이용하는 클라이언트의 편의성을 위한 카테고리입니다.*

<table border="0" >
    <tr>
        <td>    <img width="400" src="https://user-images.githubusercontent.com/124985978/235826210-08287157-7f48-4fa4-a3d5-98bc646db9bd.png"> </img></td>
        <td>    <img width="400" src="https://user-images.githubusercontent.com/124985978/235826302-08393b31-762d-4989-b116-27990bd31fce.png"> </img></td>
   </tr>
</table>

- 클라이언트의 궁금한 점을 바로 해소 시킬 수 있는 FAQ 카테고리가 있습니다.
  - 관리자가 클라이언트에게 공지할 수 있는 공지사항 카테고리가 있습니다.


<details>
<summary> 👉🏻   </summary>
  
```java

```
</details>

## 🚀 합성 이미지

  <table border="0" >
    <tr>
        <td>    <img width="400" src="https://user-images.githubusercontent.com/124985978/235613820-53b248e0-83eb-4f2a-b3d0-454fba08d840.png"> </img></td>
        <td>    <img width="400" src="https://user-images.githubusercontent.com/124985978/235613835-3bca9143-9780-4c82-aa5b-5869d337c9ff.png"> </img></td>
        <td>    <img width="400" src="https://user-images.githubusercontent.com/124985978/235613840-0970c268-ed0c-4920-9b2f-91bed44f6fc9.png"> </img></td>
   </tr>
</table>
