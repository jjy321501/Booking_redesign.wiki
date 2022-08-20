# 1. 메인 페이지
------
## 1.1. 도서 추천 캐러셀
<table>
    <tr>
        <td align="center">
        도서 추천 캐러셀
        </td>
    </tr>
    <tr>      
        <td align="center" >
            <img  alt="image" src="https://user-images.githubusercontent.com/72749783/178042299-9ba79f98-db51-4256-8459-5dacedded6f0.gif">
        </td>
    </tr>
</table>
    
* <U>**최근 검색어**</U> 와 <U>**관심사**</U>를 기반으로한 도서 추천 캐러셀

```ts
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
<table>
    <tr>
        <td align="center">
        Booking 버튼
        </td>
    </tr>
    <tr>      
        <td>
            <img  alt="image" src="https://user-images.githubusercontent.com/72749783/178042309-77ab7245-c9b2-4a4e-b623-bbca78356dd1.gif">
        </td>
    </tr>
</table>

 *  <U>**관심사**</U>를 기반으로한 맞춤 도서 추천 버튼

```ts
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
<table>
    <tr>
        <td align="center">
        모달 로그인
        </td>
    </tr>
    <tr>      
        <td>
            <img  alt="image" src="https://user-images.githubusercontent.com/72749783/178044228-4de44809-1208-409e-80b4-820a72e9706e.gif">
        </td>
    </tr>
</table>

  * 모달 바깥영역을 클릭하면 창이 닫힙니다.
  * ```정규표현식에 위배시```
    * Error 메시지가 숨겨진 요소에 <U>**클래스를 부여하는 방식**</U> 으로 유효성검사 결과를 드러냅니다.

    ```ts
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


 * 간단한 테스팅을 위한 테스터용 로그인 기능.
 * <U>**테스터 로그인**</U> 클릭 시 테스팅계정으로 자동 로그인이 됩니다.

<br>

# 3. 회원가입 기능

## 3.1. 회원가입 유효성 검사
<table>
    <tr>
        <td align="center">
        회원가입 유효성 검사
        </td>
    </tr>
    <tr>      
        <td>        
            <img  alt="image" src="https://user-images.githubusercontent.com/72749783/178048919-5ae0c580-62f0-40fc-89d1-a4a21403f8eb.gif">
        </td>
    </tr>
</table>
 
  * Validate.js 라이브러리를 이용한 유효성 검사
  * ```유효성 검사 위배 시```
    * 입력창 focus 및 border 선이 붉게 강조됩니다.
    * 위배사항 메시지가 안내됩니다.  
  * ```유효성 검사 통과 시```
    * 에러 메시지와 border 선이 정상화 됩니다.
    <br>

    ```ts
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

## 4.1 분류별 도서 
<table>
    <tr>
        <td align="center">
        분류별 도서
        </td>
    </tr>
    <tr>      
        <td>
            <img  alt="image" src="https://user-images.githubusercontent.com/72749783/178049734-aed93c0e-17dc-4ce5-8201-57c5d487780f.gif">
        </td>
    </tr>
</table>

  * 네이버 책 API 에서 제공하는 대분류 25가지 및 소분류로 구분지은 기능
  * 인기도서 / 최신도서 / 추천도서 기능
    * 판매량 순 정렬
    * 출간일 순 정렬
    * 유사도 순 정렬
<br>

# 5. 베스트셀러 페이지

## 5.1. 베스트셀러 Top 200
<table>
    <tr>
        <td align="center">
        베스트셀러
        </td>
    </tr>
    <tr>      
        <td>
            <img  alt="image" src="https://user-images.githubusercontent.com/72749783/178050991-9f54154b-ebbb-4b5c-bda0-99dc2d98f02f.gif">
        </td>
    </tr>
