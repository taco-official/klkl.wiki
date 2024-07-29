## `@NoArgsConstructor`에서 `PROTECTED`란?
Entity 구현에서 `@NoArgsConstructor(access = AccessLevel.PROTECTED)`라는 어노테이션을 사용했다.
```java
@Getter
@Entity
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Subcategory {
	@Id
	@Column(name = "subcategory_id")
	@GeneratedValue(strategy = GenerationType.AUTO)
	private Long id;

	@ManyToOne
	@JoinColumn(name = "category_id")
	private Category category;

	@Column(name = "name", nullable = false, unique = true, length = 20)
	private String name;

	private Subcategory(Category category, String name) {
		this.category = category;
		this.name = name;
	}

	public static Subcategory of(Category category, String name) {
		return new Subcategory(category, name);
	}
}
```
> 왜 생성자를 주입시켜줘야할까..? 그리고 왜 access 레벨을 protected로 한거지..?

### **답은 간단하다.**  
---
- 우린 JPA를 통해 데이터에 접근하기 때문이다.   
- JPA에서 우린 지연 로딩(이게 디폴트)를 이용해서 데이터에 접근히는데 이때 프록시 객체를 미리 생성하여 데이터에 접근한다.   
- 이때 프록시 객체를 만들기 위해 기본생성자가 필요하다.
- 허나 access 레벨을 public으로 하자니 JPA 이외의 곳에서 기본생성자로 Entity를 생성하게 되고
- private으로 하게되면 JPA에서 프록시 객체를 생성할 시 접근 권한 문제 때문에 잘 생성이 되지 않으므로 protected가 적합한것이다.    
 
> Setter를 두지 않은 것도 비슷한 이유로 Setter를 통해서 아무 곳에서나 Entity의 값을 바꾸면 안되기 때문     
---
## `@RequiredArgsConstructor`를 사용한 이유
Controller나 Service처럼 class내에 다른 객체를 가지고 있을 경우 의존성 주입을 위해 생성자 주입이나 필드 주입을 한다.
```java
@Slf4j
@Tag(name = "7. 서브카테고리", description = "서브카테고리 관련 API")
@RestController
@RequestMapping("/v1/categories/{id}/subcategories")
@RequiredArgsConstructor
public class SubcategoryController {
	private final SubcategoryService subcategoryService;

	@GetMapping
	public ResponseEntity<List<SubcategoryResponseDto>> getSubcategory(@PathVariable Long id) {
		List<SubcategoryResponseDto> subcategories = subcategoryService.getSubcategories(id);
		return ResponseEntity.ok(subcategories);
	}
}
```
위 코드에선 `@RequiredArgsConstructor`을 사용하여 생성자 주입을 시켜주었다.   
왜 `@AutoWired` 어노테이션을 사용해 필드 주입을 사용하지 않고 저걸 사용한 걸까?.   
- `@AutoWired`를 이용해 필드 주입을 할 경우 순환참조 오류가 발생할 수 있다.   
> 예시 코드
```java
@Service
public class AService {
	@Autowired
    private BService bService;
}

@Service
public class BService {
	@Autowired
    private AService aService;
} 
```
- `@Autowired`를 이용하여 필드 주입을 하면 final을 사용할 수 없어 객체의 불변성을 보장하기 어렵다.  
하지만 `@RequiredArgsConstructor`를 사용할 경우 final로 생성된 객체들의 생성자를 주입하기 때문에 객체의 불변성을 보장할 수 있다.
- 코드적으로도 필드 주입보단 클래스 위에 생성자 주입 어노테이션 하나만 붙어 있는게 보기 좋기도 하다.
---
## `Builder`대신 정적 팩토리 매서드를 쓴 이유
- `Builder`는 생성자에 인자를 넘겨줄 때 순서를 고려하지 않고 인자만 넣어주면 되어 실수를 줄일 수 있다.
- 하지만 우리는 생성자로 넘겨줘야할 값들이 많지도 않고, 정적 팩토리 매서드로 캐싱된 값을 빠르게 생성하기 위해 사용.
