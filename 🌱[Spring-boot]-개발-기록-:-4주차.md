# `Controller`와 `Service`에 대하여...
---
개발을 진행하던중, 아래와 같이 컨트롤러를 구현하게 되었다.
``` java
public class CommentController {
	private final CommentService commentService;
	private final ProductService productService;

	@GetMapping
	@Operation(description = "상품 목록에 대한 댓글 목록을 반환합니다.")
	public List<CommentResponseDto> getComments(@PathVariable Long productId) {
		productService.isProductExits(productId);
		List<CommentResponseDto> commentList = commentService.getComments(productId);
		return commentList;
	}

	@PostMapping
	@Operation(description = "작성한 댓글을 저장합니다.")
	@ResponseStatus(HttpStatus.CREATED)
	public CommentResponseDto createComments(
		@PathVariable Long productId,
		@RequestBody @Valid CommentRequestDto commentCreateRequestDto
	) {
		productService.isProductExits(productId);
		CommentResponseDto commentResponseDto = commentService.createComment(productId, commentCreateRequestDto);
		return commentResponseDto;
	}
...
```
`CommentController`에서 `ProductService`를 호출하여 `Controller`에서 해당 `Product`가 있는지 확인하는 방식이었다.   
하지만 `CommentController`가 `ProductService`를 호출하여 유효성 검사를 진행하는 방식이 매우 어색했다.  
그래서 윤주님과의 이야기 끝에 `CommentService`가 `ProductService'를 이용해 `비즈니스 로직`이 들어가있는 유효성 검사를 진행하도록 변경했다.

```java

        //ControllerService.java
        ...

	private void validateProductId(final Long productId) {
		boolean isValidProductId = productService.existsProductById(productId);
		if (!isValidProductId) {
			throw new ProductNotFoundException();
		}
	}

	private void validateSameProductId(final Comment comment, final Long productId) {
		final Long commentProductId = comment.getProduct().getProductId();
		if (!commentProductId.equals(productId)) {
			throw new CommentProductNotMatch();
		}
	}
}
```    

이렇게 변경하니 서비스간의 결합도가 높아지는 단점이 생기긴했지만, 이전 `Controller`에서 상품 존재 유무를 검사하는 것보단 로직이 일관성있고 깔끔하게 바뀐 것 같다.

---
# 테이블 관계 매핑에 관하여
테이블의 관계는 3가지로 나뉘게 되는데
1. One to One
2. One to Many
3. Many to One
4. Many to Many
으로 나뉘게 된다.

## One to One
일대일 관계 테이블을 나타나는 의미로 댓글과 댓글 알림 처럼 하나의 댓글이 하나의 댓글 알림을 가질 때 사용한다.

## One to Many
일대다 관계로 한명의 유저가 여러 댓글을 달 수 있는 것처럼 주로 `다` 테이블에 FK를 제공하는 테이블의 관계이다.  
실제 DB에서는 One 테이블이 Many 테이블을 가지고 있는 경우는 없지만 Spring에서는 양방향 관계를 설정할 때 사용된다.

## Many to One
다대일 관계로 여러 댓글을 한명의 유저가 달 수 있는 거처럼 `일`테이블의 PK를 FK를 가지고 있고 테이블이다.  
실제 DB에서도 FK를 가지고 있고 양방향관계 같은 경우 관계의 주인이 되어 자신이 가지고 있는 FK의 수정, 삭제, 읽기 등을 할 수 있다.
But `일`테이블은 `다`테이블을 읽기만 할 수 있음.

## Many to Many
해당 테이블은 개념상으로 존재하는 관계이다. 실제로 DB를 구축하거나 프로그램적으로 나타낼땐 중간 관계 테이블을 만들어 일대다 다대일 관계로 바꿔 사용함.
    
<br> 

> 양방향 관계란?

<br>

단방향관계는 FK를 가지고 있는 테이블이 부모테이블의 값을 읽고 처리가 가능함.   
하지만 부모테이블에서 자식테이블을 값을 가져오거나 읽을 경우도 분명히 존재한다.  
이런 경우 부모테이블이 자신의 PK를 가지고 있는 자식테이블의 값을 읽을 수 있도록 양방향 관계를 설정한다.  
양방향 관계 설정시 Spring의 혼동을 덜기 위해 관계의 주인을 설정하는데, 보통 FK값을 가지고 있는 자식테이블이 관계의 주인이 된다.

---
# 아픈 손가락... 유효성 검사 어노테이션...
`comment`를 구현하던중 `request body`에 들어오는 값으로 user_id와 content 이렇게 2개가 존재한다 가정하고 시작을 했다.  
`request body`로 들어오는 