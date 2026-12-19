# پروژه مسیریاب هوشمند شهری (`City Router`)، چالش شبکه دوبعدی
**آزمایشگاه هوش مصنوعی، مخزن جامع پروژه**  
**عضو این مخزن:** سینا محمد پورپورانی (مسئول مستندسازی (Documentation))  
**مخزن رسمی گیت‌هاب:** [https://github.com/sinamp00/ai-lab-g3-step1-sina](https://github.com/sinamp00/ai-lab-g3-step1-sina)  

---

<div dir="rtl">

## ۱. معماری تک‌مخزنی و وضعیت گام‌های ۱ تا ۶
تمامی مراحل پروژه در همین مخزن پوشه‌بندی و با تگ‌های رسمی گیت ثبت شده‌اند:

| گام | پوشه | تگ گیت | خلاصه دستاوردها |
| :---: | :---: | :---: | :--- |
| **گام ۱** | [`step1/`](step1/) | `step1` | تعریف مسئله، مؤلفه‌های PEAS، ویژگی‌های محیط و عامل‌های پایه |
| **گام ۲** | [`step2/`](step2/) | `step2` | نقشه دولایه (`grid` + `traffic`)، مقایسه `BFS`, `DFS`, `A*` و فایل‌های JSON |
| **گام ۳** | [`step3/`](step3/) | `step3` | تحلیل اکتشافی داده‌ها (`EDA`) روی ۲۰۰ نقشه و بازی `Nim` با چالش `Smart B` |
| **گام ۴** | [`step4/`](step4/) | `step4` | مدل پایه (`BFS` و `DummyClassifier`)، ارزیابی اولیه و چالش‌های `lab4` |
| **گام ۵** | [`step5/`](step5/) | `step5` | الگوریتم اصلی (`Traffic-Aware A*`, `Random Forest` با `5-Fold CV`, `k-means`) و `lab5` با تفسیر کامل و چالش `TF-IDF` |
| **گام ۶** | [`step6/`](step6/) | `step6` | ارزیابی با معیار مناسب (`F1`, `recall`, هزینه ترافیک)، `lab6` شبکه عصبی سگ و گربه و چالش داده سخت‌تر با ۵ تکرار |

---

## ۲. نقش‌های گروه ۳ در گام پنجم

| ردیف | عضو گروه ۳ | نقش تخصصی | تسک گام ۵ | مستند اختصاصی در `step5/notes/` |
| :---: | :--- | :--- | :--- | :--- |
| ۱ | **ایلیا آزادپور** | نماینده و طراحی | شبه‌کد و طراحی الگوریتم اصلی + گزارش نماینده | `algorithm_design_and_pseudocode.md` |
| ۲ | **سپهر صابری** | کدنویسی و الگوریتم‌ها | پیاده‌سازی کامل الگوریتم اصلی و چالش تنظیم `k` | `main_algorithm_implementation_spec.md` |
| ۳ | **قاعدیان** | داده و ارزیابی | ارزیابی کمی در برابر Baseline و چالش میانگین خوشه | `evaluation_and_benchmark_report.md` |
| ۴ | **سینا محمد پورپورانی** | مستندسازی | توضیح الگوریتم، شبه‌کد، تفسیر سه‌گانه و چالش `TF-IDF` | [`algorithm_documentation_and_report.md`](step5/notes/algorithm_documentation_and_report.md) |

---

## ۳. راهنمای اجرای گام پنجم
```bash
pip install -r requirements.txt
jupyter notebook step5/city_router_main_algorithm.ipynb
jupyter notebook step5/lab5_recommender_clustering.ipynb
```

---

## ۴. نقش سینا در گام ششم و راهنمای اجرا

| عضو | نقش | تسک گام ۶ | مستند اختصاصی |
| :--- | :--- | :--- | :--- |
| **سینا محمد پورپورانی** | مستندسازی | نوشتن بخش ارزیابی + چالش داده سخت‌تر در `lab6` | [`evaluation_documentation.md`](step6/notes/evaluation_documentation.md) |

```bash
pip install -r requirements.txt
jupyter notebook step6/lab6_cat_dog_neural_net.ipynb
```

</div>
