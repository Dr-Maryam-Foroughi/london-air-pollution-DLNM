# LinkedIn post draft | پیش‌نویس پست لینکدین

## فارسی

🌡️ آلودگی هوا فقط یک داستانِ «میانگین سالانه» نیست؛ زمان وقوع و تأخیر اثر هم اهمیت دارد.

در این پروژهٔ اپیدمیولوژی محیطی، یک جریان‌کار بازتولیدپذیر در Python برای بررسی ارتباط دمای روزانه و ازن با مرگ‌ومیر روزانهٔ لندن (۲۰۰۲ تا ۲۰۰۶) توسعه داده‌ام. بخش محوری تحلیل، پیاده‌سازی مدل‌های **Distributed Lag Non-Linear (DLNM)** با cross-basis دوسطحی است تا هم رابطهٔ غیرخطی مواجهه–پاسخ و هم الگوی تأخیری اثر دما در وقفه‌های ۰ تا ۲۱ روز بررسی شود. مدل‌های شمارشی با مقیاس شبه‌پواسون، روند و فصل‌مندی بلندمدت و روز هفته را نیز در نظر می‌گیرند.

یافتهٔ قابل‌توجه، تفاوت فصلی در برآورد ارتباط ازن و مرگ‌ومیر بود: در مدل فصل گرم (مه تا سپتامبر)، به‌ازای افزایش ۱۰ میکروگرم بر مترمکعب ازن با وقفهٔ یک‌روزه، RR برابر ۱٫۰۰۵۶ برآورد شد (فاصلهٔ اطمینان ۹۵٪: ۱٫۰۰۰۲ تا ۱٫۰۱۱۱؛ p=۰٫۰۴۳)؛ این برآورد معادل ۰٫۵۶٪ افزایش خطر نسبی است. ارتباط کل‌سال از نظر آماری معنادار نبود. منحنی دما–مرگ‌ومیر نیز حداقل دمای مرگ‌ومیر را حدود ۵٫۵ درجهٔ سانتی‌گراد برآورد کرد.

این نتایج مشاهده‌ای‌اند و به‌تنهایی رابطهٔ علّی را اثبات نمی‌کنند. تفاوت فصلی نیز باید با توجه به عدم‌قطعیت، انتخاب مدل و امکان مخدوش‌گری تفسیر شود؛ آزمون برهم‌کنش فصل×ازن در این تحلیل معنادار نبود. هدف پروژه نشان‌دادن رویکرد مدل‌سازی و تحلیل تأخیرهاست، نه ارائهٔ توصیهٔ بالینی یا سیاستی.

📓 کد و نمودارها: در این مخزن، دفترچهٔ تحلیل و مستندات روش‌شناسی در دسترس‌اند. توجه: دادهٔ اصلی به‌دلایل مجوز/توزیع در بسته گنجانده نشده است.

#EnvironmentalEpidemiology #DLNM #Python #AirPollution #Ozone #Temperature #TimeSeries #ReproducibleResearch

---

## English

🌡️ Air pollution is not just an annual-average story—when exposure occurs, and when its effects may appear, matters too.

This environmental epidemiology project develops a reproducible Python workflow to examine daily temperature and ozone in relation to daily mortality in London (2002–2006). At its core is a **distributed lag non-linear model (DLNM)** implemented with a two-dimensional cross-basis, allowing flexible exposure–response relationships and delayed temperature associations across lags 0–21 days. The count models account for overdispersion using a quasi-Poisson scale and adjust for long-term trend, seasonality, and day of week.

One notable result was a seasonal contrast in ozone estimates. In the warm-season model (May–September), the relative risk per 10 µg/m³ increase in ozone at lag 1 was **1.0056** (95% CI: **1.0002–1.0111**; p=0.043)—a 0.56% increase in relative risk. The all-year estimate was not statistically significant. The estimated minimum-mortality temperature was approximately **5.5°C**.

These are observational, model-dependent associations—not proof of causation. Interpret the seasonal pattern in light of uncertainty, possible confounding, and model choices; importantly, the season-by-ozone interaction test in this analysis was not statistically significant. The project is a demonstration of lag-aware modeling and reproducible analysis, not clinical or policy advice.

📓 The repository includes the analysis notebook, figures, and methodological notes. The source dataset is not bundled and must be obtained separately.

#EnvironmentalEpidemiology #DLNM #Python #AirPollution #Ozone #Temperature #TimeSeries #ReproducibleResearch
