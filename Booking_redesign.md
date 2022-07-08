# 1. 메인 페이지
------
## 1.1. 도서 추천 캐러셀

* <U>**최근 검색어**</U> 와 <U>**관심사**</U>를 기반으로한 도서 추천 캐러셀

```
// 캐러셀 로직

if(로그인 한 경우){
    1. 최근 검색어가 5개 이상 => 검색어 기준으로 추천
    2. 최근 검색어가 0보다 크고 5보다 작을 때 => 검색어로 채우고 + 나머지는 관심사로 채움
    3. 최근 검색어가 없는 경우 => 관심사로 추천
} else { // 비회원
    베스트셀러로 추천
}
```
<br>

## 1.2. Booking 버튼   

* <U>**관심사**</U> 를 기반으로한 맞춤 도서 추천 버튼

```
// Booking 로직 

if(로그인 한 경우){
    관심사로 100개 짤라서 리스트에 담음
} else { // 비회원
    전체 관심사 카테고리를 담은 배열을 섞고 
    첫번째 인덱스를 가져와서 100개 뽑음 
    (예 : 카테고리가 it가 걸리면 it에 대한 책 100권 랜덤 추천)
}

```

<br>

# 2. 로그인 기능

## 2.1. 모달 방식 로그인
  * 모달 바깥영역을 클릭하면 창이 닫힙니다.
  * 정규표현식에 위배시, 숨겨진 요소에 <U>**클래스를 부여하는 방식**</U> 으로 유효성검사 결과를 드러냅니다.
<br>

```
//by 준영, 로그인버튼 클릭시 유효성체크 및 제출
var loginClickCheck = 0;

//영소문자 조합 정규표현식
var alphanumeric = /^(?=.*\d)(?=.*[a-z])[0-9a-z]*$/;
	
function login(){
	loginClickCheck = 1;
	var loginId = $("#loginId").val();
	var loginPwd = $("#pwd").val();
	var saveIdCheck = $('#saveId:checked').val();
	var error = ((loginId === '' || loginPwd === '') ? 1 : 0 );
	 	
	var loginData = {loginId : loginId, pwd : loginPwd};
		
	switch(error){
	case 0:
		if(!alphanumeric.test(loginId) || !alphanumeric.test(loginPwd)){
			$('.errorValid-off').attr('class','errorValid-on');
			$('#loginId').focus();
			return;
		}else{
			$.ajax({
				type : 'POST',
				url:"${pageContext.request.contextPath}/v1/users/login",
				dataType : "json",
				contentType : "application/json; charset=utf-8",
				data : JSON.stringify(loginData),
				success : function(result){
					$("#url").val(window.location.href);
					$("#loginForm").submit();
					$("#popup").fadeOut();
				},
				error : function(result) {
					// 로그인 실패시 (아이디 또는 비밀번호가 틀린 경우) 
					$('.errorValid-off').attr('class','errorValid-on');
				}
			});
		}
		break;
	case 1:
		if(loginId == '' && loginPwd == ''){
			$('.errorId-off').attr('class','errorId-on');
			$('.loginId').attr('class','loginId-error');
			$('.errorPwd-off').attr('class','errorPwd-on');
			$('.pwd').attr('class', 'pwd-error');
			$('#loginId').focus();
			return;
		}else if(loginId == ''){
			$('.errorId-off').attr('class','errorId-on');
			$('.loginId').attr('class','loginId-error');
			$('#loginId').focus();
			return;
		}else if(loginPwd == ''){
			$('.errorPwd-off').attr('class','errorPwd-on');
			$('.pwd').attr('class','pwd-error');
			$('#pwd').focus();
			return;
		}
	}	
}  
		
```
<br>

## 2.2. 테스터 로그인 기능


 * 원활한 테스팅을 위한 테스터용 로그인 기능.
 * <U>**테스터 로그인**</U> 클릭 시 테스팅계정으로 자동 로그인이 됩니다.

<br>

# 3. 회원가입 기능
## 3.1. 회원가입 유효성 검사 
  * Validate.js 라이브러리를 이용한 유효성 검사
  * 유효성 검사 위배 시
    * 입력창 focus 및 border 선이 붉게 강조됩니다.
    * 위배사항 메시지가 안내됩니다.  
  * 유효성 검사 통과 시
    * 에러 메시지와 border 선이 정상화 됩니다.
