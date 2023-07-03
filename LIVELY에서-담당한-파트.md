```java
@Slf4j
@Controller
@RequestMapping("member")
public class MemberController {

	private final MemberService ms;

	@Autowired
	public MemberController(MemberService ms) {
		this.ms = ms;
	}

	// 회원가입 화면
	@GetMapping("join")
	public String join(LocationVo locationVo, Model model) {
        //회원가입 화면에 지역데이터 넣을때 파라미터로 "LocationVo locationVo" 넣기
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
	
	//회원탈퇴
	@PostMapping("quit")
	public String quit (HttpSession session) {
		MemberVo memberLog = (MemberVo) session.getAttribute("memberLog");
		ms.quit(memberLog);
		session.setAttribute("alertMsg", "회원탈퇴 되었습니다. 필요할 땐 언제든 다시 찾아주세요!");
		session.invalidate();
		return "redirect:/main";
	}
	
	// 로그인 화면
	@GetMapping("login")
	public String login() {
		return "member/login";
	}

	// 로그인 처리
	@PostMapping("login")
	public String login(MemberVo vo, HttpSession session) {

		MemberVo memberLog = ms.login(vo);

		if (memberLog == null) {
			session.setAttribute("alertMsg", "아이디 또는 비밀번호를 확인해주세요.");
			return "member/login";
		}
		session.setAttribute("memberLog", memberLog);
		return "redirect:/main";
	}

	// 로그아웃
	@RequestMapping("logout")
	public String logout(HttpSession session) {
		session.invalidate();
		return "redirect:/main";
	}

	// 비밀번호 까묵 - 회원조회 - 화면
	@GetMapping("forgot-password")
	public String forgotPassword() {
		return "member/forgot-password";
	}

	// 비밀번호 까묵 - 회원조회 - 처리
	@PostMapping("forgot-password")
	public String forgotPassword(MemberVo vo, HttpSession session) {

		MemberVo memberCheck = ms.forgotPassword(vo);

		if (memberCheck == null) {
			session.setAttribute("alertMsg", "일치하는 회원정보가 없습니다. 다시 시도해주세요.");
			return "member/forgot-password";
		}
		session.setAttribute("memberCheck", memberCheck);

		return "member/reset-password";
	}

	// 비밀번호 재설정 화면
	@GetMapping("reset-password")
	public String resetPassword() {
		return "member/reset-password";
	}

	// 비밀번호 재설정 처리
	@PostMapping("reset-password")
	public String resetPassword(MemberVo vo, HttpSession session) throws Exception {

		MemberVo memberCheck = (MemberVo) session.getAttribute("memberCheck");

		// 서비스
		MemberVo updatedMember = ms.resetPassword(memberCheck, vo);

		// 화면
		if (updatedMember == null) {
			session.setAttribute("alertMsg", "비밀번호 재설정 실패");
			return "member/reset-password";
		}
		session.setAttribute("alertMsg", "비밀번호 재설정 완료. \n 새 비밀번호로 로그인하세요.");
		return "redirect:/member/login";
	}

	// my-info 화면
	@GetMapping("my-info")
	public String myInfo(HttpSession session, Model model, LocationVo locationVo) {
		
	      List<LocationVo> locationList = ms.getLocationList(locationVo);
	      
	      model.addAttribute("locationList" , locationList);
		
		
		if (session.getAttribute("memberLog") == null) {
			session.setAttribute("alertMsg", "로그인이 필요합니다.");
			return "member/login";
		}
		return "member/my-info";
	}

	// 정보수정 처리
	@PostMapping("my-info")
	public String myInfo(Model model, MemberVo vo, HttpSession session, LocationVo locationVo) throws Exception {
		
		//지역
		List<LocationVo> locationList = ms.getLocationList(locationVo);
		model.addAttribute("locationList", locationList);
		
		// 서비스
		MemberVo updatedMember = ms.myInfo(vo);

		// 화면
		if (updatedMember == null) {
			session.setAttribute("alertMsg", "정보수정실패");
			return "member/my-info";
		}
		session.setAttribute("memberLog", updatedMember);
		session.setAttribute("alertMsg", "정보 수정 완료!");
		return "redirect:/member/my-info";
	}
```