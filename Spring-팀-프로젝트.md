# 회원 관리 API

## 1. Controller

```
import ....

@RestController
@RequestMapping("/members")
@RequiredArgsConstructor
@CrossOrigin
public class MemberController {
    private final MemberService memberService;
    private final MemberMapper mapper;

    /**
     * 1. 회원가입
     */
    @PostMapping("/signup")
    public ResponseEntity createMember(@Valid @RequestBody MemberDto.Post requestBody){

        Member member = mapper.memberPostToMember(requestBody);
        Member createdMember = memberService.createMember(member);
        MemberDto.Response response = mapper.memberToMemberResponse(createdMember);

        return new ResponseEntity<>(new SingleResponseDto<>(response), HttpStatus.CREATED);
    }

    /**
     * 3. 회원 정보 수정
     */
    @PatchMapping("/edit")
    public ResponseEntity updateMember(@Valid @RequestBody MemberDto.Patch requestBody,
                                       @LoginAccountId Long memberId){

        requestBody.setMemberId(memberId);
        Member member = memberService.updateMember(mapper.memberPatchToMember(requestBody));
        MemberDto.Response response = mapper.memberToMemberResponse(member);

        return new ResponseEntity<>(new SingleResponseDto<>(response), HttpStatus.OK);
    }

    /**
     * 4. 회원 정보 조회
     */
    @GetMapping("/users/{memberId}")
    public ResponseEntity getMember(@PathVariable @Positive Long memberId){

        Member member = memberService.findMember(memberId);
        List<ReviewToMemberResponse> reviewResponse = memberService.getReviews(memberId);
        List<BookToMemberResponse> bookResponse = memberService.getBooks(memberId);
        MemberDto.MyPageResponse response = mapper.memberToReviewDtoResponse(member, bookResponse, reviewResponse);
        response.setReviewCount(reviewResponse.size());
        response.setBookCount(bookResponse.size());
        return new ResponseEntity(new SingleResponseDto<>(response), HttpStatus.OK);
    }

     /**
     * 전체 회원 조회
     */
    @GetMapping("/users")
    public ResponseEntity getMembers(@RequestParam(required = false, defaultValue = "1") int page,
                                     @RequestParam(required = false, defaultValue = "10") int size){

        Page<Member> pageMembers = memberService.findMembers(page - 1, size);
        List<Member> members = pageMembers.getContent();
        List<MemberDto.Response> response = mapper.membersToMemberResponse(members);

        return new ResponseEntity<>(new MultiResponseDto<>((response), pageMembers), HttpStatus.OK);
    }

    /**
     * 5. 회원 탈퇴
     */
    @DeleteMapping
    public ResponseEntity deleteMember(@LoginAccountId Long memberId){
        memberService.deleteMember(memberId);

        return new ResponseEntity(HttpStatus.NO_CONTENT);
    }
}
```

## 2. Service
```
import ...

@Service
@RequiredArgsConstructor
public class MemberService {
    private final PasswordEncoder passwordEncoder;
    private final CustomAuthorityUtils authorityUtils;
    private final MemberRepository memberRepository;
    private final ReviewRepository reviewRepository;
    private final BookRepository bookRepository;
    private final ReviewMapper reviewMapper;
    private final BookMapper bookMapper;


    public Member createMember(Member member){
        if (member.getPassword() == null) {
            Optional<Member> findMember = memberRepository.findByEmail(member.getEmail());
            if (findMember.isPresent()) return member;
        }
        else if (member.getPassword() != null) {
            verifyExistsEmail(member.getEmail());
            String encryptedPassword = passwordEncoder.encode(member.getPassword());
            member.setPassword(encryptedPassword);
        }
        List<String> roles = authorityUtils.createRoles(member.getEmail());
        member.setRoles(roles);

        return memberRepository.save(member);
    }

    public Member updateMember(Member member) {
        Member findMember = findVerifiedMember(member.getMemberId());

        Optional.ofNullable(member.getNickname())
                .ifPresent(nickname -> findMember.setNickname(nickname));
        Optional.ofNullable(member.getImg())
                .ifPresent(img -> findMember.setImg(img));
        Optional.ofNullable(member.getAbout())
                .ifPresent(about -> findMember.setAbout(about));

        return memberRepository.save(findMember);
    }

    public Member findMember(Long memberId) {
        return findVerifiedMember(memberId);
    }

    public Page<Member> findMembers(int page, int size) {
        return memberRepository.findAll(PageRequest.of(page, size,
                Sort.by("memberId").descending()));
    }

    public void deleteMember(Long memberId) {
        Member findMember = findMember(memberId);
        memberRepository.delete(findMember);
    }

    public void verifyExistsEmail(String email){
        Optional<Member> optionalMember = memberRepository.findByEmail(email);
        if (optionalMember.isPresent()) {
            throw new BusinessLogicException(ExceptionCode.MEMBER_EXISTS);
        }
    }

    public Member findVerifiedMember(Long memberId) {
        return memberRepository.findById(memberId).orElseThrow(() ->
                new BusinessLogicException(ExceptionCode.MEMBER_NOT_FOUND));
    }

    public List<ReviewToMemberResponse> getReviews(Long memberId) {
        List<ReviewToMemberResponse> reviewResponse =
                reviewRepository.findAllByMemberMemberIdOrderByReviewIdDesc(memberId).stream()
                .map(review -> reviewMapper.reviewToReviewMemberResponse(review))
                .collect(Collectors.toList());
        reviewResponse.stream()
                .forEach(reviewRes -> reviewRes.setMemberId(memberId));

        return reviewResponse;
    }

    public List<BookToMemberResponse> getBooks(Long memberId) {
        List<Long> bookIdList = reviewRepository.findAllReviewedBookIdByMemberId(memberId);
        List<Book> bookList = new ArrayList<>();
        for (int i = 0; i < bookIdList.size(); i++) {
            Long bookId = bookIdList.get(i);
            bookList.add(getBook(bookId).orElseThrow(() ->
                    new BusinessLogicException(ExceptionCode.BOOK_NOT_FOUND)));
        }
        List<BookToMemberResponse> bookResponse = bookList.stream()
                .map(book -> bookMapper.bookToMemberResponse(book))
                .collect(Collectors.toList());

        return bookResponse;
    }
    public Optional<Book> getBook(Long bookId) {
        return bookRepository.findByBookId(bookId);
    }
}
```