</table>

  * 별점 평점 기능
  * 리뷰 수 기능
  * 장바구니 담기, 바로 구매 기능
  * Top 1 ~ 50 / 51 ~ 100 / 101 ~ 150 / 151 ~ 200 위 분류
    * 각 탭별로 인피니트 스크롤 페이징 기능 <br>
    ```ts
    $(window).on("scroll", function(){
        if (scrollCount <= 3) {
            //위쪽으로 스크롤된 길이 구하기
            var scrollTop=$(window).scrollTop();
            //window 의 높이
            var windowHeight=$(window).height();
            //document(문서)의 높이
            var documentHeight=$(document).height();
            //바닥까지 스크롤 되었는지 여부
            var isBottom = scrollTop + windowHeight >= documentHeight;
            if(isBottom){//만일 바닥까지 스크롤 했다면...
            $('.load-more').attr('class','load-more-on');	
                setTimeout(() => {
                    scrollCount++;
                    topBestSeller(start+(10*scrollCount));
                    $('.load-more-on').attr('class','load-more');
                }, 100);
            }
        }else{
            $('.load-more').hide();
        }
    });	
    ```
  * TOP 버튼 기능
    * 페이지 상단으로 갈 때 한번에 올리는 기능
    ```js
    //by준영, 맨위로 가기 버튼
    $(document).ready(function(){
        $(window).scroll(function(){
            // top button controll
            if ($(this).scrollTop() > 500) {
                $('#topButton').fadeIn();
	    } else {
	        $('#topButton').fadeOut();
            }
        });

        $("#topButtonImg").click(function(){
            $('html, body').animate({scrollTop:0}, '300');
        });
    });
    ```
<br>

# 6. 도서 리뷰 페이지

## 6.1. 리뷰 게시판
<table>
    <tr>
        <td align="center">
        리뷰 게시판
        </td>
    </tr>
    <tr>      
        <td>
            <img  alt="image" src="https://user-images.githubusercontent.com/72749783/178054482-52ac95b8-df54-4b42-839f-9b1a43959bc6.gif">
        </td>
    </tr>
</table>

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
<table>
    <tr>
        <td align="center">
        리뷰 작성
        </td>
    </tr>
    <tr>      
        <td>
            <img width="450" height="480" alt="image" src="https://user-images.githubusercontent.com/72749783/178055306-68fa1327-ab92-46ac-b6ef-4c472232669e.gif">
        </td>
    </tr>
</table>
<br>

  * 책 검색 ( 팝업 방식의 책 검색창 ) 
    * 책 선택(클릭) 시 제목과 isbn 정보를 가지고 부모창으로 들고온다. <br>
    
    ```js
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
    * Validate.js 라이브러리 활용한 Form 제출 막기 <br>

    ```js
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
<table>
    <tr>
        <td align="center">
        상단 활동바
        </td>
        <td align="center">
        주문 내역
        </td>
    </tr>
    <tr>      
        <td>
            <img width="1000" height="350" alt="image" src="https://user-images.githubusercontent.com/72749783/178112967-54e6aa0b-0262-486c-8a79-3d20fb47071a.gif">
        </td>
        <td>
            <img width="1000" height="350" alt="image" src="https://user-images.githubusercontent.com/72749783/178113863-45d5fca1-f25f-4cbc-96bf-fe0accb12d2e.gif">
        </td>
    </tr>
</table>

  * 작성글 / 작성댓글 / 북카트 / 주문내역
    * 작성한 리뷰들을 한 눈에 확인할 수 있다.
    * 작성한 댓글들을 한 눈에 확인할 수 있다.
    * 북카트에 담은 상품을 확인할 수 있다.
    * 주문 내역을 확인할 수 있다.
      * Pickadate.js 라이브러리를 활용한 기간별 조회 기능
<br>

## 7.2. 계정정보 수정
<table>
    <tr>
        <td align="center">
        계정정보 수정
        </td>
    </tr>
    <tr>      
        <td>
            <img width="400" height="600" alt="image" src="https://user-images.githubusercontent.com/72749783/178116146-fbdf0298-18ae-4f5b-83dd-b9be55e396bf.gif">
        </td>
    </tr>
