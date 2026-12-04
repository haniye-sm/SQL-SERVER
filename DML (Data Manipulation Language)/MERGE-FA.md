# SQL Server – دستور MERGE

## 1. معرفی (Overview)

دستور `MERGE` برای مقایسه دو جدول **Source (منبع)** و **Target (مقصد)** و انجام عملیات `INSERT`، `UPDATE` و `DELETE` در یک دستور استفاده می‌شود.

**کاربردهای رایج:**
- همگام‌سازی داده‌ها (Data Synchronization)
- فرآیندهای ETL
- بارگذاری افزایشی داده‌ها (Incremental Data Loading)
- مدیریت و به‌روزرسانی داده‌ها

## 2. ساختار دستور (Syntax)

```sql
MERGE TargetTable AS T
USING SourceTable AS S
    ON T.ID = S.ID

WHEN MATCHED THEN
    UPDATE SET
        T.Name = S.Name

WHEN NOT MATCHED BY TARGET THEN
    INSERT (ID, Name)
    VALUES (S.ID, S.Name)

WHEN NOT MATCHED BY SOURCE THEN
    DELETE;
```

## 3. شرایط مقایسه (Matching Conditions)

| شرط | توضیحات | عملیات |
|---|---|---|
| `WHEN MATCHED` | رکورد در هر دو جدول وجود دارد | UPDATE |
| `WHEN NOT MATCHED BY TARGET` | رکورد فقط در جدول Source وجود دارد | INSERT |
| `WHEN NOT MATCHED BY SOURCE` | رکورد فقط در جدول Target وجود دارد | DELETE |

## 4. قابلیت‌های اصلی (Key Features)

- ترکیب چند عملیات تغییر داده در یک دستور.
- امکان تعریف شرط برای UPDATE با استفاده از `AND`.
- ردیابی رکوردهای تغییرکرده با استفاده از `OUTPUT`.
- همگام‌سازی داده‌ها بین جداول منبع و مقصد.
- کاربرد در فرآیندهای ETL و بارگذاری افزایشی داده‌ها.

## 5. مفاهیم تکمیلی (Additional Concepts)

- **Source & Target:** جدول Source شامل داده‌های ورودی و جدول Target جدول مقصد است.
- **ON Clause:** شرط مقایسه و تطبیق رکوردها بین دو جدول را مشخص می‌کند.
- **OUTPUT Clause:** تغییرات را با استفاده از `$action`، `inserted` و `deleted` نمایش می‌دهد.
