# مكتبة eventkit للغة APL

مكتبة eventkit للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `eventkit`.

## التثبيت

```
عمار مكتبة تحميل eventkit
```

أو من داخل مشروعك:

```apl
استورد eventkit
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `eventkit`، فلازم تكون متسطبة:

```
pip install eventkit
```

## الكلمات اللي بتضيفها

**251 عنصراً عربياً** (الدوال: 251، الثوابت: 0).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `يفينتكيت_وبس_إنشاء_انتظار` | `eventkit.ops.create.Wait` | دالة |
| `يفينتكيت_وبس_إنشاء_تسلسل` | `eventkit.ops.create.Sequence` | دالة |
| `يفينتكيت_وبس_إنشاء_تيمير` | `eventkit.ops.create.Timer` | دالة |
| `يفينتكيت_وبس_إنشاء_تيميرانج` | `eventkit.ops.create.Timerange` | دالة |
| `يفينتكيت_وبس_إنشاء_كرر` | `eventkit.ops.create.Repeat` | دالة |
| `يفينتكيت_وبس_إنشاء_ماربل` | `eventkit.ops.create.Marble` | دالة |
| `يفينتكيت_وبس_إنشاء_مدى` | `eventkit.ops.create.Range` | دالة |
| `يفينتكيت_وبس_إنشاء_يتيرات` | `eventkit.ops.create.Aiterate` | دالة |
| `يفينتكيت_وبس_اجريجات_أدنى` | `eventkit.ops.aggregate.Min` | دالة |
| `يفينتكيت_وبس_اجريجات_أقصى` | `eventkit.ops.aggregate.Max` | دالة |
| `يفينتكيت_وبس_اجريجات_أي` | `eventkit.ops.aggregate.Any` | دالة |
| `يفينتكيت_وبس_اجريجات_بيرويس` | `eventkit.ops.aggregate.Pairwise` | دالة |
| `يفينتكيت_وبس_اجريجات_بيرويس_عند_ساورك` | `eventkit.ops.aggregate.Pairwise.on_source` | دالة |
| `يفينتكيت_وبس_اجريجات_ديكوي` | `eventkit.ops.aggregate.Deque` | دالة |
| `يفينتكيت_وبس_اجريجات_ديكوي_عند_ساورك` | `eventkit.ops.aggregate.Deque.on_source` | دالة |
| `يفينتكيت_وبس_اجريجات_ريدوك` | `eventkit.ops.aggregate.Reduce` | دالة |
| `يفينتكيت_وبس_اجريجات_ريدوك_عند_ساورك` | `eventkit.ops.aggregate.Reduce.on_source` | دالة |
| `يفينتكيت_وبس_اجريجات_ضرب` | `eventkit.ops.aggregate.Product` | دالة |
| `يفينتكيت_وبس_اجريجات_عدد` | `eventkit.ops.aggregate.Count` | دالة |
| `يفينتكيت_وبس_اجريجات_قائمة` | `eventkit.ops.aggregate.List` | دالة |
| `يفينتكيت_وبس_اجريجات_قائمة_عند_ساورك` | `eventkit.ops.aggregate.List.on_source` | دالة |
| `يفينتكيت_وبس_اجريجات_قائمة_عند_ساورك_دون` | `eventkit.ops.aggregate.List.on_source_done` | دالة |
| `يفينتكيت_وبس_اجريجات_كل` | `eventkit.ops.aggregate.All` | دالة |
| `يفينتكيت_وبس_اجريجات_متوسط` | `eventkit.ops.aggregate.Mean` | دالة |
| `يفينتكيت_وبس_اجريجات_متوسط_عند_ساورك` | `eventkit.ops.aggregate.Mean.on_source` | دالة |
| `يفينتكيت_وبس_اجريجات_مجموع` | `eventkit.ops.aggregate.Sum` | دالة |
| `يفينتكيت_وبس_اجريجات_يما` | `eventkit.ops.aggregate.Ema` | دالة |
| `يفينتكيت_وبس_اجريجات_يما_عند_ساورك` | `eventkit.ops.aggregate.Ema.on_source` | دالة |
| `يفينتكيت_وبس_اري_اري` | `eventkit.ops.array.Array` | دالة |
| `يفينتكيت_وبس_اري_اري_أدنى` | `eventkit.ops.array.Array.min` | دالة |
| `يفينتكيت_وبس_اري_اري_أدنى_2` | `eventkit.ops.array.ArrayMin` | دالة |
| `يفينتكيت_وبس_اري_اري_أدنى_عند_ساورك` | `eventkit.ops.array.ArrayMin.on_source` | دالة |
| `يفينتكيت_وبس_اري_اري_أقصى` | `eventkit.ops.array.Array.max` | دالة |
| `يفينتكيت_وبس_اري_اري_أقصى_2` | `eventkit.ops.array.ArrayMax` | دالة |
| `يفينتكيت_وبس_اري_اري_أقصى_عند_ساورك` | `eventkit.ops.array.ArrayMax.on_source` | دالة |
| `يفينتكيت_وبس_اري_اري_أي` | `eventkit.ops.array.Array.any` | دالة |
| `يفينتكيت_وبس_اري_اري_أي_2` | `eventkit.ops.array.ArrayAny` | دالة |
| `يفينتكيت_وبس_اري_اري_أي_عند_ساورك` | `eventkit.ops.array.ArrayAny.on_source` | دالة |
| `يفينتكيت_وبس_اري_اري_برود` | `eventkit.ops.array.Array.prod` | دالة |
| `يفينتكيت_وبس_اري_اري_برود_2` | `eventkit.ops.array.ArrayProd` | دالة |
| `يفينتكيت_وبس_اري_اري_برود_عند_ساورك` | `eventkit.ops.array.ArrayProd.on_source` | دالة |
| `يفينتكيت_وبس_اري_اري_ستد` | `eventkit.ops.array.Array.std` | دالة |
| `يفينتكيت_وبس_اري_اري_ستد_2` | `eventkit.ops.array.ArrayStd` | دالة |
| `يفينتكيت_وبس_اري_اري_ستد_عند_ساورك` | `eventkit.ops.array.ArrayStd.on_source` | دالة |
| `يفينتكيت_وبس_اري_اري_عند_ساورك` | `eventkit.ops.array.Array.on_source` | دالة |
| `يفينتكيت_وبس_اري_اري_كل` | `eventkit.ops.array.Array.all` | دالة |
| `يفينتكيت_وبس_اري_اري_كل_2` | `eventkit.ops.array.ArrayAll` | دالة |
| `يفينتكيت_وبس_اري_اري_كل_عند_ساورك` | `eventkit.ops.array.ArrayAll.on_source` | دالة |
| `يفينتكيت_وبس_اري_اري_متوسط` | `eventkit.ops.array.Array.mean` | دالة |
| `يفينتكيت_وبس_اري_اري_متوسط_2` | `eventkit.ops.array.ArrayMean` | دالة |
| `يفينتكيت_وبس_اري_اري_متوسط_عند_ساورك` | `eventkit.ops.array.ArrayMean.on_source` | دالة |
| `يفينتكيت_وبس_اري_اري_مجموع` | `eventkit.ops.array.Array.sum` | دالة |
| `يفينتكيت_وبس_اري_اري_مجموع_2` | `eventkit.ops.array.ArraySum` | دالة |
| `يفينتكيت_وبس_اري_اري_مجموع_عند_ساورك` | `eventkit.ops.array.ArraySum.on_source` | دالة |
| `يفينتكيت_وبس_ترانسفورم_انسخ` | `eventkit.ops.transform.Copy` | دالة |
| `يفينتكيت_وبس_ترانسفورم_انسخ_عند_ساورك` | `eventkit.ops.transform.Copy.on_source` | دالة |
| `يفينتكيت_وبس_ترانسفورم_بارتيال` | `eventkit.ops.transform.Partial` | دالة |
| `يفينتكيت_وبس_ترانسفورم_بارتيال_عند_ساورك` | `eventkit.ops.transform.Partial.on_source` | دالة |
| `يفينتكيت_وبس_ترانسفورم_بارتيال_يمين` | `eventkit.ops.transform.PartialRight` | دالة |
| `يفينتكيت_وبس_ترانسفورم_بارتيال_يمين_عند_ساورك` | `eventkit.ops.transform.PartialRight.on_source` | دالة |
| `يفينتكيت_وبس_ترانسفورم_باك` | `eventkit.ops.transform.Pack` | دالة |
| `يفينتكيت_وبس_ترانسفورم_باك_عند_ساورك` | `eventkit.ops.transform.Pack.on_source` | دالة |
| `يفينتكيت_وبس_ترانسفورم_بريفياوس` | `eventkit.ops.transform.Previous` | دالة |
| `يفينتكيت_وبس_ترانسفورم_بريفياوس_عند_ساورك` | `eventkit.ops.transform.Previous.on_source` | دالة |
| `يفينتكيت_وبس_ترانسفورم_بلوك` | `eventkit.ops.transform.Pluck` | دالة |
| `يفينتكيت_وبس_ترانسفورم_بلوك_عند_ساورك` | `eventkit.ops.transform.Pluck.on_source` | دالة |
| `يفينتكيت_وبس_ترانسفورم_تشينماب` | `eventkit.ops.transform.Chainmap` | دالة |
| `يفينتكيت_وبس_ترانسفورم_تيميستامب` | `eventkit.ops.transform.Timestamp` | دالة |
| `يفينتكيت_وبس_ترانسفورم_تيميستامب_عند_ساورك` | `eventkit.ops.transform.Timestamp.on_source` | دالة |
| `يفينتكيت_وبس_ترانسفورم_ديبكوبي` | `eventkit.ops.transform.Deepcopy` | دالة |
| `يفينتكيت_وبس_ترانسفورم_ديبكوبي_عند_ساورك` | `eventkit.ops.transform.Deepcopy.on_source` | دالة |
| `يفينتكيت_وبس_ترانسفورم_ستار` | `eventkit.ops.transform.Star` | دالة |
| `يفينتكيت_وبس_ترانسفورم_ستار_عند_ساورك` | `eventkit.ops.transform.Star.on_source` | دالة |
| `يفينتكيت_وبس_ترانسفورم_سويتشماب` | `eventkit.ops.transform.Switchmap` | دالة |
| `يفينتكيت_وبس_ترانسفورم_طبّق` | `eventkit.ops.transform.Map` | دالة |
| `يفينتكيت_وبس_ترانسفورم_طبّق_عند_ساورك` | `eventkit.ops.transform.Map.on_source` | دالة |
| `يفينتكيت_وبس_ترانسفورم_طبّق_عند_ساورك_دون` | `eventkit.ops.transform.Map.on_source_done` | دالة |
| `يفينتكيت_وبس_ترانسفورم_كرر` | `eventkit.ops.transform.Iterate` | دالة |
| `يفينتكيت_وبس_ترانسفورم_كرر_عند_ساورك` | `eventkit.ops.transform.Iterate.on_source` | دالة |
| `يفينتكيت_وبس_ترانسفورم_كونستانت` | `eventkit.ops.transform.Constant` | دالة |
| `يفينتكيت_وبس_ترانسفورم_كونستانت_عند_ساورك` | `eventkit.ops.transform.Constant.on_source` | دالة |
| `يفينتكيت_وبس_ترانسفورم_كونكاتماب` | `eventkit.ops.transform.Concatmap` | دالة |
| `يفينتكيت_وبس_ترانسفورم_مقطع` | `eventkit.ops.transform.Chunk` | دالة |
| `يفينتكيت_وبس_ترانسفورم_مقطع_عند_ساورك` | `eventkit.ops.transform.Chunk.on_source` | دالة |
| `يفينتكيت_وبس_ترانسفورم_مقطع_عند_ساورك_دون` | `eventkit.ops.transform.Chunk.on_source_done` | دالة |
| `يفينتكيت_وبس_ترانسفورم_مقطع_ويث` | `eventkit.ops.transform.ChunkWith` | دالة |
| `يفينتكيت_وبس_ترانسفورم_مقطع_ويث_عند_ساورك` | `eventkit.ops.transform.ChunkWith.on_source` | دالة |
| `يفينتكيت_وبس_ترانسفورم_مقطع_ويث_عند_ساورك_دون` | `eventkit.ops.transform.ChunkWith.on_source_done` | دالة |
| `يفينتكيت_وبس_ترانسفورم_ميرجيماب` | `eventkit.ops.transform.Mergemap` | دالة |
| `يفينتكيت_وبس_ترانسفورم_يماب` | `eventkit.ops.transform.Emap` | دالة |
| `يفينتكيت_وبس_ترانسفورم_يماب_عند_ساورك` | `eventkit.ops.transform.Emap.on_source` | دالة |
| `يفينتكيت_وبس_ترانسفورم_يماب_عند_ساورك_دون` | `eventkit.ops.transform.Emap.on_source_done` | دالة |
| `يفينتكيت_وبس_ترانسفورم_ينوميرات` | `eventkit.ops.transform.Enumerate` | دالة |
| `يفينتكيت_وبس_ترانسفورم_ينوميرات_عند_ساورك` | `eventkit.ops.transform.Enumerate.on_source` | دالة |
| `يفينتكيت_وبس_تيمينج_تأخير` | `eventkit.ops.timing.Delay` | دالة |
| `يفينتكيت_وبس_تيمينج_تأخير_عند_ساورك` | `eventkit.ops.timing.Delay.on_source` | دالة |
| `يفينتكيت_وبس_تيمينج_تأخير_عند_ساورك_خطأ` | `eventkit.ops.timing.Delay.on_source_error` | دالة |
| `يفينتكيت_وبس_تيمينج_تأخير_عند_ساورك_دون` | `eventkit.ops.timing.Delay.on_source_done` | دالة |
| `يفينتكيت_وبس_تيمينج_ثروتل` | `eventkit.ops.timing.Throttle` | دالة |
| `يفينتكيت_وبس_تيمينج_ثروتل_ضبط_حد` | `eventkit.ops.timing.Throttle.set_limit` | دالة |
| `يفينتكيت_وبس_تيمينج_ثروتل_عند_ساورك` | `eventkit.ops.timing.Throttle.on_source` | دالة |
| `يفينتكيت_وبس_تيمينج_ثروتل_عند_ساورك_دون` | `eventkit.ops.timing.Throttle.on_source_done` | دالة |
| `يفينتكيت_وبس_تيمينج_ديباونك` | `eventkit.ops.timing.Debounce` | دالة |
| `يفينتكيت_وبس_تيمينج_ديباونك_عند_ساورك` | `eventkit.ops.timing.Debounce.on_source` | دالة |
| `يفينتكيت_وبس_تيمينج_ديباونك_عند_ساورك_دون` | `eventkit.ops.timing.Debounce.on_source_done` | دالة |
| `يفينتكيت_وبس_تيمينج_عينة` | `eventkit.ops.timing.Sample` | دالة |
| `يفينتكيت_وبس_تيمينج_عينة_عند_ساورك` | `eventkit.ops.timing.Sample.on_source` | دالة |
| `يفينتكيت_وبس_تيمينج_عينة_عند_ساورك_دون` | `eventkit.ops.timing.Sample.on_source_done` | دالة |
| `يفينتكيت_وبس_تيمينج_مهلة` | `eventkit.ops.timing.Timeout` | دالة |
| `يفينتكيت_وبس_تيمينج_مهلة_عند_ساورك` | `eventkit.ops.timing.Timeout.on_source` | دالة |
| `يفينتكيت_وبس_تيمينج_مهلة_عند_ساورك_دون` | `eventkit.ops.timing.Timeout.on_source_done` | دالة |
| `يفينتكيت_وبس_سيليكت_آخر` | `eventkit.ops.select.Last` | دالة |
| `يفينتكيت_وبس_سيليكت_آخر_عند_ساورك` | `eventkit.ops.select.Last.on_source` | دالة |
| `يفينتكيت_وبس_سيليكت_آخر_عند_ساورك_دون` | `eventkit.ops.select.Last.on_source_done` | دالة |
| `يفينتكيت_وبس_سيليكت_أسقط_طالما` | `eventkit.ops.select.DropWhile` | دالة |
| `يفينتكيت_وبس_سيليكت_أسقط_طالما_عند_ساورك` | `eventkit.ops.select.DropWhile.on_source` | دالة |
| `يفينتكيت_وبس_سيليكت_تشانجيس` | `eventkit.ops.select.Changes` | دالة |
| `يفينتكيت_وبس_سيليكت_تشانجيس_عند_ساورك` | `eventkit.ops.select.Changes.on_source` | دالة |
| `يفينتكيت_وبس_سيليكت_خذ` | `eventkit.ops.select.Take` | دالة |
| `يفينتكيت_وبس_سيليكت_خذ_طالما` | `eventkit.ops.select.TakeWhile` | دالة |
| `يفينتكيت_وبس_سيليكت_خذ_طالما_عند_ساورك` | `eventkit.ops.select.TakeWhile.on_source` | دالة |
| `يفينتكيت_وبس_سيليكت_خذ_عند_ساورك` | `eventkit.ops.select.Take.on_source` | دالة |
| `يفينتكيت_وبس_سيليكت_خذ_ونتيل` | `eventkit.ops.select.TakeUntil` | دالة |
| `يفينتكيت_وبس_سيليكت_خذ_ونتيل_عند_ساورك_دون` | `eventkit.ops.select.TakeUntil.on_source_done` | دالة |
| `يفينتكيت_وبس_سيليكت_سكيب` | `eventkit.ops.select.Skip` | دالة |
| `يفينتكيت_وبس_سيليكت_سكيب_عند_ساورك` | `eventkit.ops.select.Skip.on_source` | دالة |
| `يفينتكيت_وبس_سيليكت_صفّي` | `eventkit.ops.select.Filter` | دالة |
| `يفينتكيت_وبس_سيليكت_صفّي_عند_ساورك` | `eventkit.ops.select.Filter.on_source` | دالة |
| `يفينتكيت_وبس_سيليكت_فريد` | `eventkit.ops.select.Unique` | دالة |
| `يفينتكيت_وبس_سيليكت_فريد_عند_ساورك` | `eventkit.ops.select.Unique.on_source` | دالة |
| `يفينتكيت_وبس_كومبين_ادابل_اربط_وب` | `eventkit.ops.combine.AddableJoinOp` | دالة |
| `يفينتكيت_وبس_كومبين_ادابل_اربط_وب_أضف_ساورك` | `eventkit.ops.combine.AddableJoinOp.add_source` | دالة |
| `يفينتكيت_وبس_كومبين_ادابل_اربط_وب_ضبط_بارينت` | `eventkit.ops.combine.AddableJoinOp.set_parent` | دالة |
| `يفينتكيت_وبس_كومبين_ادابل_اربط_وب_عند_ساورك_دون` | `eventkit.ops.combine.AddableJoinOp.on_source_done` | دالة |
| `يفينتكيت_وبس_كومبين_اربط_وب` | `eventkit.ops.combine.JoinOp` | دالة |
| `يفينتكيت_وبس_كومبين_اضمم` | `eventkit.ops.combine.Zip` | دالة |
| `يفينتكيت_وبس_كومبين_اضمم_عند_ساورك_دون` | `eventkit.ops.combine.Zip.on_source_done` | دالة |
| `يفينتكيت_وبس_كومبين_زيبلاتيست` | `eventkit.ops.combine.Ziplatest` | دالة |
| `يفينتكيت_وبس_كومبين_زيبلاتيست_عند_ساورك_دون` | `eventkit.ops.combine.Ziplatest.on_source_done` | دالة |
| `يفينتكيت_وبس_كومبين_سلسلة` | `eventkit.ops.combine.Chain` | دالة |
| `يفينتكيت_وبس_كومبين_سلسلة_أضف_ساورك` | `eventkit.ops.combine.Chain.add_source` | دالة |
| `يفينتكيت_وبس_كومبين_سلسلة_عند_ساورك_دون` | `eventkit.ops.combine.Chain.on_source_done` | دالة |
| `يفينتكيت_وبس_كومبين_سويتش` | `eventkit.ops.combine.Switch` | دالة |
| `يفينتكيت_وبس_كومبين_سويتش_أضف_ساورك` | `eventkit.ops.combine.Switch.add_source` | دالة |
| `يفينتكيت_وبس_كومبين_سويتش_عند_ساورك_دون` | `eventkit.ops.combine.Switch.on_source_done` | دالة |
| `يفينتكيت_وبس_كومبين_سويتش_عند_ساورك_س` | `eventkit.ops.combine.Switch.on_source_s` | دالة |
| `يفينتكيت_وبس_كومبين_فورك` | `eventkit.ops.combine.Fork` | دالة |
| `يفينتكيت_وبس_كومبين_فورك_اربط` | `eventkit.ops.combine.Fork.join` | دالة |
| `يفينتكيت_وبس_كومبين_فورك_اضمم` | `eventkit.ops.combine.Fork.zip` | دالة |
| `يفينتكيت_وبس_كومبين_فورك_زيبلاتيست` | `eventkit.ops.combine.Fork.ziplatest` | دالة |
| `يفينتكيت_وبس_كومبين_فورك_سلسلة` | `eventkit.ops.combine.Fork.chain` | دالة |
| `يفينتكيت_وبس_كومبين_فورك_سويتش` | `eventkit.ops.combine.Fork.switch` | دالة |
| `يفينتكيت_وبس_كومبين_فورك_كونكات` | `eventkit.ops.combine.Fork.concat` | دالة |
| `يفينتكيت_وبس_كومبين_فورك_ميرج` | `eventkit.ops.combine.Fork.merge` | دالة |
| `يفينتكيت_وبس_كومبين_كونكات` | `eventkit.ops.combine.Concat` | دالة |
| `يفينتكيت_وبس_كومبين_كونكات_أضف_ساورك` | `eventkit.ops.combine.Concat.add_source` | دالة |
| `يفينتكيت_وبس_كومبين_كونكات_عند_ساورك_دون` | `eventkit.ops.combine.Concat.on_source_done` | دالة |
| `يفينتكيت_وبس_كومبين_ميرج` | `eventkit.ops.combine.Merge` | دالة |
| `يفينتكيت_وبس_كومبين_ميرج_أضف_ساورك` | `eventkit.ops.combine.Merge.add_source` | دالة |
| `يفينتكيت_وبس_ميسك_نهاية_عند_خطأ` | `eventkit.ops.misc.EndOnError` | دالة |
| `يفينتكيت_وبس_ميسك_نهاية_عند_خطأ_عند_ساورك_خطأ` | `eventkit.ops.misc.EndOnError.on_source_error` | دالة |
| `يفينتكيت_وبس_ميسك_يرورس` | `eventkit.ops.misc.Errors` | دالة |
| `يفينتكيت_وبس_وب_وب` | `eventkit.ops.op.Op` | دالة |
| `يفينتكيت_وبس_وب_وب_ضبط_ساورك` | `eventkit.ops.op.Op.set_source` | دالة |
| `يفينتكيت_وبس_وب_وب_عند_ساورك` | `eventkit.ops.op.Op.on_source` | دالة |
| `يفينتكيت_وبس_وب_وب_عند_ساورك_خطأ` | `eventkit.ops.op.Op.on_source_error` | دالة |
| `يفينتكيت_وبس_وب_وب_عند_ساورك_دون` | `eventkit.ops.op.Op.on_source_done` | دالة |
| `يفينتكيت_وتيل_تيميرانج` | `eventkit.util.timerange` | دالة |
| `يفينتكيت_وتيل_جلب_يفينت_لوب` | `eventkit.util.get_event_loop` | دالة |
| `يفينتكيت_يفينت_يفينت` | `eventkit.event.Event` | دالة |
| `يفينتكيت_يفينت_يفينت_آخر` | `eventkit.event.Event.last` | دالة |
| `يفينتكيت_يفينت_يفينت_أدنى` | `eventkit.event.Event.min` | دالة |
| `يفينتكيت_يفينت_يفينت_أسقط_طالما` | `eventkit.event.Event.dropwhile` | دالة |
| `يفينتكيت_يفينت_يفينت_أقصى` | `eventkit.event.Event.max` | دالة |
| `يفينتكيت_يفينت_يفينت_أي` | `eventkit.event.Event.any` | دالة |
| `يفينتكيت_يفينت_يفينت_إنشاء` | `eventkit.event.Event.create` | دالة |
| `يفينتكيت_يفينت_يفينت_اري` | `eventkit.event.Event.array` | دالة |
| `يفينتكيت_يفينت_يفينت_اسم` | `eventkit.event.Event.name` | دالة |
| `يفينتكيت_يفينت_يفينت_اضمم` | `eventkit.event.Event.zip` | دالة |
| `يفينتكيت_يفينت_يفينت_امسح` | `eventkit.event.Event.clear` | دالة |
| `يفينتكيت_يفينت_يفينت_انتظار` | `eventkit.event.Event.wait` | دالة |
| `يفينتكيت_يفينت_يفينت_انسخ` | `eventkit.event.Event.copy` | دالة |
| `يفينتكيت_يفينت_يفينت_بارتيال` | `eventkit.event.Event.partial` | دالة |
| `يفينتكيت_يفينت_يفينت_بارتيال_يمين` | `eventkit.event.Event.partial_right` | دالة |
| `يفينتكيت_يفينت_يفينت_باك` | `eventkit.event.Event.pack` | دالة |
| `يفينتكيت_يفينت_يفينت_بريفياوس` | `eventkit.event.Event.previous` | دالة |
| `يفينتكيت_يفينت_يفينت_بلوك` | `eventkit.event.Event.pluck` | دالة |
| `يفينتكيت_يفينت_يفينت_بيب` | `eventkit.event.Event.pipe` | دالة |
| `يفينتكيت_يفينت_يفينت_بيرويس` | `eventkit.event.Event.pairwise` | دالة |
| `يفينتكيت_يفينت_يفينت_تأخير` | `eventkit.event.Event.delay` | دالة |
| `يفينتكيت_يفينت_يفينت_تاكيونتيل` | `eventkit.event.Event.takeuntil` | دالة |
| `يفينتكيت_يفينت_يفينت_تسلسل` | `eventkit.event.Event.sequence` | دالة |
| `يفينتكيت_يفينت_يفينت_تشانجيس` | `eventkit.event.Event.changes` | دالة |
| `يفينتكيت_يفينت_يفينت_تشونكويث` | `eventkit.event.Event.chunkwith` | دالة |
| `يفينتكيت_يفينت_يفينت_تشينماب` | `eventkit.event.Event.chainmap` | دالة |
| `يفينتكيت_يفينت_يفينت_تيمير` | `eventkit.event.Event.timer` | دالة |
| `يفينتكيت_يفينت_يفينت_تيميرانج` | `eventkit.event.Event.timerange` | دالة |
| `يفينتكيت_يفينت_يفينت_تيميستامب` | `eventkit.event.Event.timestamp` | دالة |
| `يفينتكيت_يفينت_يفينت_ثروتل` | `eventkit.event.Event.throttle` | دالة |
| `يفينتكيت_يفينت_يفينت_خذ` | `eventkit.event.Event.take` | دالة |
| `يفينتكيت_يفينت_يفينت_خذ_طالما` | `eventkit.event.Event.takewhile` | دالة |
| `يفينتكيت_يفينت_يفينت_دون` | `eventkit.event.Event.done` | دالة |
| `يفينتكيت_يفينت_يفينت_ديباونك` | `eventkit.event.Event.debounce` | دالة |
| `يفينتكيت_يفينت_يفينت_ديبكوبي` | `eventkit.event.Event.deepcopy` | دالة |
| `يفينتكيت_يفينت_يفينت_ديسكونيكت` | `eventkit.event.Event.disconnect` | دالة |
| `يفينتكيت_يفينت_يفينت_ديسكونيكت_وبج` | `eventkit.event.Event.disconnect_obj` | دالة |
| `يفينتكيت_يفينت_يفينت_ديكوي` | `eventkit.event.Event.deque` | دالة |
| `يفينتكيت_يفينت_يفينت_ريدوك` | `eventkit.event.Event.reduce` | دالة |
| `يفينتكيت_يفينت_يفينت_زيبلاتيست` | `eventkit.event.Event.ziplatest` | دالة |
| `يفينتكيت_يفينت_يفينت_ستار` | `eventkit.event.Event.star` | دالة |
| `يفينتكيت_يفينت_يفينت_سكيب` | `eventkit.event.Event.skip` | دالة |
| `يفينتكيت_يفينت_يفينت_سلسلة` | `eventkit.event.Event.chain` | دالة |
| `يفينتكيت_يفينت_يفينت_سويتش` | `eventkit.event.Event.switch` | دالة |
| `يفينتكيت_يفينت_يفينت_سويتشماب` | `eventkit.event.Event.switchmap` | دالة |
| `يفينتكيت_يفينت_يفينت_شغّل` | `eventkit.event.Event.run` | دالة |
| `يفينتكيت_يفينت_يفينت_صفّي` | `eventkit.event.Event.filter` | دالة |
| `يفينتكيت_يفينت_يفينت_ضبط_دون` | `eventkit.event.Event.set_done` | دالة |
| `يفينتكيت_يفينت_يفينت_ضبط_ساورك` | `eventkit.event.Event.set_source` | دالة |
| `يفينتكيت_يفينت_يفينت_ضرب` | `eventkit.event.Event.product` | دالة |
| `يفينتكيت_يفينت_يفينت_طبّق` | `eventkit.event.Event.map` | دالة |
| `يفينتكيت_يفينت_يفينت_عدد` | `eventkit.event.Event.count` | دالة |
| `يفينتكيت_يفينت_يفينت_عينة` | `eventkit.event.Event.sample` | دالة |
| `يفينتكيت_يفينت_يفينت_فريد` | `eventkit.event.Event.unique` | دالة |
| `يفينتكيت_يفينت_يفينت_فورك` | `eventkit.event.Event.fork` | دالة |
| `يفينتكيت_يفينت_يفينت_قائمة` | `eventkit.event.Event.list` | دالة |
| `يفينتكيت_يفينت_يفينت_قيمة` | `eventkit.event.Event.value` | دالة |
| `يفينتكيت_يفينت_يفينت_كرر` | `eventkit.event.Event.iterate` | دالة |
| `يفينتكيت_يفينت_يفينت_كرر_2` | `eventkit.event.Event.repeat` | دالة |
| `يفينتكيت_يفينت_يفينت_كل` | `eventkit.event.Event.all` | دالة |
| `يفينتكيت_يفينت_يفينت_كونستانت` | `eventkit.event.Event.constant` | دالة |
| `يفينتكيت_يفينت_يفينت_كونكات` | `eventkit.event.Event.concat` | دالة |
| `يفينتكيت_يفينت_يفينت_كونكاتماب` | `eventkit.event.Event.concatmap` | دالة |
| `يفينتكيت_يفينت_يفينت_كونيكت` | `eventkit.event.Event.connect` | دالة |
| `يفينتكيت_يفينت_يفينت_ماربل` | `eventkit.event.Event.marble` | دالة |
| `يفينتكيت_يفينت_يفينت_متوسط` | `eventkit.event.Event.mean` | دالة |
| `يفينتكيت_يفينت_يفينت_مجموع` | `eventkit.event.Event.sum` | دالة |
| `يفينتكيت_يفينت_يفينت_مدى` | `eventkit.event.Event.range` | دالة |
| `يفينتكيت_يفينت_يفينت_مقطع` | `eventkit.event.Event.chunk` | دالة |
| `يفينتكيت_يفينت_يفينت_مهلة` | `eventkit.event.Event.timeout` | دالة |
| `يفينتكيت_يفينت_يفينت_ميرج` | `eventkit.event.Event.merge` | دالة |
| `يفينتكيت_يفينت_يفينت_ميرجيماب` | `eventkit.event.Event.mergemap` | دالة |
| `يفينتكيت_يفينت_يفينت_نهاية_عند_خطأ` | `eventkit.event.Event.end_on_error` | دالة |
| `يفينتكيت_يفينت_يفينت_يتير` | `eventkit.event.Event.aiter` | دالة |
| `يفينتكيت_يفينت_يفينت_يتيرات` | `eventkit.event.Event.aiterate` | دالة |
| `يفينتكيت_يفينت_يفينت_يرورس` | `eventkit.event.Event.errors` | دالة |
| `يفينتكيت_يفينت_يفينت_يما` | `eventkit.event.Event.ema` | دالة |
| `يفينتكيت_يفينت_يفينت_يماب` | `eventkit.event.Event.emap` | دالة |
| `يفينتكيت_يفينت_يفينت_يميت` | `eventkit.event.Event.emit` | دالة |
| `يفينتكيت_يفينت_يفينت_يميت_ثريدساف` | `eventkit.event.Event.emit_threadsafe` | دالة |
| `يفينتكيت_يفينت_يفينت_ينوميرات` | `eventkit.event.Event.enumerate` | دالة |
| `يفينتكيت_يفينت_يفينت_ينيت` | `eventkit.event.Event.init` | دالة |