</table>
 
  * 프로필 이미지를 변경할 수 있다.
  * 이메일을 수정할 수 있다.
    * 정규표현식을 이용하여 이메일 형식을 검증할 수 있다.  
  * 관심사를 수정할 수 있다.
    * <U>**최대 3가지 관심사**</U>만 선택할 수 있도록 제한을 두었습니다.

    ```js
    function CountChecked(obj){
        var care = $('input[name=care]:checked').length;
        if( care >= 3 ) {
            console.log(care);
            $('[name="care"]:not(:checked)').attr("disabled", "disabled");
        }else if( care < 3 ) {
            $('input[name=care]').removeAttr("disabled");
        }
    }
    ```


## 7.3. 비밀번호 수정
<table>
    <tr>
        <td align="center">
        비밀번호 수정
        </td>
    </tr>
    <tr>      
        <td>
             <img width="400" height="450" alt="image" src="https://user-images.githubusercontent.com/72749783/178116152-3c5c933d-57ac-4f64-8229-6e45bbf51276.gif">
        </td>
    </tr>
</table>
  
  * ```이전 비밀번호와 동일한 경우``` 
    * 숨겨진 Error 메시지가 담긴 요소에 <U>**클래스 부여하는 방식**</U>으로 유효성 검사를 할 수 있습니다.
    ```js
    //by 준영, 새 패스워드는 현재 패스워드 그대로 안되게 하는 코드
    $("#newPwd").keyup(function(){
        var pwd_validate = document.querySelector('label[for=currentPwd]').textContent;
        var newPwd_validate = document.querySelector('.prevPwd');
        var currentPwd = $('#currentPwd').val();
        var newPwd = $('#newPwd').val();
        if( pwd_validate == ''){
	    if( (currentPwd == newPwd) == true ){
	        newPwd_validate.style.display='block';		
	        $('.input-newPwd').addClass('input-newPwd-error');
	        document.querySelector('.pwd-updateformBtn').setAttribute('type','button');
	    }else if((currentPwd == newPwd) == false){
	        newPwd_validate.style.display='none';
	        $('.input-newPwd').removeClass('input-newPwd-error');
	        document.querySelector('.pwd-updateformBtn').setAttribute('type','submit');
            }
        }
    })
    ```
  * Validate.js 를 이용한 비밀번호 수정 유효성 검사
 
## 7.4. 최근 검색 기록
<table>
    <tr>
        <td align="center">
        최근 검색 기록
        </td>
    </tr>
    <tr>      
        <td>
              <img width="650" height="400" alt="image" src="https://user-images.githubusercontent.com/72749783/178116170-5495d155-57a5-45b4-9342-ee9664afdda7.gif">
        </td>
    </tr>
</table>
<br>
    
  * 최근 검색 기록을 관리할 수 있다.

<br>

# 8. 북카트
     
## 8.1. 상품 수량 변경
<table>
    <tr>
        <td align="center">
        상품 수량 변경
        </td>
    </tr>
    <tr>      
        <td>
              <img width="700" height="500" alt="image" src="https://user-images.githubusercontent.com/72749783/178115898-0e83e7d0-052a-48d0-8b02-598895f22387.gif">
        </td>
    </tr>
</table>

  * 클릭한 증가, 감소 버튼 인접한 input 요소의 val 값을 조절합니다. <br>

    ```js
    //by준영 수량 +- 기능_210311-----------------------------
    $('.plus').click(function(){ 
        //증가버튼에 인접한 input type="number" 선택
        var  $input = $(this).parent().find("input[type=number]");
        //현재 숫자값
        var currentNumber = parseInt( $input.val() );
        if(currentNumber >= 100){
            currentNumber;
        }else{
            currentNumber++;//1 증가 시키기
            //증가 시킨값 다시 넣어주기
            $input.val( currentNumber );
        }
    });
    $('.minus').click(function(){ 
        //감소버튼에 인접한 input type="number" 선택
        var  $input = $(this).parent().find("input[type=number]");
        //현재 숫자값
        var currentNumber = parseInt( $input.val() );
        if(currentNumber <= 1){
            currentNumber;
        }else{
            currentNumber--;//1 감소시키기
            //감소 시킨값 다시 넣어주기
            $input.val( currentNumber );
        }
    });
    ```

 