<br>

```
//by 준영, Validate.js 라이브러리 
$(document).ready(function () { 
    var loginId = $("#signupId").val();
    //영문숫자만
    jQuery.validator.addMethod("alphanumeric", function (value, element) {
        return this.optional(element) || /^(?=.*\d)(?=.*[a-z])[0-9a-z]*$/.test(value);
    });
    // validate signup form on keyup and submit
    $('#signupForm').validate({
        errorPlacement: function(error, element) {
        	if(element.is(":checkbox")){
        		element.parent().after(error);
        	}else{
        		element.after(error);
        	}
        },
    	rules: {
            loginId:{
            	required:true, 
            	minlength:5, 
            	maxlength:10, 
            	alphanumeric: true,
	        remote : {
		    url : '${pageContext.request.contextPath }/v1/signup'+loginId,
		    type : "get"
	        }
            },
            pwd: {required:true, minlength:5, maxlength:10, alphanumeric: true},
            pwd2: {required:true, equalTo:'#signupPwd'},               
            email: {required:true, email:true},
            chk_care: 'required',
            terms: 'required'
        },
        messages: {
            loginId: {
                 required:"필수 입력 항목입니다.",
                 minlength: "최소 5자 이상 입력해 주세요.",
                 maxlength: "최대 10자 이내로 입력해 주세요.",
                 alphanumeric: "영문 소문자와 숫자 조합으로만 입력해 주세요.",
                 remote : "이미 존재하는 아이디 입니다."
                 },
            pwd:{
            	required: "필수 입력 항목입니다.",
            	minlength: "최소 5자 이상 입력해 주세요.",
                maxlength: "최대 10자 이내로 입력해 주세요.",
                alphanumeric: "영문 소문자와 숫자 조합으로만 입력해 주세요."
            },
            pwd2: {
                required: "필수 입력 항목입니다.",
                equalTo: "암호를 다시 확인하세요" 
                },
            email: {
                required:"필수 입력 항목입니다.",
                email: "이메일 형식으로 입력해 주세요."
                },
            chk_care: "필수 입력 항목",
            terms: "※&nbsp;이용약관에 동의해 주세요."
        },
        submitHandler: function (frm){
           	var care = $('input:checkbox[name="care"]:checked');
           	if (!care) {
           		alert("관심사를 한가지 이상 선택해 주세요.");
           		return;
           	}
           	var careList = '';
           	
           	for(var i=0; i<care.length; i++) {
           		if(i == care.length-1) {
           			careList += care[i].value;
           		} else {
           			careList += care[i].value + ",";
           		}
           	}
           	
           	var data = {
           		loginId : $("#signupId").val(),
           		pwd : $("#signupPwd").val(),
           		email : $("#email").val(),
           		care : careList 
           	};
           		
           	$.ajax({
           		url:"${pageContext.request.contextPath }/v1/user",
           		method:"post",
           		dataType : "json",
           		contentType : "application/json; charset=utf-8",
           		data : JSON.stringify(data),
           		success:function(data) {
	            	frm.submit();
           			alert("회원가입이 완료 되었습니다.");
           			location.href = "http:/booking/";
           		},
           		error : function(data) {
           			
           		}
           	});
        },
        success: function(e){
           
        }
        
    });
    
});
```
<br>

# 4. 전체 도서 페이지
## 4.1 분류별 도서 ( 카테고리 )
  * 네이버 책 API 에서 제공하는 대분류 25가지 및 소분류로 구분지은 기능 
  * 인기도서 / 최신도서 / 추천도서 기능
    * 판매량 순 정렬
    * 출간일 순 정렬
    * 유사도 순 정렬
<br>

# 5. 베스트셀러 페이지
## 5.1. Top 200 베스트셀러
  * 별점 평점 기능
  * 리뷰 수 기능
  * 장바구니 담기, 바로 구매 기능
  * 1 ~ 50 / 51 ~ 100 / 101 ~ 150 / 151 ~ 200 위 정렬
    * 각 탭별로 인피니트 스크롤 페이징 기능
<br>

# 6. 도서 리뷰 페이지
## 6.1. 리뷰 게시판
  * 조회순 / 별점순 / 최신순 정렬
  * 리뷰 게시판 페이징
  * 게시판 내 검색 
  * 리뷰 프리뷰 기능
    * hover 시 리뷰 미리보기 기능
  * 스포일러 필터링 기능
    * blur 처리로 hover 시 스포일링 방지 처리
    * 클릭 시 confirm() 메소드로 확인창 출력  