## 3. Repository(JPA 사용)
```
import ...

public interface MemberRepository extends JpaRepository<Member, Long> {
    Optional<Member> findByEmail(String email);

}
```

## 4. 회원 도메인
```
import ...

@Entity
@Getter
@Setter
@NoArgsConstructor
public class Member extends Auditable {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "MEMBER_ID")
    private Long memberId;

    @Column(name = "EMAIL", nullable = false, unique = true)
    private String email;

    @Column(name = "PASSWORD")
    private String password;

    @Column(name = "NICKNAME")
    private String nickname;

    @Column(name = "ABOUT")
    private String about;

    @Column(name = "MEMBER_IMG")
    private String img;

    @Column(name = "POINT")
    private int point;

    @ElementCollection(fetch = FetchType.EAGER)
    private List<String> roles = new ArrayList<>();

    @OneToMany(fetch = FetchType.LAZY, mappedBy = "member", cascade = CascadeType.REMOVE)
    private List<ReviewLike> likes = new ArrayList<>();

    public void mappingMemberLike(ReviewLike like) {
        this.likes.add(like);
    }

    @OneToMany(fetch = FetchType.LAZY, mappedBy = "member", cascade = CascadeType.REMOVE)
    private List<Review> reviews = new ArrayList<>();

    public Member(String email) {
        this.email = email;
    }

    public void updateMemberPoint(Review review){
        this.point += review.getPoint();
    }

    public void discountReviewPoint(Review review) {
        this.point -= review.getPoint();
    }
}
```

## 5. DTO(Data Transfer Object)
### 5-1. MemberDto
```
import ...

public class MemberDto {
    @Getter
    @AllArgsConstructor
    public static class Post {
        @Email
        @NotBlank
        private String email;

        @NotBlank(message = "비밀번호를 입력해 주세요.")
        private String password;

        @NotBlank
        private String nickname;
    }

    @Getter
    @Setter
    @AllArgsConstructor
    public static class Patch {
        private Long memberId;
        private String nickname;
        private String about;
        private String img;
        private int point;
    }

    @Getter
    @AllArgsConstructor
    public static class Response {
        private Long memberId;
        private String email;
        private String nickname;
        private String about;
        private int point;
        private String img;
        private LocalDateTime createdAt;
        private LocalDateTime modifiedAt;
    }

    @AllArgsConstructor
    @Getter
    @Setter
    public static class MyPageResponse {
        private Long memberId;
        private String email;
        private String nickname;
        private String about;
        private String img;
        private int bookCount;
        private List<BookToMemberResponse> bookList;
        private int reviewCount;
        private List<ReviewToMemberResponse> reviewList;
        private LocalDateTime createdAt;
        private LocalDateTime modifiedAt;
    }
}
```

### 5-2. MemberInfoResponseDto
```
import ...

@AllArgsConstructor
@Getter
public class MemberInfoResponseDto<T> {
    private T member;
    private List<T> reviewList;
    private PageInfo pageInfo;

    public MemberInfoResponseDto(T member, List<T> reviewList, Page page) {
        this.member = member;
        this.reviewList = reviewList;
        this.pageInfo = new PageInfo(page.getNumber() + 1,
                page.getSize(), page.getTotalElements(), page.getTotalPages());
    }
}
```

---

# 공통 처리 부분