## 8.2. 상품 삭제
<table>
    <tr>
        <td align="center">
        상품 삭제
        </td>
    </tr>
    <tr>      
        <td>
            <img width="700" height="500" alt="image" src="https://user-images.githubusercontent.com/72749783/178115906-e24c831c-29b7-49aa-b415-8b7a495f031c.gif">
        </td>
    </tr>
</table>

  * 해당 열의 상품을 삭제합니다. <br>

    ```js
    function deleteCart(cartId){
	var deleteConfirm = confirm("해당 책을 삭제 하시겠습니까?");
	if(deleteConfirm == true) {
	    $.ajax({
	        url:"${pageContext.request.contextPath}/v1/user/${sessionScope.id}/cart/"+cartId,
	        method:"delete",
	    }).done(function(response){
		location.reload();
	    });
	} else {
	    return false;
        }
    }
    ```

## 8.2. 선택 삭제
<table>
    <tr>
        <td align="center">
        상품 선택 삭제
        </td>
    </tr>
    <tr>      
        <td>
              <img width="700" height="500" alt="image" src="https://user-images.githubusercontent.com/72749783/178115910-b302b76b-6e30-4489-88e9-b67843ef54bb.gif">
        </td>
    </tr>
</table>

 * 북카트 내 상품을 선택하여 삭제할 수 있습니다.
 * 상품을 전체선택 후, 일괄 삭제할 수 있습니다. <br>

    ```js
    //by준영, 체크박스 전체선택,전체해제 기능_210307
    $("#allCheck").click(function(){
        var chk = $("#allCheck").prop("checked");
        if(chk) {
            $(".chBox").prop("checked", true);
        } else {
            $(".chBox").prop("checked", false);
        }
    });
    //by준영, 체크박스 선택한 값을 읽어서 삭제한는 ajax로직_210311
    function deleteChk(){
        var valueArr = new Array();
        var list =$("input[name='chBox']");
        for(var i=0; i< list.length; i++){
            if(list[i].checked){//선택되어 있으면 배열에 값을 저장
                valueArr.push(list[i].value);	
            }
        }
        if(valueArr.length == 0){
            alert("선택된 항목이 없습니다.");
        }else{
            var chk = confirm("정말 삭제하시겠습니까");
            for(var j=0; j<valueArr.length; j++) {
                $.ajax({
                    url:"${pageContext.request.contextPath }/v1/user/${sessionScope.id}/cart/"+valueArr[j],
                    type:'delete',
                    traditional :true,
                    data:{'valueArr' : valueArr},
                    success:function(){
                        if(chk && j == valueArr.length){
                            location.replace("${pageContext.request.contextPath }/user/${sessionScope.id}/cart");
                        }else{
                            return false;
                        }
                    }
                })
            }				
        }
    }
    ```
 
<br>

# 9. 서점 찾기
<table>
    <tr>
        <td align="center">
        서점 찾기
        </td>
    </tr>
    <tr>      
        <td>
            <img width="500" alt="image" src="https://user-images.githubusercontent.com/72749783/178116302-b6c18333-01ef-434a-8592-ab1a28dabf37.gif">
        </td>
    </tr>
</table>

## 9.1 서점 검색
  * 카카오 맵 API를 활용한 서점 검색 폼입니다.
     * Local 과 Keyword에 기반하여 서점을 검색할 수 있습니다. 
  * 지역별 서점 검색
    * 지역을 선택해서 서점을 찾을수 있습니다.
  * 브랜드별 서점 검색
    * 지정한 서점을 찾을수 있습니다.
