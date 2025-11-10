```markdown
# irtranslate 🌍

یک کتابخانه ترجمه پیشرفته پایتون با پشتیبانی کامل از فارسی

**Advanced Python translation library with full Persian support**

## نصب 📦

```bash
pip install irtranslate
```

## استفاده سریع 🚀

### ترجمه ساده

```python
from irtranslate import Translator

trans = Translator()

# ترجمه فارسی به انگلیسی
result = trans.translate("سلام دنیا", dest="en")
print(result)  # "hello world"

# ترجمه انگلیسی به فارسی  
result = trans.translate("Hello world", dest="fa")
print(result)  # "سلام دنیا"
```

### ترجمه لیست

```python
texts = ["سلام", "خداحافظ", "متشکرم"]
results = trans.translate(texts, dest="en")
print(results)  # ['hello', 'goodbye', 'thank you']
```

### ترجمه به چند زبان

```python
results = trans.translate_to_multiple_sync("سلام", ['en', 'ar', 'es'])
print(results)
# {'en': 'hello', 'ar': 'مرحبا', 'es': 'hola'}
```

### تشخیص زبان

```python
lang = trans.detect_language("Hello world")
print(lang)  # "en"
```

### تبدیل متن به صوت

```python
trans.text_to_speech("Hello world", lang="en", filename="hello.mp3")
```

### استفاده ناهمزمان

```python
import asyncio
from irtranslate import Translator

async def main():
    async with Translator() as trans:
        result = await trans.translate("سلام دنیا", dest="en")
        print(result)  # "hello world"
        
        # ترجمه لیست
        texts = ["صبح بخیر", "عصر بخیر"] 
        results = await trans.translate(texts, dest="en")
        print(results)  # ['good morning', 'good afternoon']

asyncio.run(main())
```

## متدهای اصلی

### ترجمه
- `translate(text, dest="en")` - ترجمه متن
- `translate(texts, dest="en")` - ترجمه لیست متون  
- `translate_to_multiple_sync(text, languages)` - ترجمه به چند زبان
- `detect_language(text)` - تشخیص زبان متن

### صوت
- `text_to_speech(text, lang="en", filename="output.mp3")` - تبدیل متن به صوت

### مدیریت
- `set_default_language("fa")` - تنظیم زبان پیشفرض
