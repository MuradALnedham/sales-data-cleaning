![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)


# Sales Data Cleaning

مشروع لتنظيف وتحليل بيانات المبيعات باستخدام لغة Python ومكتبتي Pandas وNumPy، مع استخدام Jupyter Notebook لتنفيذ خطوات الفحص والتنظيف.

## Dataset

يحتوي ملف البيانات على معلومات المبيعات التالية:

- transaction_id: رقم عملية البيع
- customer_id: رقم العميل
- product: اسم المنتج
- category: فئة المنتج
- quantity: الكمية المباعة
- price: سعر المنتج
- revenue: الإيراد
- date: تاريخ عملية البيع
- region: المنطقة

## Data Cleaning Steps

تم تنفيذ خطوات تنظيف وتحليل البيانات التالية:

1. قراءة ملف البيانات الأصلي.
2. عرض أول صفوف من البيانات.
3. فحص حجم البيانات وعدد الصفوف والأعمدة.
4. عرض أسماء الأعمدة.
5. فحص أنواع البيانات.
6. فحص القيم المفقودة في جميع الأعمدة.
7. حساب نسبة القيم المفقودة.
8. فحص الصفوف المكررة.
9. فحص تكرار معرفات العمليات.
10. فحص القيم السالبة والصفرية في الأعمدة الرقمية.
11. تحويل عمود التاريخ إلى نوع تاريخ.
12. التحقق من صحة التواريخ.
13. عرض نطاق التواريخ.
14. فحص القيم الفريدة في الأعمدة الفئوية.
15. فحص المسافات الزائدة في القيم النصية.
16. اكتشاف القيم الشاذة باستخدام طريقة IQR.
17. فحص القيم الشاذة في السعر والإيراد والكمية.
18. معالجة القيم المفقودة في عمود المنطقة باستخدام القيمة الأكثر تكرارًا.
19. التحقق من صحة قيم السعر والإيراد.
20. التحقق من صحة معادلة الإيراد:

revenue = quantity × price
21. تقريب حقلي price وrevenue إلى منزلتين عشريتين.
22. تصدير البيانات النظيفة إلى ملف CSV.

## Data Quality Results

بعد تنفيذ عمليات الفحص والتنظيف، كانت النتائج كما يلي:

- عدد السجلات: 100,000
- عدد الأعمدة: 9
- لا توجد قيم مفقودة بعد المعالجة.
- لا توجد صفوف مكررة.
- لا توجد معرفات معاملات مكررة.
- لا توجد قيم سالبة في الحقول الرقمية.
- لا توجد كميات تساوي صفرًا.
- جميع التواريخ صالحة.
- جميع قيم الإيراد متوافقة مع الكمية والسعر.
- تم تقريب السعر والإيراد إلى منزلتين عشريتين.
- تم حفظ نسخة نظيفة من البيانات لاستخدامها في التقارير والتحليل.

## Technologies

تم استخدام التقنيات والمكتبات التالية:

- Python
- Pandas
- NumPy
- Jupyter Notebook
- CSV

## Project Structure

sales-data-cleaning/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   ├── sales_data_raw.csv
│   │
│   └── processed/
│       └── sales_data_cleaned.csv
│
└── notebooks/
    └── data_cleaning.ipynb
## Files Description

### data/sales_data_raw.csv

ملف البيانات الأصلي قبل تنفيذ عمليات التنظيف.

### notebooks/data_cleaning.ipynb

ملف Jupyter Notebook الذي يحتوي على جميع خطوات فحص وتنظيف وتحليل البيانات.

### data/processed/sales_data_cleaned.csv

ملف البيانات النهائي بعد التنظيف والمعالجة، ويحتوي على الأسعار والإيرادات مقربة إلى منزلتين عشريتين.

### requirements.txt

ملف يحتوي على المكتبات المطلوبة لتشغيل المشروع.

### .gitignore

ملف يحدد الملفات والمجلدات التي يجب عدم رفعها إلى GitHub.

## How to Install

قم بتثبيت المكتبات المطلوبة باستخدام الأمر التالي:

pip install -r requirements.txt
## How to Run

بعد تثبيت المكتبات، شغّل Jupyter Notebook باستخدام الأمر التالي:

jupyter notebook
بعد ذلك:

1. افتح مجلد notebooks.
2. افتح الملف data_cleaning.ipynb.
3. شغّل الخلايا بالترتيب من البداية إلى النهاية.
4. تأكد من عدم ظهور أي أخطاء.
5. سيتم إنشاء الملف المنظف داخل المجلد التالي:

data/processed/sales_data_cleaned.csv
## Input and Output Paths

يتم قراءة ملف البيانات الأصلي من المسار التالي:

df = pd.read_csv("../data/sales_data_raw.csv")
ويتم حفظ ملف البيانات المنظف في المسار التالي:

df.to_csv(
    "../data/processed/sales_data_cleaned.csv",
    index=False,
    float_format="%.2f"
)
## Financial Data Formatting

تم تقريب الحقول المالية إلى منزلتين عشريتين باستخدام الكود التالي:

financial_columns = ["price", "revenue"]

for column in financial_columns:
    df[column] = df[column].round(2)
ثم تم تصدير الملف بالتنسيق التالي:

df.to_csv(
    "../data/processed/sales_data_cleaned.csv",
    index=False,
    float_format="%.2f"
)
## Output

الملف النهائي الناتج هو:

data/processed/sales_data_cleaned.csv
ويحتوي على بيانات مبيعات نظيفة وجاهزة للاستخدام في:- التقارير المالية.
- التحليل الإحصائي.
- إنشاء الرسوم البيانية.
- تحليل المبيعات.
- تحليل المنتجات.
- تحليل المناطق.
- تحليل الإيرادات.

## Author

تم إنشاء هذا المشروع لأغراض تعليمية وتطبيقية في مجال تنظيف وتحليل البيانات باستخدام Python.

## License

هذا المشروع متاح للاستخدام التعليمي.