<br>

## 6.2. 리뷰 작성
  * 책 검색 ( 팝업 방식의 책 검색창 ) 
    * 책 선택(클릭) 시 제목과 isbn 정보를 가지고 부모창으로 들고온다.
    ```
    //by 준영, 책 선택 및 팝업닫기
    $('.move').on('click', function(e){
        e.preventDefault();
		
        var name = $(this).data('title');
        var isbn = $(this).data('isbn');
        var image = $(this).data('image');
        //hmtl 마크업 떼기
        var title = name.replace(/(<([^>]+)>)/ig,"");
        var bookChk = $(opener.document).find('input[id=bookSelect]');
		
        $(opener.document).find('#bookTitle').val(title);
        $(opener.document).find('#isbn').val(isbn);
        $(opener.document).find('#imagePath').val(image);
        $(opener.document).find('#selected').attr("src" , image );
		
        if(bookChk.is(':checked') == false){
            bookChk.click();
        }
		
        $(opener.document).find('#selected').css({
	    "width":"147px" ,
	    "height":"167px",
	    "border":"1px solid #333",
	    "border-radius":"6px",
            "position":"absolute",
	    "top":"-2px",
	    "left":"-1px"	
        });
        window.close();
    })
    ```

  * 작성 필수 요소 유효성 검사
    * Validate.js 라이브러리 활용한 Form 제출 막기
    ```
    //by 준영, Validate.js 라이브러리 
    $(document).ready(function () { 
		
    $('#insertForm').validate({
        errorPlacement: function(error, element) {
            if(element.is("#bookSelect")){
        	$('#searchBtn, #title-L, #isbn-L').after(error);
            }else if(element.is("#reviewTitle")){
        	$('#reviewTitle-L').after(error);
            }else if(element.is("#star_Chk")){
        	$('#star-L').after(error);
            }else if(element.is("#content")){
        	$('#content-L').after(error);
            }
        },
    	rules: {
    	    bookSelect:{
    		required: true
    	    },
            reviewTitle: {
                required: true
            },
	    star_Chk: {
                required: true
            },               
            content: {
                required: true
            }
        },
        messages: {
            bookSelect: "*",
            bookTitle: "*",
            reviewTitle: "*",
            star_Chk: "*",
            content: "*"
        },
        submitHandler: function (frm){
            var spoCheckYn = $('input:checkbox[id="spoCheck"]').is(":checked");
    	    var spoCheckData = (spoCheckYn ? "Y" : "N");
    		
    	    var data = {
    	        isbn : $("#isbn").val(),
    		reviewTitle : $("#reviewTitle").val(),
    		rating : $("#rating").val(),
                content : $("#content").val(),
    		spoCheck : spoCheckData,
    		bookTitle : $("#bookTitle").val(),
    		imagePath : $("#selected").attr('src')
    	    };
    	    $.ajax({
    		url:"${pageContext.request.contextPath}/v1/review",
    		method:"post",
    		dataType : "json",
    	    	contentType : "application/json; charset=utf-8",
    		data : JSON.stringify(data),
    		success:function(data) {
    	            location.href="${pageContext.request.contextPath }/reviews";
    		},
    		error : function(data) {
    		    alert('저장 실패');
    	        }
            });
        },
        success: function(e){
        }    
    });
    ``` 
<br>

# 7. 마이페이지
## 7.1. 활동정보 
  * 작성글 / 작성댓글 / 북카트 / 주문내역
    * 작성한 리뷰를 모아서 확인할 수 있다.
    * 작성한 댓글을 모아서 확인할 수 있다.
    * 북카트에 담은 상품을 확인할 수 있다.
    * 주문 내역을 확인할 수 있다.
      * pickadate.js 라이브러리를 활용한 기간별 조회 기능
<br>

## 7.2. 계정관리
  * 계정정보 수정 / 비밀번호 수정 / 최근 검색 기록 관리
    * 
    *
    *
<br>

# 8. 북카트 
## 8.1. 상품 관리
  * 수량 변경
  * 상품 삭제
  * 선택 삭제

# 9. 서점 찾기
## 9.1 서점 검색
  * 지역별 서점 검색
  * 브랜드별 서점 검색

