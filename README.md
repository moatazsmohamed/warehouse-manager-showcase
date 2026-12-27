<!-- Project profile: repository-derived identity and capability summary. Existing documentation follows unchanged. -->

# Sportswear Warehouse | نظام إدارة مخزن الملابس الرياضية

> **Every stock quantity has a movement that explains it.**

*Public case-study walkthrough · private full application*

<p align="center"><img src="assets/stock-count-step-4.png" alt="Demo-data walkthrough: approved count-adjustment movement" width="740" /><br/><em>Demo-data walkthrough: approved count-adjustment movement</em></p>

## Project at a glance

A documented example of an inventory system where corrections are auditable movements rather than direct balance edits.

- Capture starting balance, enter counted quantity and present the difference for manager review.
- Demonstrate an approved stock adjustment and the resulting explained balance.
- Four existing demo-data illustrations document the complete count workflow.

| Identity & build | Details |
|---|---|
| Visual identity | Existing Arabic RTL workflow illustrations, movement-centered identity; no standalone logo or full source in this repository. |
| Technology | Showcase repository (Markdown + PNG illustrations); underlying application described as React / TypeScript / tRPC / PostgreSQL |
| Scope | Documentation only. No customer data or underlying private source code; walkthrough data is illustrative. |

**Explore:** [Capture balance](assets/stock-count-step-1.png) · [Enter actual count](assets/stock-count-step-2.png) · [Manager review](assets/stock-count-step-3.png) · [Record movement](assets/stock-count-step-4.png)

_This profile is based on the repository's existing source, assets and documentation; configured links are not a fresh live deployment or test claim._

---

## Original project documentation

<div dir="rtl" align="right">

# نظام إدارة مخزن الملابس الرياضية

**تطبيق ويب عربي (RTL) لإدارة مخزن تيشيرتات وملابس رياضية. فكرته الأساسية: رصيد المخزون عمره ما بيتعدّل بالإيد، كل تغيير فيه بيتسجّل كحركة بتفسّره.**

</div>

**An Arabic RTL warehouse system for sportswear, built on one rule: a stock balance is never edited directly. Every change is a recorded movement that explains it.** React, TypeScript, tRPC and PostgreSQL.

<div dir="rtl" align="right">

## جرد واحد من أوله لآخره (بيانات تجريبية)

المثال ده بيمشي مع نفس مراحل شاشة «الجرد» في التطبيق: بدء جلسة، إدخال الكمية الفعلية، إرسال للمراجعة، اعتماد المدير. الأرقام والأسماء تجريبية، ومفيش أي بيانات عميل.

### 1. النظام يلتقط الرصيد: 10 قطع
<img src="assets/stock-count-step-1.png" width="760" alt="Step 1: stock count session captures system balance of 10">

### 2. الموظف يعدّ: 8 قطع، الفرق -2
<img src="assets/stock-count-step-2.png" width="760" alt="Step 2: counted quantity 8, difference -2">

### 3. المدير يراجع الفرق ويعتمد
<img src="assets/stock-count-step-3.png" width="760" alt="Step 3: manager reviews the difference and approves">

### 4. حركة تسوية بتفسّر الرصيد الجديد
<img src="assets/stock-count-step-4.png" width="760" alt="Step 4: a count-adjustment movement explains the new balance of 8">

## ليه حركة بدل تعديل الرقم؟

- **كل رقم ليه قصة.** الرصيد 8 ليه؟ لأن حركة «تسوية جرد» بقيمة -2 اتسجّلت على الجلسة SC-2026-0001 وعليها اسم اللي اعتمد.
- **مفيش كمية بتضيع ولا بتتكرر.** الحركة والرصيد بيتغيّروا في جملة SQL واحدة ذرّية، فلو عمليتين حصلوا في نفس الوقت بيتسلسلوا بدل ما يقروا رصيد قديم.
- **حماية من الرصيد السالب** على نفس المستوى، مش في الواجهة بس.
- **الجرد المعتمد مقفول.** أي تصحيح بعده بيعدّي بجلسة جرد جديدة أو حركة موثّقة.
- الصلاحيات متطبّقة على الخادم: الموظف بيعدّ، والمدير بس هو اللي بيعتمد التسوية.

</div>

> Source code and real company data stay private. This repository holds the walkthrough and illustrations only, built with demo data.
>
> الكود الأصلي وبيانات الشركات خاصة. المستودع ده فيه الشرح والتوضيحات ببيانات تجريبية بس.
