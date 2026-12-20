# Лаб 16 — Кино театрын тасалбарын үнийн логик

## Оюутны мэдээлэл

- Нэр: B.Anar
- Оюутны код: B170910823

## Хувилбарын мэдээлэл (`results/versions.txt`)

```text
JDK 17.0.21.0.2 (Microsoft OpenJDK 64-Bit Server VM)
Apache Maven 3.9.16
OS: Windows 11 amd64
```

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест · 2026 намар

Энэ репо нь `TicketPricing`-ийн Javadoc спецификацийг шалгах тестүүд, илэрсэн алдааны засвар, CI болон mutation-testing-ийн нотолгоог агуулна. Спецификацийн эх сурвалж нь `src/main/java/mn/edu/must/sqat/TicketPricing.java` файлын Javadoc.

## Тест дизайн

Бүх хүснэгтийг тест болон production код өөрчлөхөөс өмнө бөглөсөн: [`test-design.md`](test-design.md).

| Хэсэг | Хамарсан ангилал ба зааг |
|-------|--------------------------|
| EP: `basePrice(age)` | age < 0; 0-5; 6-17; 18-64; 65-120; age > 120 |
| EP: `finalPrice` | `weekend` худал/үнэн; `groupSize` < 1, 1-9, >= 10 |
| BVA: нас | -1/0, 5/6, 17/18, 64/65, 120/121 |
| BVA: бүлэг | 0/1 ба 9/10; weekend хоёр утга |
| Тестийн төлөвлөгөө | T1-T18: exception, ангиллын зааг, нэмэгдэл ба бүлгийн хөнгөлөлт |

Анхны найман JUnit тестийн аргыг хадгалж, долоо хоногийн эцсийн өдрийн сул чиглэлийн assertion-ийг яг үнийг шалгах assertion болгосон. Насны заагийн параметртэй тестүүд болон үнэ тооцооллын нэмэлт тестүүд оруулсан.

## Илэрсэн алдаа

Эхний улаан ажиллуулалт: 21 тестийн тохиолдлоос 5 нь унасан. Доорх кодын мөрүүд нь starter хэрэгжүүлэлтийн мөрүүдтэй таарна.

| Кодын мөр (starter) | Спецификаци | Илрүүлсэн тест | Хүлээгдсэн / бодит гаралт | Төрөл |
|---------------------|--------------|----------------|---------------------------|-------|
| 36: `age <= 6` | 0-5 нас үнэгүй; 6 наснаас хүүхдийн үнэ | `basePriceAtAgeBoundaries(6, 5000)` | `expected: <5000> but was: <0>` | Насны заагийн off-by-one |
| 42: `age > 65` | 65-120 нас ахмадын үнэ | `basePriceAtAgeBoundaries(65, 4000)` | `expected: <4000> but was: <10000>` | Насны заагийн off-by-one |
| 55: `price + price / 20` | Амралтын өдөр суурь үнэ дээр 20% нэмнэ | `weekendCostsMore()` | `expected: <12000> but was: <10500>`; хүүхдийн жишээ `expected: <6000> but was: <5250>` | Буруу хувийн нэмэгдэл (5%) |

Эдгээр нь гурван тусдаа үндсэн алдаа; бүлгийн амралтын өдрийн шалгалт мөн буруу нэмэгдлийн улмаас `expected: <10200> but was: <8925>` гэж унасан. Улаан гаралтын файл: [`results/mvn-test-red.txt`](results/mvn-test-red.txt). Засварын дараах ногоон гаралт: [`results/mvn-verify-fixed.txt`](results/mvn-verify-fixed.txt).

## Репо, CI ба PR

