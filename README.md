# Qalereya — Firebase Media Gallery

Firebase Storage-də saxlanılan JPG şəkilləri və MP4 videoları göstərən, seçib birbaşa Android telefonun Qalereyasına yükləmək üçün tək səhifəlik (single-page) veb-sayt.

## Xüsusiyyətlər

- Firebase Storage (`tapasan-398f3.firebasestorage.app`) üzərindən bütün `.jpg`/`.jpeg` və `.mp4` faylların avtomatik yüklənməsi
- Kvadrat formalı foto və video kartları, sol yuxarı küncdə seçim xanası (checkbox)
- Kartın üzərinə toxunmaqla sürətli seçim / seçimi ləğv etmə
- Android telefonlarda hər faylın (`.jpg` / `.mp4`) ayrıca fayl kimi birbaşa `Download` qovluğuna — yəni **Qalereya (Gallery / Google Photos)** tətbiqinə yüklənməsi (ZIP olmadan)
- **Wi-Fi qoruması (MB qorunması):** Mobil internet (cellular/MB) aşkarlandıqda şəkillər və videolar yüklənmir, Wi-Fi qoşulan kimi avtomatik açılır; yükləmə zamanı Wi-Fi kəsilərsə proses dərhal dayandırılır
- Tam ekran önizləmə və video izləmə imkanı
- Tam Azərbaycan dilində interfeys

## Firebase Storage CORS quraşdırılması (Android birbaşa yükləmə üçün vacibdir)

GitHub Pages üzərindən Android telefona bir toxunuşla birbaşa yükləmənin işləməsi üçün Firebase Storage bucket-də CORS aktiv olmalıdır. [Google Cloud Shell](https://shell.cloud.google.com/?project=tapasan-398f3) açıb bu əmri işə salın:

```bash
echo '[{"origin":["*"],"method":["GET","HEAD"],"responseHeader":["Content-Type","Content-Length","Content-Disposition","Range"],"maxAgeSeconds":3600}]' > cors.json && gsutil cors set cors.json gs://tapasan-398f3.firebasestorage.app
```
