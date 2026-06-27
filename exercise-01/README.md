#  نکات مهم تمرین فرم‌ها (مرور سریع)

### ساختار کلی

*  برای یک فرم ثبت‌نام، **یک `form`** داشته باش.
*  بخش‌های مرتبط را با **`fieldset`** گروه‌بندی کن.
*  برای هر `fieldset` از **`legend`** استفاده کن.

---

### ارتباط `label` و `input`

*  `for` و `id` باید **دقیقاً یکسان** باشند.

```html
<label for="email">ایمیل</label>
<input type="email" id="email">
```

---

### `name`

*  تقریباً هر `input` باید `name` داشته باشد.
*  `name`، نام داده‌ای است که به سرور ارسال می‌شود.

```html
<input type="email" name="email">
```

---

### `value`

*  مقدار ارسالی فیلد را مشخص می‌کند.
*  در `radio` و `checkbox` بسیار مهم است.

```html
<input type="radio" name="gender" value="female">
```

---

### `radio`

*  برای **فقط یک انتخاب**.
*  همه گزینه‌ها باید `name` یکسان داشته باشند.

```html
name="gender"
```

---

### `checkbox`

*  برای **چند انتخاب**.
*  بهتر است `value` داشته باشد.

```html
value="programming"
```

---

### ویژگی‌های مهم `input`

*  `required` → اجباری بودن فیلد
*  `placeholder` → متن راهنما
*  `autocomplete` → پیشنهاد خودکار مرورگر

---

### `textarea`

*  برای متن‌های چندخطی.
*  بهتر است `name` و `placeholder` داشته باشد.

---

### `select` و `option`

*  برای انتخاب از لیست.
*  هر `option` بهتر است `value` مخصوص خودش را داشته باشد.

---

### دکمه‌ها

*  `type="submit"` → ارسال فرم
*  `type="reset"` → پاک کردن فرم

---

#  قانون طلایی

```text
for  ←→  id
(ارتباط داخل صفحه)

name → نام داده ارسالی

value → مقدار داده ارسالی
```

---

#  فرمول ذهنی فرم‌ها

```text
label + input
id + for
name + value
fieldset + legend
submit + reset
radio = یک انتخاب
checkbox = چند انتخاب
```

