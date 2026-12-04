# 🔎 Araştırma ve Keşif Ajanı → PRD / Research & Discovery Agent → PRD

[🇹🇷 Türkçe](#-türkçe) | [🇬🇧 English](#-english)

---

<a name="-türkçe"></a>
Link: https://researchdiscoveryagentprd.vercel.app/

## 🇹🇷 Türkçe

Ham kullanıcı geri bildirimlerini, destek kayıtlarını ve rakip notlarını okuyup kök sorunları kümeleyen, önceliklendiren ve **Ürün Gereksinim Belgesi (PRD)** taslağına dönüştüren tek dosyalık bir web uygulaması.

Analiz tamamen tarayıcıda çalışır. Sunucu, API anahtarı veya harici servis yoktur; veri cihazdan dışarı çıkmaz.

### Hızlı başlangıç

1. `research-agent.html` dosyasını tarayıcıda açın (çift tıklamak yeterli).
2. **Örnek veri** düğmesine basın.
3. **Ajanı çalıştır**’a basın.
4. **Temalar**, **Öncelik**, **PRD** ve **Soru-Cevap** sekmelerini inceleyin.

Kurulum, derleme veya bağımlılık yoktur. Herhangi bir statik barındırmaya (GitHub Pages, Netlify, Vercel, S3 vb.) olduğu gibi yüklenebilir.

### Veri formatı

Her satır bir kayıttır. İsteğe bağlı olarak satırın başına kaynak etiketi eklenir:

```text
[destek] Dosya yüklerken uygulama çöküyor
[rakip] Notion’da şablon galerisi var, bizde yok
[geri bildirim] Arayüz güzel ve görev takibi harika
```

| Etiket | Anlamı |
|---|---|
| `[destek]` | Destek talebi / ticket |
| `[geri bildirim]` | Kullanıcı geri bildirimi, anket, yorum |
| `[rakip]` | Rakip analizi notu |

- Etiketsiz satırlar, arayüzdeki **kaynak türü** seçimiyle sayılır.
- **TXT** yüklenebilir (satır başına bir kayıt).
- **CSV** yüklenebilir. En uzun metinli sütun otomatik seçilir; ilk satır başlık kabul edilir.
- 8 karakterden kısa satırlar atlanır. Analiz için en az 3 kayıt gerekir.

### Ajan nasıl çalışır

Boru hattı şu adımlardan oluşur:

1. **Ön işleme:** Türkçe küçük harfe çevirme, noktalama temizliği, durdurma sözcüklerini eleme, önek tabanlı basit kök bulma (ilk 5 harf).
2. **Vektörleştirme:** Her kayıt için TF-IDF vektörü çıkarılır.
3. **Sınıflandırma:** Sözcük listeleriyle kategori (hata, performans, fiyat, kullanılabilirlik, özellik talebi), duygu ve kayıp/rakip sinyali belirlenir.
4. **Kümeleme:** Kayıtlar, küme merkezine kosinüs benzerliğiyle açgözlü biçimde gruplanır (eşik 0,24; aynı kategoriye küçük bir bonus). Tek kayıtlık kümeler “uzun kuyruk” temasında toplanır.
5. **Önceliklendirme:** Her tema için RICE puanı hesaplanır.
6. **Üretim:** PRD taslağı şablondan oluşturulur.
7. **Soru-Cevap (RAG benzeri):** Soru aynı TF-IDF uzayında vektörleştirilir, en benzer 5 kayıt getirilir ve yanıt yalnızca bu kanıtlara dayanır.

#### RICE hesabı

```text
RICE = Erişim × Etki × Güven ÷ Efor
```

| Bileşen | Tanım |
|---|---|
| Erişim | Temanın kayıt payı (%) |
| Etki | 1 ile başlar; olumsuz duygu +1, kayıp/rakip sinyali oranı > %20 ise +1, hata teması +0,5 (en çok 3,5) |
| Güven | `min(1, 0,4 + kayıt sayısı × 0,1)` |
| Efor | Kategori varsayılanı: hata 2, fiyat 2, performans 3, kullanılabilirlik 3, özellik talebi 5 |

Öncelik etiketleri puan sırasına göre atanır: ilk 2 tema **P0**, sonraki 3 tema **P1**, kalanlar ve uzun kuyruk **P2**.

### Çıktılar

| Sekme | İçerik |
|---|---|
| Temalar | Tema başlığı, kategori, öncelik, kayıt sayısı, duygu, kaynak dağılımı, kanıt alıntıları |
| Öncelik | RICE puanlarının çubuk grafiği ve hesap açıklaması |
| PRD | Özet, problem ifadeleri, hedefler, kapsam, gereksinimler (kullanıcı hikâyesi + kabul kriterleri), metrikler, riskler, açık sorular. Tek tıkla kopyalanabilir (Markdown) |
| Soru-Cevap | Verinize doğal dilde soru sorun, ilgili kayıtlar benzerlik skoruyla listelenir |

### Sınırlamalar

- **LLM kullanılmaz.** Kümeleme sözcük benzerliğine dayanır; eşanlamlı ifadeler ayrı temalara düşebilir, farklı konular tek temada birleşebilir. Sonuçlar elle doğrulanmalıdır.
- Tema başlıkları, kümedeki en ağırlıklı üç sözcükten üretilir; doğal cümle değildir.
- Duygu ve kategori tespiti Türkçe ağırlıklı sözcük listeleriyle yapılır; olumsuzlama (“hata yok”) ve ironi yakalanmaz. İngilizce kapsamı sınırlıdır.
- Efor değerleri tahminidir; gerçek planlamada mühendislik tahmini kullanılmalıdır.
- Çok küçük (< 10) veya tek kanallı örneklemlerde temalar güvenilir olmayabilir.
- Çok büyük veri setlerinde (on binlerce satır) kümeleme tarayıcıda yavaşlayabilir.

### Özelleştirme

Tüm mantık `research-agent.html` içindeki tek `<script>` bloğundadır:

| Ne değişecek | Nerede |
|---|---|
| Kategori sözcükleri | `CATS` |
| Olumsuz / olumlu / kayıp sözcükleri | `NEG`, `POS`, `CHURN` |
| Durdurma sözcükleri | `SW` |
| Efor varsayılanları | `EFF` |
| Kabul kriteri şablonları | `AC` |
| Hedef cümleleri | `GOAL` |
| Kümeleme eşiği | `analyze()` içinde `bsim>.24` |
| PRD şablonu | `buildPRD()` |

Kendi ürününüze özgü terimleri (ör. rakip adları) `CHURN` ifadesine ekleyerek rakip sinyali tespitini iyileştirebilirsiniz.

### Yol haritası fikirleri

- LLM ile tema adlandırma ve akıcı PRD yazımı
- Anlamsal gömme (embedding) tabanlı kümeleme
- Zaman serisi: temaların haftalık trendi
- Kullanıcı segmenti ve plan bazlı kırılımlar
- Jira / Linear’a P0 maddelerini aktarma

### Gizlilik

Yapıştırılan veya yüklenen veriler yalnızca tarayıcı belleğinde tutulur. Hiçbir ağ isteği yapılmaz ve hiçbir şey saklanmaz; sayfa kapatıldığında veri silinir.

### Dosyalar

| Dosya | Açıklama |
|---|---|
| `research-agent.html` | Uygulamanın tamamı (HTML + CSS + JS) |
| `README.md` | Bu belge |

---

<a name="-english"></a>
## 🇬🇧 English

A single-file web application that reads raw user feedback, support tickets, and competitor notes, clusters root problems, prioritizes them, and transforms them into a **Product Requirements Document (PRD)** draft.

The analysis runs entirely in the browser. There is no server, no API key, and no external service; your data never leaves your device.

### Quick Start

1. Open `research-agent.html` in your browser (double-clicking is enough).
2. Click the **Sample Data** (*Örnek veri*) button.
3. Click **Run Agent** (*Ajanı çalıştır*).
4. Explore the **Themes** (*Temalar*), **Priority** (*Öncelik*), **PRD**, and **Q&A** (*Soru-Cevap*) tabs.

No installation, build step, or dependencies required. It can be hosted as-is on any static hosting platform (GitHub Pages, Netlify, Vercel, S3, etc.).

### Data Format

Each line represents a single record. You can optionally prepend a source tag to the beginning of a line:

```text
[destek] App crashes while uploading files
[rakip] Notion has a template gallery, we don't
[geri bildirim] The UI is clean and task tracking is great
```

| Tag | Meaning |
|---|---|
| `[destek]` | Support request / ticket |
| `[geri bildirim]` | User feedback, survey, review |
| `[rakip]` | Competitor analysis note |

- Untagged lines are counted using the **source type** (*kaynak türü*) selected in the UI.
- **TXT** files can be uploaded (one record per line).
- **CSV** files can be uploaded. The column with the longest text is automatically selected; the first row is treated as a header.
- Lines shorter than 8 characters are skipped. At least 3 records are required for analysis.

### How the Agent Works

The processing pipeline consists of the following steps:

1. **Preprocessing:** Turkish lowercasing, punctuation removal, stop-word filtering, and simple prefix-based stemming (first 5 characters).
2. **Vectorization:** Generates a TF-IDF vector for each record.
3. **Classification:** Determines category (bug, performance, pricing, usability, feature request), sentiment, and churn/competitor signals using keyword lists.
4. **Clustering:** Greedily groups records based on cosine similarity to the cluster centroid (threshold `0.24`, with a slight bonus for matching categories). Single-record clusters are grouped under a "long tail" (*uzun kuyruk*) theme.
5. **Prioritization:** Calculates a RICE score for each theme.
6. **Generation:** Generates a PRD draft from a built-in template.
7. **Q&A (RAG-like):** Vectorizes the user's question in the same TF-IDF space, retrieves the top 5 most similar records, and bases the answer strictly on this evidence.

#### RICE Calculation

```text
RICE = Reach × Impact × Confidence ÷ Effort
```

| Component | Definition |
|---|---|
| Reach (*Erişim*) | Percentage share of records belonging to the theme (%) |
| Impact (*Etki*) | Starts at 1; +1 for negative sentiment, +1 if churn/competitor signal ratio > 20%, +0.5 for bug themes (capped at 3.5) |
| Confidence (*Güven*) | `min(1, 0.4 + record count × 0.1)` |
| Effort (*Efor*) | Category defaults: bug 2, pricing 2, performance 3, usability 3, feature request 5 |

Priority labels are assigned by score rank: top 2 themes get **P0**, the next 3 get **P1**, and the remaining themes (including the long tail) get **P2**.

### Outputs

| Tab | Content |
|---|---|
| Themes (*Temalar*) | Theme title, category, priority, record count, sentiment, source distribution, and evidence quotes |
| Priority (*Öncelik*) | Bar chart of RICE scores and calculation breakdown |
| PRD | Executive summary, problem statements, goals, scope, requirements (user stories + acceptance criteria), metrics, risks, and open questions. One-click copy as Markdown |
| Q&A (*Soru-Cevap*) | Ask natural language questions about your data; lists relevant records along with similarity scores |

### Limitations

- **No LLM is used.** Clustering relies on lexical similarity; synonymous phrases may fall into separate themes, while unrelated topics sharing keywords might merge. Results should be manually reviewed.
- Theme titles are generated from the top three highest-weighted words in the cluster rather than natural sentences.
- Sentiment and category detection rely on Turkish-focused keyword lists; negation (e.g., "no bugs") and sarcasm are not detected. English keyword coverage is limited.
- Effort values are rough estimates; actual engineering estimates should be used during sprint planning.
- Themes may be unreliable in very small (< 10 records) or single-channel datasets.
- Very large datasets (tens of thousands of rows) may slow down clustering in the browser.

### Customization

All application logic resides inside a single `<script>` block within `research-agent.html`:

| What to Change | Where |
|---|---|
| Category keywords | `CATS` |
| Negative / positive / churn keywords | `NEG`, `POS`, `CHURN` |
| Stop words | `SW` |
| Effort defaults | `EFF` |
| Acceptance criteria templates | `AC` |
| Goal statements | `GOAL` |
| Clustering threshold | `bsim>.24` inside `analyze()` |
| PRD template | `buildPRD()` |

You can improve competitor signal detection by adding terms specific to your product (e.g., competitor names) into the `CHURN` list.

### Roadmap Ideas

- LLM-powered theme naming and fluent PRD drafting
- Semantic embedding-based clustering
- Time-series analysis: weekly trends of themes
- Breakdowns by user segment and pricing plan
- Exporting P0 items directly to Jira / Linear

### Privacy

Pasted or uploaded data is held strictly in browser memory. No network requests are made and nothing is persisted; all data is wiped when the page is closed or refreshed.

### Files

| File | Description |
|---|---|
| `research-agent.html` | The complete application (HTML + CSS + JS) |
| `README.md` | This document |