- Шаардлагатай нийтийн репо: [aruuneg/lab16-sqat](https://github.com/aruuneg/lab16-sqat).
- `main` хамгаалалт: pull request шаарддаг, 0 approval (solo), `build` status check шаарддаг, branch up-to-date байх, admin enforcement идэвхтэй, force push/deletion хориглосон.
- PR #1: [test design, улаан specification тестүүд, тус тусдаа production засварууд](https://github.com/aruuneg/lab16-sqat/pull/1). CI-ийн baseline ногоон → specification тест улаан → засварын дараа ногоон түүх хадгалагдсан. PR дээр review checklist ашигласан 2 self-review inline comment байна.
- `main` руу шууд push хийх оролдлого хамгаалалтаар буцсан; яг командын гаралт [`results/direct-push-rejected.txt`](results/direct-push-rejected.txt)-д байна.

## Mutation testing

Команд: `mvn -B test-compile org.pitest:pitest-maven:mutationCoverage`.

| Үе | Үүссэн mutant | Устгасан | Амьд үлдсэн | Хамрагдаагүй | Mutation score |
|----|---------------|----------|------------|--------------|----------------|
| Before | 31 | 31 | 0 | 0 | 100% |
| After | 31 | 31 | 0 | 0 | 100% |

PIT-ийн эхний үр дүн аль хэдийн 100% байсан тул устгах амьд mutant байгаагүй; иймд нэмэлт mutant-killing тест шаардлагагүй гэж 100%-ийн шаардлагын хувилбараар үзэв. `results/pit-start.txt` ба `results/pit-before.txt` нь PR #2 дээрх анхны ижил baseline run-ийн бүрэн гаралт; `results/pit-after.txt` нь дараах баталгаажуулалтын бүрэн гаралт юм. Дэлгэрэнгүй HTML тайлан нь `target/pit-reports/index.html`-д үүснэ (build artifact, репод оруулаагүй).

## Нотолгоо ба орчны хувилбар

| Файл | Агуулга |
|------|---------|
| `results/versions.txt` | JDK, Maven, OS хувилбар |
| `results/mvn-verify-start.txt` | Starter-ийн анхны `mvn -B verify` |
| `results/jacoco-start.csv` | Засварын дараах JaCoCo CSV: 18/18 мөр, 16/16 branch |
| `results/mvn-test-red.txt` | Спецификацийн тестийн улаан `mvn -B test` |
| `results/direct-push-rejected.txt` | Хамгаалалттай `main` руу шууд push хийсэн бодит оролдлого |
| `results/mvn-verify-fixed.txt` | Засварын дараах `mvn -B clean verify` |
| `results/pit-start.txt`, `results/pit-before.txt` | Эхний PIT run |
| `results/pit-after.txt` | Дараах PIT run |

## Дүгнэлт

Javadoc спецификацийг хэрэгжүүлэлтээс илүү эрхэм эх сурвалж гэж үзэж, хүлээгдэх утгуудыг түүнээс тооцсон. EP, BVA болон T1-T18 тестийн төлөвлөгөөг тест бичиж, production код өөрчлөхөөс өмнө `test-design.md`-д бүрэн бөглөсөн. Эхний найман starter тестийг хадгалж, зааг болон яг утга шалгах JUnit тестүүд нэмсэн. Улаан ажиллуулалт 21 тохиолдлоос 5-ыг унагаж, гурван үндсэн дефектийг бодит гаралтаар илрүүлсэн. Насны хоёр off-by-one болон амралтын өдрийн 20%-ийн буруу тооцоог production кодод тус тусад нь commit-оор зассан. PR #1 дээр baseline ногоон, спецификацийн тест улаан, засварын дараах build ногоон байдлыг GitHub Actions түүхээр хадгалсан. `main` нь PR болон `build` check-ээр хамгаалагдсан бөгөөд шууд push оролдлого буцсан. Засварын дараах JaCoCo нь 18/18 мөр, 16/16 branch-ийг хамруулсан. PIT-ийн эхний run 31 mutant-аас 31-ийг устгаж, 0 амьд үлдээснээр 100% score үзүүлсэн. Дараах PIT run ижил үр дүнг баталсан тул 100%-ийн хувилбарын үндэслэлээр нэмэлт тест шаардагдаагүй.

`results/versions.txt`-д JDK болон Maven-ийн яг хувилбарууд бий.
