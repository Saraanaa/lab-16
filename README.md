# Лаб 16 — TicketPricing тест ба засвар

**Оюутан:** Г. Саранчимэг
**Оюутны код:** B232274001

Орчны хувилбарууд (`results/versions.txt`-ээс):

```text
java version "22.0.2" 2024-07-16
Java(TM) SE Runtime Environment (build 22.0.2+9-70)
Java HotSpot(TM) 64-Bit Server VM (build 22.0.2+9-70, mixed mode, sharing)
Apache Maven 3.10.1
Maven home: C:\Users\lunay\.maven\maven-3.10.1
Java version: 22.0.2, vendor: Oracle Corporation, runtime: C:\Program Files\Java\jdk-22
Default locale: en_US, platform encoding: UTF-8, time zone: Asia/Ulaanbaatar
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
Java release target: 17
```

## Тест дизайн

Спецификацийн equivalence partitioning, boundary value analysis болон тестийн төлөвлөгөөг
[test-design.md](test-design.md)-д тест кодлохоос өмнө бөглөж, тусдаа эхний commit болгосон.

## Илрүүлсэн алдаа

| № | Кодын байрлал | Зөрүү | Илрүүлсэн тест / нотолгоо | Төрөл |
|---|---------------|-------|--------------------------|-------|
| 1 | `TicketPricing.java:36` (`age <= 6`) | Спецификацийн хүүхдийн нас 6-17; 6 насыг үнэгүй гэж тооцсон. Зөв нөхцөл `age <= 5`. | `basePriceAtBoundaries(6, 5000)`: expected 5000, was 0 (`results/mvn-test-red.txt`) | Заагийн off-by-one |
| 2 | `TicketPricing.java:42` (`age > 65`) | Ахмадын ангилал 65-аас эхлэх ёстой; 65 насыг том хүний үнээр бодсон. Зөв нөхцөл `age >= 65`. | `basePriceAtBoundaries(65, 4000)`: expected 4000, was 10000 (`results/mvn-test-red.txt`) | Заагийн off-by-one |
| 3 | `TicketPricing.java:55` (`price + price / 20`) | 20%-ийн оронд 5% нэмсэн. `price * 120 / 100` болгон зассан. | `weekendAddsExactlyTwentyPercent`: expected 12000, was 10500; мөн бүлгийн хосолсон шалгалт 10200-ийн оронд 8925 авсан (`results/mvn-test-red.txt`) | Тогтмол/тооцооллын алдаа |

Улаан үеийн гаралтанд 22 тестээс 4 failure гарсан; хоёр насны алдаа болон амралтын өдрийн нэг алдааг тусад нь зассан. Засварын commit бүр зөвхөн `src/main`-ийг өөрчилсөн. `results/mvn-verify-fixed.txt`-д засварын дараах шалгалт: 22 тест амжилттай, Checkstyle зөрчилгүй, JaCoCo coverage gate давсан.

## Хамралт ба PIT

| Үе | Мутант үүсгэсэн | Устгасан | Mutation score |
|----|-----------------|----------|----------------|
| Starter (аюулгүй 8 тест) | 31 | 23 | 74% (`results/pit-start.txt`) |
| Заагийн тестүүдтэй, засварын дараах эхний run | 31 | 31 | 100% (`results/pit-before.txt`) |
| Эцсийн run | 31 | 31 | 100% (`results/pit-after.txt`) |

Эхний нэмэлт заагийн тестүүд бүх мутантыг устгасан тул үлдсэн мутант байгаагүй; иймд нэмэлт тест нэмээгүй. Суурь ба эцсийн PIT run хоёулаа `test-compile`-тай ажилласан.

## Дүгнэлт

EP болон BVA-г кодоос өмнө хэрэглэснээр нас, бүлгийн хэмжээний ангилал, заагуудыг спецификациас системтэй гаргасан.

5/6 заагийн тест 6 насыг буруу үнэгүй болгож байсныг илрүүлсэн.

64/65 заагийн тест 65 насыг ахмадын оронд том хүний үнээр бодож байсныг барьсан.

Амралтын өдрийн яг утгын assert 20%-ийн оронд 5% нэмдэг тооцоог илрүүлж, бүлгийн тест дарааллыг давхар баталсан.

Starter-ын найман тест ангиудын дундах утгуудыг голчлон шалгаж, weekend-ийн чиглэлийг л баталдаг сул assert-тэй байсан тул эдгээр алдааг илрүүлээгүй.

Line coverage нь мөр ажилласныг хэмждэг бол mutation score нь жижиг өөрчлөлтийг тест илрүүлж чадаж байгаа эсэхийг хэмждэг.

Starter PIT 23/31 буюу 74% байсан бол заагийн тестүүдтэй run 31/31 буюу 100% болж, амьд мутант үлдээгүй.

Бодит ажилд ижил аргыг хэрэглэж, хүлээлтийг спецификациас гарган, улаан тестийн шалтгааныг тусгаарлаж, жижиг засваруудыг CI шалгалттай PR-аар оруулах нь зүйтэй.

## GitHub ажлын үлдэгдэл

Энэ ажил `Saraanaa/lab-16` дээрх `feature/spec-tests` branch-д commit хийгдэж push хийгдсэн. GitHub-ийн одоогийн төлөвт `main` хамгаалалтгүй бөгөөд энэ session GitHub-д нэвтрээгүй тул PR үүсгэх, branch protection тохируулах боломжгүй байв. Тиймээс direct-push rejection-ийн гаралт зохиомлоор үүсгээгүй; хамгаалалтгүй `main` руу шууд push туршаагүй. Шаардлагатай үлдсэн алхмууд: нэвтэрсэн GitHub хэрэглэгч PR-уудыг нээж/merge хийх, `main` branch protection болон `build` status check-ийг идэвхжүүлэх, review-ийн inline сэтгэгдлүүдийг бодитоор нэмэх.
