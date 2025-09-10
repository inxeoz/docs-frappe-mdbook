# DocType Naming Rule

## What is a Naming Rule?

- Every DocType in Frappe has a **Name** (unique ID).

- By default, it can either be:

  - An **Auto-generated ID** (like _INV-0001_), or

  - A **User-input value** (like entering Customer Name).

You set this under **DocType → Naming** section.

## Types of Naming Rules

### 1. **Autoname**

This field controls how the name is generated. Options:

1. **Prompt**

   - User is asked to enter the name manually.

   - Example: _Student Roll Number_.

2. **field:fieldname**

   - Uses the value of another field as the record name.

   - Example: If `customer_name` is the field, then the document name = _"John Doe"_.

3. **naming_series:**

   - Uses a prefix + incrementing number.

   - Example: `INV-.YYYY.-` → _INV-2025-0001_.

   - Needs a **Naming Series field** in the DocType.

4. **format:…**

   - Lets you define a custom format.

   - Example: `format:{customer}-{####}` → _CUST-0001_.

   - `{####}` = running number.

5. **hash**

   - Auto generates a random unique hash.

   - Example: _f8a3c2d1b9_.

   - Used when uniqueness is more important than readability.

### 2. **Naming Series**

- When you choose `naming_series:`, you can define **series patterns**.

- Example:

  - `SO-.YYYY.-` → _SO-2025-0001_

  - `GRN-.MM.-` → _GRN-09-0005_

Variables you can use:

- `.YYYY.` → Year

- `.YY.` → Last 2 digits of year

- `.MM.` → Month

- `.DD.` → Day

- `####` → Auto-increment number

### 3. **Set as Title Field**

- Separately, you can set a **Title Field** (different from Name).

- Example: In _Sales Invoice_, name = _SINV-0001_, but title = _Customer Name_.

- Useful for user-friendly display in list view.

## Example Scenarios

- **Customer Master**

  - Autoname: `field:customer_name`

  - Name = _John Doe_

- **Sales Order**

  - Autoname: `naming_series:`

  - Naming Series: `SO-.YYYY.-`

  - Name = _SO-2025-0001_

- **Student Admission Form**

  - Autoname: `format:ADM-{####}`

  - Name = _ADM-0001_

## Summary

In short:

- **Prompt** → User enters name.

- **field:…** → Copy from a field.

- **naming_series** → Prefix + number system.

- **format:…** → Fully custom pattern.

- **hash** → Random unique ID.