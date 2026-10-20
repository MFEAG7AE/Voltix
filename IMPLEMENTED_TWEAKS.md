# التعديلات المنفذة

| المعرّف | الإعداد | الفئة | الصلاحية | البروفايل | الدليل | الحالة |
|---|---|---|---|---|---|---|
| anim_window / anim_transition / anim_animator | Settings.Global `window_animation_scale`، `transition_animation_scale`، `animator_duration_scale` | B/C | WRITE_SECURE_SETTINGS (ADB) | الأداء 0.5x (مفعّل افتراضياً، قابل للإيقاف) | مفاتيح AOSP لخيارات المطور | لم تُختبر على الجهاز |
| afk_timeout | Settings.System `screen_off_timeout` = 30 دقيقة | B | WRITE_SETTINGS (شاشة النظام) | الأداء (مطفي افتراضياً) | API عام موثّق | لم يُختبر على الجهاز |
| refresh_mode | Settings.Secure `refresh_rate_mode` = 2 | C (تجريبي) | WRITE_SECURE_SETTINGS | الجودة والأداء (مطفي افتراضياً) | غير موثّق رسمياً؛ معروف في مجتمع One UI | **يجب اختباره**؛ مقفل خلف «الوضع المتقدّم» ولا يُكتب بدونه |

اختصارات يدوية (فئة D): شاشة العرض، Gaming Hub (`com.samsung.android.game.gamehome`)، خيارات المطور. كلها Intents عامة.
