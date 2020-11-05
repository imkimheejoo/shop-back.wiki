## 문제 발생 상황

Index Page에서 상품정보를 최신등록순으로 조회하는 API(페이징 적용)를 구현해야 했다. 내보내야 할 데이터로는 대략 이렇다.

```json
{
	"content":[
			{
				"id":6,
				"title":"상품0",
				"price":10000,
				"options":["ivory","black"],
				"thumbnailUrl":"<https://cdn.vuetifyjs.com/images/cards/sunshine.jpg"
                        },
			{
				"id":9,
				"title":"상품1",
				"price":10000,
				"options":["ivory","black"],
				"thumbnailUrl":"https://cdn.vuetifyjs.com/images/cards/sunshine.jpg"
			}
			...
		],
	"pageable":{
			"sort":{
					...
					},
			"offset":0,
			"pageNumber":0,
			"pageSize":12,
			"paged":true,
			"unpaged":false
	},
	...}

```

현재 프로젝트에서 options 는 Product 엔티티에 컬렉션으로 묶여있는 ProductOption 엔티티의 옵션이름들인데 LAZY 로딩이었다! 

---
## 문제 발생

화면에 종속된 API니까 Repository에서 DTO로 조회해야겠다는 단순한 생각으로 출발하였다. 아무 생각없이 

```sql
select new pakage구조.DTO이름(p.id, p.title, p.price, p.options, p.imageUrl)...
```

이렇게 짓고 문제 발생..ㅎ

## 문제 원인1.

***JPA를 한동안 안쓰다 보니 난장판이다. `p.options` 를 쓰면 엔티티처럼 알아서 뚝딱뚝딱 List로 만들고 Product에 끼워넣겠지? 했던 안일한 생각..*** 

<br>

사실 엔티티,DTO로 조회할 때 디비단에서는 데이터가 조인된 상태(데이터 뻥튀기)에서 애플리케이션단에 전달되기 때문에 디비에서 봤을 땐 똑같아 보이지만 엔.티.티의 경우에만 알아서 리스트(Set 도 가능)로 뚝딱뚝딱 해주고 그걸 Product에 끼워준다.. (아 디티오도 해달라고요ㅜ 왜 DTO는 안해주지..?🤔) <br> 

***일단 Product들만 먼저 조회하고 따로 options 들을 조회해서 끼워넣어야겠다고 결론지음.***

<br>

## 해결 방법 1.

1. ProductInfoDto를 먼저 조회하고 *~~(ManyToOne 관계가 있으면 fetch join 했을텐데 없..)~~*
2. ProductInfoDto들의 id만 담은 List를 만들고 (stream 사용)
3. 이 리스트를 쿼리문의 in 절에 넣어서 상품옵션 이름들을 가져온 다음,
4. productId 를 기준으로 Grouping 해서 
5. productId에 해당하는 product에 options들을 넣으면 끝!

```java
// 쿼리 2번
public Page<ProductInfoDto> getRecentProductsV1(Pageable pageable) {
	// 1번째 쿼리        
	Page<ProductInfoDto> products = productRepository.findProductsInfo(pageable); // 1)
	getProductOptions(products);  

  return products;
}

private void getProductOptions(Page<ProductInfoDto> products) {
  List<ProductInfoDto> content = products.getContent();

  List<Long> productIds = content.stream()      // 2)
                .map(ProductInfoDto::getId)
                .collect(Collectors.toList());

        // 2번째 쿼리
  Map<Long, List<OptionNameDto>> options = productOptionRepository.findOptionNameInProducts(productIds).stream() // 3)
                .collect(Collectors.groupingBy(OptionNameDto::getProductId));  // 4)

 content.forEach(c -> c.setOptions(options.get(c.getId())));  // 5)
} 
```

## 해결 방법 2.

화면 UI용 데이터라는 생각에 사로잡혀서 무작정 DTO로 조회해야겠다는 생각만 함..! <br>

우선 엔티티로 조회하고 DTO로 변환해도 DTO로 응답하는 방법도 있는데..! 그래서 위에 코드를 엎고 새로 만들어보았다. <br>

**상품옵션이 없는 상품이 있을 수 있으니까 Inner Join인 Fetch Join 말고 left outer join인 `@EntityGraph` 를 써야겠다!** 라고 생각하고 구현할랬는데,,  머릿속에 스친 내 거친생각과 불안한 눈빛과 그걸지켜보는 나.  **페이징을 하면 다.망.함 ㅎㅎㅎㅎㅎㅎㅎㅎ**

## 문제 발생 2.

- 페이징을 하면 위의 코드가 망하는 이유
    - 위에도 말했지만 데이터가 뻥튀기 된 상태로 애플리케이션에 온다. 만약 내가 페이징처리로 한페이지에 5개의 데이터만 가져오려고 했는데 (ex. 상품1, 상품2, 상품3,상품4, 상품5)
    - 디비는 데이터 뻥튀기 된 상태에서 5개를 가져오게 됨 ( =  뻥튀기 된 결과에서 5개를 보내기 때문에 원래 원하던 데이터가 다 오지 못함)


<img src="https://user-images.githubusercontent.com/35550012/95991506-cf767780-0e67-11eb-9903-feac4f6482d6.png" width="700" height="150" />

## 해결방법 2-1.

***batch_fetch_size 사용***

***기존의 해결방법 1처럼 Product 엔티티를 먼저 조회하고 OneToMany로 묶여있는 엔티티(ProductOption)는 따로 조회해서 DTO로 변환함으로써 해결!*** 

@Batch 어노테이션을 OneToMany있는곳에 붙여도 가능! (지역적인 제한) 
<br>

***batch_fetch_size 사용 안하면?  ⇒ N+ 1***   
- Product 엔티티들만 조회하고 DTO로 변환할 때 ProductOption을 조회하면 각 Product마다 ProductOption을 찾는 쿼리가 발생하므로 조심해야한다!

```java
// 방법 2 엔티티로 조회하고 DTO로 변환 
    public Page<ProductInfoDto> getRecentProducts(Pageable pageable) {
        // 쿼리 1번
        Page<Product> products = productRepository.findProductsInfo2(pageable);   // 1) product들 먼저 조회

        // 쿼리 2번 (in 절)
        return products.map(ProductInfoDto::toDto);  
    }
```

```java
// OrderInfoDto.class
public static ProductInfoDto toDto(Product product) {
        List<String> options = product.getOptions() // 2번째 쿼리 2)getOptions()에서 OneToMany인 options in절로 조회
                .stream()
                .map(ProductOption::getOptionName)
                .collect(Collectors.toList());

        return new ProductInfoDto(product.getId(), product.getTitle(), product.getPrice().getMoney(), options, product.getImageUrl());
    }
```

application.properties에 `spring.jpa.properties.hibernate.default_batch_fetch_size=100`  추가

---
## 마무리 (느낀점?)

해결방법1(DTO로 조회)은 id List로 파싱? 하고 어려운 문법 grouping 까지 사용하기때문에 코드를 한눈에 파악하기 어렵고 쿼리를 만들 때 좀 힘들다. (pakage..) <br>

해결방법2-1(Entity로 조회후 DTO) 방법이 훨씬 깔끔하고 내눈엔 이해하기 더 쉽다. 그치만 방법1보다는 데이터를 많이 가져와서 조금 더 느릴 수 있으나 엔티티에 엄청 많은 컬럼이있는거 같지는 않아서 딱히 성능적인 면에서는 그게 그거가 아닐까라는 생각..? 그래서 해결방법 2-1 로 가는걸로 정함 👏👏👏👏