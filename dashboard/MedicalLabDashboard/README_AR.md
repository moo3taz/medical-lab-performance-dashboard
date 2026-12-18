# Medical Lab Performance Dashboard — Power BI (v2)

## مهم: استخدم نسخة v2 فقط
- هذه النسخة (v2) تصلح خطأ "The type identifier is invalid" الذي ظهر عند فتح النسخة الأولى.
- احذف مجلد النسخة القديمة تمامًا، ولا تفتح ملف .pbip القديم.

## طريقة الفتح والتسليم
1. فك ضغط ملف ZIP كاملًا في مجلد واحد (لا تنقل ملف .pbip وحده، ولا تفتحه من داخل ZIP).
2. افتح مجلد `MedicalLabDashboard` واضغط مرتين على `MedicalLabDashboard.pbip`، أو افتحه من Power BI Desktop: File > Open report.
3. الداتا مضمّنة داخل النموذج (3,000 صف في جدول Medical Lab)، فلا تحتاج تغيير مسار ملف. اضغط Refresh لو طلب Power BI ذلك.
4. للتسليم كملف Power BI واحد: File > Save As > Power BI file (.pbix)، ثم سلّم ملف .pbix الناتج.

## المحتوى
- Cover
- Executive Overview
- Revenue & Payment
- Operations & SLA
- Patients & Tests
- Insights & Recommendations

## ملاحظات
- الفترة: يونيو–نوفمبر 2026، 3,000 طلب.
- `Discount_Pct` في الداتا قيم مثل 0 و20 و25 و30 (نقط مئوية)، وتم التعامل معها على هذا الأساس.
- توجد نسخة نظيفة من الداتا بصيغتي CSV وExcel داخل ZIP للمراجعة.
