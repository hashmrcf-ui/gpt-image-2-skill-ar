---
name: gpt-image-2
description: توليد أو تعديل الصور باستخدام نموذج GPT Image 2 من OpenAI (المعروف بـ ChatGPT Images 2.0) عبر Fal AI. نقطتا نهاية — تحويل النص إلى صورة وتعديل الصورة (صور مرجعية + قناع اختياري). الأفضل في فئته في طباعة النصوص — السبورات، اللافتات، القوائم، الملصقات، التغليف، نماذج واجهة المستخدم، أو أي شيء يحتوي على نص مقروء.
---

# GPT Image 2 (ChatGPT Images 2.0)

أحدث نموذج للصور من OpenAI — وهو النموذج الأقوى المتاح لـ **النصوص المقروءة داخل الصور**. استخدمه عندما تكون الصورة تعتمد على النصوص بشكل أساسي: السبورات الطباشيرية، لافتات المتاجر، الملصقات المرسومة يدويًا، قوائم الطعام، أغلفة المجلات، نماذج التغليف، نماذج لقطات واجهة المستخدم، وأغلفة الكتب.

**نقطتا نهاية (Endpoints):**
- **تحويل النص إلى صورة (Text-to-image)** (`openai/gpt-image-2`) — التوليد من خلال موجه (prompt)
- **تعديل الصورة (Image edit)** (`openai/gpt-image-2/edit`) — تعديل صورة مرجعية (مع قناع اختياري لتعديلات محددة في مناطق معينة)

| الحقل | القيمة |
|-------|-------|
| معرف النموذج | `openai/gpt-image-2` (نص إلى صورة) · `openai/gpt-image-2/edit` (تعديل) |
| المزود | Fal AI |
| الطريقة | Sync (الطلب POST ← الاستجابة مع روابط الصور، بدون انتظار) |
| النوع | توليد وتعديل الصور |
| مفتاح API | `.env` ← `FAL_KEY` |
| التوثيق | https://fal.ai/models/openai/gpt-image-2 · https://fal.ai/models/openai/gpt-image-2/edit |

---

## الإعداد (Setup)

1. احصل على مفتاح API من Fal AI عبر https://fal.ai/dashboard/keys
2. أضفه إلى ملف `.env` الخاص بك:
   ```
   FAL_KEY=your_key_here
   ```
3. هذا كل شيء. واجهة برمجة تطبيقات متزامنة (Sync API) — لا حاجة لتثبيت حزم (SDK)، فقط `curl` أو `fetch`.

---

## كيفية الاستدعاء

ترويسة المصادقة (Auth header) هي `Authorization: Key {key}` — **وليس** `Bearer`. وينطبق هذا على كلتا نقطتي النهاية.

### تحويل النص إلى صورة — الطلب الأساسي

```bash
curl -s -X POST "https://fal.run/openai/gpt-image-2" \
  -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "A vintage diner chalkboard reading TODAY SPECIAL — Lobster Roll $24"}'
```

### تحويل النص إلى صورة — الطلب الكامل

```json
{
  "prompt": "...",
  "image_size": "landscape_4_3",
  "quality": "medium",
  "num_images": 1,
  "output_format": "png"
}
```

### تعديل الصورة — الطلب الأساسي

قم بتمرير رابط واحد أو أكثر لصور عامة كمرجع. الموجه (Prompt) يصف التعديل.

```bash
curl -s -X POST "https://fal.run/openai/gpt-image-2/edit" \
  -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "نفس العمال، نفس العارضة — ولكن جميعهم يستخدمون هواتفهم الآن. أحدهم يلتقط صورة سيلفي، وآخر منزعج في مكالمة. خوذات صلبة مع سماعات AirPods.",
    "image_urls": ["https://v3b.fal.media/files/b/.../reference.png"]
  }'
```

### تعديل الصورة — الطلب الكامل

```json
{
  "prompt": "...",
  "image_urls": ["https://...", "https://..."],
  "image_size": "auto",
  "quality": "medium",
  "num_images": 1,
  "output_format": "png",
  "mask_url": "https://.../mask.png"
}
```

- `image_size: "auto"` يستنتج الأبعاد من الصورة المرجعية — وعادة ما يكون هذا هو المطلوب.
- `mask_url` (اختياري) هي صورة بالأبيض والأسود تحدد المنطقة المراد تعديلها. الأبيض = التعديل، الأسود = الإبقاء. تستخدم للتعديلات الجراحية الدقيقة ("تغيير السماء فقط").

### الاستجابة (لكلتا النقطتين)

```json
{
  "images": [
    {
      "url": "https://v3b.fal.media/files/b/.../result.png",
      "content_type": "image/png",
      "file_name": "result.png"
    }
  ]
}
```

قم بتحميل `images[i].url` فورًا — قد تنتهي صلاحية روابط Fal.

---

## الترخيص والمطور
إعداد وتطوير المهارة بواسطة: هاشم جميل.
