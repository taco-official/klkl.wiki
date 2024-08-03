# 개요
지역, 국가, 도시, 통화 API 개발 완료

> 주요 변경사항과 새로운 API에 대해서만 기술함
# City
```java
// 일본
OSAKA("오사카"),
KYOTO("교토"),
TOKYO("도쿄"),
FUKUOKA("후쿠오카"),
OKINAWA("오키나와"),
SAPPORO("삿포로"),
NAGOYA("나고야"),
// 중국
HONG_KONG("홍콩"),
SHANGHAI("상하이"),
BEIJING("베이징"),
// 대만
TAIPEI("타이베이"),
// 태국
BANGKOK("방콕"),
CHIANG_MAI("치앙마이"),
PHUKET("푸켓"),
// 베트남
DA_NANG("다낭"),
NHA_TRANG("나트랑"),
HO_CHI_MINH("호치민"),
HANOI("하노이"),
// 필리핀
CEBU("세부"),
BORACAY("보라카이"),
// 싱가포르
SINGAPORE("싱가포르"),
// 인도네시아
BALI("발리"),
// 말레이시아
KOTA_KINABALU("코타키나발루"),
KUALA_LUMPUR("쿠알라룸푸르"),
NONE("");
```
- 위와 같은 국가들을 가집니다.
### City Response DTO
```java
public record CityResponseDto(
	Long cityId,
	String name
) {
	public static CityResponseDto from(City city) {
		return new CityResponseDto(
			city.getCityId(),
			city.getName().getKoreanName()
		);
	}
}
```
- City의 id값, name을 리턴합니다.
### City Service
```java
@Service
public interface CityService {
	boolean existsCityById(final Long id);
}
```
- `boolean existsCityById(final Long id)`:
	- `City`의 존재여부를 확인하는 함수입니다.
> CityService의 해야할 비즈니스 로직이 아직 많이 없기 때문에 해당 함수만 존재합니다.

### City Controller
> `cities`엔드포인트에 대한 API 명세가 없기 때문에 구현하지 않았습니다.

# Currency
```java
JAPANESE_YEN("JPY"),
CHINESE_YUAN("CNY"),
NEW_TAIWAN_DOLLAR("TWD"),
THAI_BAHT("THB"),
VIETNAMESE_DONG("VND"),
PHILIPPINE_PESO("PHP"),
SINGAPORE_DOLLAR("SGD"),
INDONESIAN_RUPIAH("IDR"),
MALAYSIAN_RINGGIT("MYR"),
UNITED_STATES_DOLLAR("USD"),
NONE("");
```
- 위와 같은 10개의 통화를 가집니다.
### Currency Response DTO
```java
public record CurrencyResponseDto(
	Long currencyId,
	String code,
	String flag	
) {
	public static CurrencyResponseDto from(Currency currency) {
		return new CurrencyResponseDto(
			currency.getCurrencyId(),
			currency.getCode().getCodeName(),
			currency.getFlag()
		);
	}
}
```
- id, code(문자 3자리 코드), flag(통화 국기 이미지)를 리턴합니다.
### Currency Service
```java
@Service
public interface CurrencyService {
	List<CurrencyResponseDto> getAllCurrencies();
	CurrencyResponseDto getCurrencyById(final Long id);
	boolean exitsCurrencyById(final Long id);
}
```
- `List<CurrencyResponseDto> getAllCurrencies()`:
	- 모든 통화목록을 리턴합니다.
- `CurrencyResponseDto getCurrencyById(final Long id)`
	- 특정 id값을 가지는 통화 데이터를 리턴합니다.
- `boolean exitsCurrencyById(final Long id)`
	- 특정 id값을 가지는 통화의 존재여부를 리턴합니다.
### Currency Controller
```java
@Operation(summary = "모든 통화 조회", description = "모든 통화 목록을 조회합니다.")
@GetMapping
public ResponseEntity<List<CurrencyResponseDto>> getAllCurrencies() {
	final List<CurrencyResponseDto> currencyResponseDtos = currencyService.getAllCurrencies();
	return ResponseEntity.ok().body(currencyResponseDtos);
}
```
- `/v1/currencies`:
	- 모든 통화 목록을 조회하는 API요청을 처리합니다.
# Country
> 주요 변경사항만 기술합니다.

### Country Entity
```java
@ManyToOne
@JoinColumn(
name = "currency_id",
nullable = false
)
private Currency currency;

@OneToMany(
mappedBy = "country",
orphanRemoval = true
)
private List<City> cities;
```
- `currency`:
	- 통화 데이터를 FK로 가집니다.
- `cities`:
	- 양방향관계를 통해 도시목록을 가집니다.
### Country Service
```java
List<CityResponseDto> getCitiesByCountryId(final Long countryId);
```
- 특정 국가id를 가지는 도시목록을 리턴합니다.
```java
@Override
public List<CityResponseDto> getCitiesByCountryId(final Long countryId) throws CountryNotFoundException {
	final Country country = countryRepository.findById(countryId)
		.orElseThrow(CountryNotFoundException::new);

	return country.getCities().stream()
		.map(CityResponseDto::from)
		.toList();
}
```
- 국가 데이터를 조회해 해당 국가가 가지고 있는 도시목록을 반환합니다.
> 현재 국가를 통해 도시목록을 가져오는 로직
> -> 도시 repository를 만들어 도시테이블에 직접 조회하는 방식으로 변경하는 것이 성능개선에 유의미한지 점검 필요

### Country Controller
```java
@Operation(summary = "국가에 속한 모든 도시 조회", description = "countryId로 특정 국가에 속한 도시들을 조회합니다.")
@GetMapping("/{id}/cities")
public ResponseEntity<List<CityResponseDto>> getCitiesByCountryId(@PathVariable final Long id) {
	final List<CityResponseDto> findCountry = countryService.getCitiesByCountryId(id);
	return ResponseEntity.ok().body(findCountry);
}
```
- `/v1/countries/{id}/cities`엔드포인트 추가
### Country Response DTO
```java
public record CountryResponseDto(
Long countryId,
String name,
String flag,
String photo,
CurrencyResponseDto currency
) {
```
- `Currency`정보 추가
# Region
> 특별한 변경사항 없음
