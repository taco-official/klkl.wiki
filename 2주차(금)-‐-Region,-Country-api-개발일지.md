# 개요
Region과 Country API 개발 기록

# Region
```java
NORTHEAST_ASIA("동북아시아"),
SOUTHEAST_ASIA("동남아시아"),
ETC("기타"),
NONE("");
```
- 위와 같은 3개의 지역을 가집니다.
### Enum Converter
```java
@Converter(autoApply = true)
public class RegionTypeConverter implements AttributeConverter<RegionType, String> {

	@Override
	public String convertToDatabaseColumn(RegionType regionType) {
	
		if (regionType == null) {
			return null;
		}
		
		return regionType.getKoreanName();
	}

	@Override
	public RegionType convertToEntityAttribute(String dbData) {
	
		RegionType regionType = RegionType.getRegionByName(dbData);
		
		if (regionType.equals(RegionType.NONE)) {
			throw new IllegalArgumentException("Unknown value: " + dbData);
		}
		
		return regionType;
	}
}
```
- [AttributeConverter](https://docs.oracle.com/javaee%2F7%2Fapi%2F%2F/javax/persistence/AttributeConverter.html)의 역할:
	- 엔티티의 속성을 데이터베이스의 필드 타입으로 변환해준다.
	- 데이터베이스의 필드 속성을 엔티티의 속성 타입으로 변환해준다.
- `String convertToDatabaseColumn(RegionType regionType)`:
	- 엔티티 속성에 저장된 `RegionType`값을 데이터베이스에 저장할 `String`으로 변환하여 반환합니다.
- `RegionType convertToEntityAttribute(String dbData)`:
	- 데이터베이스에 저장된 `String`값을 엔티티 속성 `RegionType`값으로 변환하여 반환합니다.
	- `JDBC`드라이버에서 사용할 수 있도록 올바른 dbData타입을 지정하는 것은 작성자의 책임입니다.
- `@Converter`:
	- `autoApply` 속성을 `true`로 설정하면 해당 타입이 사용된 모든 엔티티 필드에 자동으로 적용됩니다.
### Region Entity
```java
@Getter
@Entity
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Region {

	@Id	
	@Column(name = "region_id")
	@GeneratedValue(strategy = GenerationType.AUTO)
	private Long regionId;
	
	@Column(name = "name", length = 20, nullable = false)	
	private RegionType name;
	
	@OneToMany(mappedBy = "region", fetch = FetchType.LAZY, orphanRemoval = true)
	private List<Country> countries = new ArrayList<>();
	
	private Region(RegionType region) {
		this.name = region;
	}
	
	public static Region of(RegionType regionType) {
		return new Region(regionType);
	}
}
```
- `@OneToMany`:
	- `1:N`관계를 정의하는데 사용됩니다.
	- 특정 `Region`이 가지고 있는 `Countries`를 조회하기 위해 추가하였습니다.
	- 실제 객체와 RDBMS의 동작에는 약간의 괴리감이 존재합니다.
		- 실제 DBMS에서는 `FK`를 통한 양방향 조회가 가능합니다. 이를 `Java`에서 가능하게 해주는 어노테이션을 사용합니다.
	- `mappedBy`:
		- 양방향 관계에 사용됩니다.
		- 관계의 주인을 지정합니다. 주인은 외래키를 관리하는 엔티티입니다. (Country의 region필드가 됩니다.)
	- `fetch`:
		-  연관된 엔티티를 로드하는 방식을 지정합니다.
		- Lazy: 지연로딩 (데이터가 실제로 필요할 때 로드합니다.)
	- `orphanRemoval`:
		- 부모 엔티티에서 제거된 자식 엔티티를 자동으로 삭제합니다.
### Region Service
```java
@Service
public interface RegionService {

	List<RegionSimpleResponseDto> getAllRegions();	
	  
	RegionSimpleResponseDto getRegionById(Long id);
	
	RegionSimpleResponseDto getRegionByName(String name);
	
	RegionResponseDto getRegionWithCountries(Long id);
}
```
- `getAllREgions()`:
	- 모든 지역데이터를 조회하여 리턴합니다.
- `getRegionById(Long id)`:
	- 특정 `id`값을 가진 지역 데이터를 조회하여 리턴합니다.
- `getRegionByName(String name)`
	- 특정 이름을 가진 지역 데이터를 조회하여 리턴합니다.
- `getRegionWithCountries(Long id)`
	- 특정 지역에 속한 국가 데이터를 조회하여 리턴합니다.
### Region Response DTO
```java
public record RegionResponseDto(

	Long regionId,
	String name,
	List<CountryWithOutRegionDto> countries
) {
	public static RegionResponseDto from(Region region) {
		
		return new RegionResponseDto(region.getRegionId(),	
		region.getName().getKoreanName(),
		region.getCountries().stream()
		.map(CountryWithOutRegionDto::from).toList());
}
```
- 지역이 가지고 있는 국가목록과 함께 리턴하는 dto입니다.
- 지연로딩설정으로 `region.getCountries().stream().map(CountryWithOutRegionDto::from).toList());` 해당 라인 실행시점에 실제 데이터베이스에 조회합니다.
### Region Controller
> 특별한 경우인 `/v1/regions/{id}/counttries`에 대해서만 살펴보겠습니다.
```java
@GetMapping("/{id}/countries")
public ResponseEntity<RegionResponseDto> getCountriesByRegion(@PathVariable Long id) {

	RegionResponseDto findRegion = regionService.getRegionWithCountries(id);

	return ResponseEntity.ok().body(findRegion);
}
```
- 특정 국가목록를 조회하는 요청이지만 Reiong 컨트롤러에 구현하였습니다.
- 이유는 다음과 같습니다.
	- `regions`로 시작하는 엔드포인트 명세
		- countries 컨트롤러에 구현시 엔드포인트 변경 혹은 엔드포인트 매핑의 어려움으로 성능 감소가 불가피했습니다.
	- 특정 `Region`이 가진 리소스에 대한 접근으로 판단.
	- `@OneToMany`를 통한 양방향관계 매핑으로 해결
# Country
```java
JAPAN("일본"),
CHINA("중국"),
TAIWAN("대만"),
THAILAND("태국"),
VIETNAM("베트남"),
PHILIPPINES("필리핀"),
SINGAPORE("싱가포르"),
INDONESIA("인도네시아"),
MALAYSIA("말레이시아"),
GUAM("괌"),
USA("미국"),
NONE("");
```
- 위와 같은 11개의 국가를 가집니다.

> `Country` API는 위에 설명된 부분과 동일한 부분이 있어 일부만 살펴보겠습니다.
### @PathVariable
```java
@Operation(summary = "국가 하나 조회", description = "countryId로 특정 국가를 조회합니다.")
@GetMapping("/{id}")
public ResponseEntity<CountryResponseDto> getCountryById(@PathVariable Long id) {

	CountryResponseDto findCountry = countryService.getCountryById(id);

	return ResponseEntity.ok().body(findCountry);
}
```
- `@PathVariable`:
	- Spring MVC와 Spring Boot에서 URL 경로의 일부를 메서드 파라미터로 바인딩하는 데 사용됩니다.
	- `@PathVariable` 어노테이션의 동작을 처리하는 주체 객체는 Spring MVC의 `HandlerMapping`과 `HandlerAdapter`입니다.
		- `HandlerMapping`:
		    - 요청 URL을 기반으로 적절한 컨트롤러 메서드를 찾습니다.
		    - URL 템플릿 변수와 메서드 파라미터를 매핑합니다.
		 - `HandlerAdapter`:
	        - 매핑된 메서드를 호출하고, 메서드 파라미터에 값을 주입합니다.
			- `@PathVariable` 어노테이션이 지정된 메서드 파라미터에 URI 템플릿 변수를 주입합니다.
		- `HandlerMethodArgumentResolver`:
		    - 메서드 파라미터에 값을 주입하는 구체적인 로직을 담당합니다.
		    - `@PathVariable`의 경우, `PathVariableMethodArgumentResolver`가 이를 처리합니다.