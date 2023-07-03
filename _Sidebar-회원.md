- 프로젝트 이름
- (옵션)기간/인원수
- 서비스 설명 1-5줄
- 스크린 샷
- 기술 스택
- 서비스 기능 설명
- (담당 역할)
- (성과/결과)
- (배운 점, 아쉬웠던 점)

<details>
<summary>회원가입</summary>
<div markdown="1">
```java
	// 회원가입 화면
	@GetMapping("join")
	public String join(LocationVo locationVo, Model model) {
//		회원가입 화면에 지역데이터 넣을때 파라미터로 "LocationVo locationVo" 넣기
      List<LocationVo> locationList = ms.getLocationList(locationVo);
      
      model.addAttribute("locationList" , locationList);

		return "member/join";
		}

	// 회원가입 처리
	@PostMapping("join")
	public String join(MemberVo vo,Model model, HttpSession session, LocationVo locationVo) throws Exception {
		
		List<LocationVo> locationList = ms.getLocationList(locationVo);
		model.addAttribute("locationList", locationList);
		
		// 서비스
		int result = ms.join(vo);

		
		if (result != 1) {
			// 에러메세지 담아서 forwording 하기
			session.setAttribute("alertMsg", "회원가입 실패");
			return "member/join";
		}
		session.setAttribute("alertMsg", "회원가입완료! 로그인 해주세요 :)");
		return "redirect:/member/login";

	}// join

	// 아이디 중복확인
	@PostMapping("id-check") // url은 케밥케이스로
	@ResponseBody // 문자 그대로 반환되도록
	public String idCheck(String id) {

		int result = ms.checkId(id);

		if (result > 0) {
			return "isDup";
		} else {
			return "notDup";
		}
	}// idCheck
```
</div>
</details>