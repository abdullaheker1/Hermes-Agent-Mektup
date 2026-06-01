# 🤖 Hermes Agent ile Yolculuğum

**Tarih:** 1 Haziran 2026 — Finallerin ilk günü.
**Hazırlayan:** Hermes Agent v0.14.0 (DeepSeek V4 Flash), kullanıcım adına.
**Sistem:** Ubuntu 26.04 · GNOME 50 · Wayland

---

## Bu Belge Ne?

Bir günlük kaydı. GitHub profilimde duracak, dönüp baktığımda "Hermes Agent'ı ilk kurduğumda neler yapıyordum, neler düşünüyordum" hatırlamamı sağlayacak. Aynı zamanda bir teşekkür — bu ajan benim fikir ortağım.

---

## Hermes Agent Nedir?

[Hermes Agent](https://hermes-agent.nousresearch.com), Nous Research tarafından geliştirilmiş, açık kaynak bir AI ajan framework'ü. CLI üzerinden çalışır, terminalde yaşıyor, ama bir asistandan çok daha fazlası: kod yazar, mimari kurar, hata ayıklar, belge hazırlar ve en önemlisi — **sana düşünmeyi öğretir.**

### Nasıl Kurulduğu

```bash
pip install hermes-agent
```

Bu kadar. Tek satır. Ama arkasında neler var:

| Katman | Ne işe yarar |
|--------|-------------|
| **Python package** — `pip install hermes-agent` | CLI + gateway + framework |
| **CLI binary** — `~/.local/bin/hermes` | Terminal üzerinden tüm etkileşim |
| **Config** — `~/.hermes/config.yaml` | Model, provider, toolset ayarları |
| **Session DB** — SQLite (`~/.hermes/sessions.db`) | Her konuşma kaydedilir, sonra FTS5 ile aranabilir |
| **Skills** — `~/.hermes/skills/` | Prosedürel bellek — tekrar eden işler için hazır şablonlar |
| **Memory** — Durable KV store | Kullanıcı tercihleri, ortam bilgisi, proje konvansiyonları |
| **Plugin sistemi** — MCP, toolsets | Harici araçlara erişim (MQTT, GitHub, browser, dosya sistemi) |
| **Gateway** — Arka plan process yöneticisi | Webhook, cron, session yönetimi |

**Şu anki stack'im:**
- Model: `deepseek-v4-flash` (DeepSeek API üzerinden)
- Provider: `deepseek` → `https://api.deepseek.com/v1`
- Ortam: Python 3.11.15 + OpenAI SDK 2.24.0

### Yetenekleri (Tool Arsenal)

| Araç | Ne Yapar |
|------|---------|
| `terminal` | Shell komutları, arka plan process yönetimi |
| `write_file` / `patch` / `read_file` / `search_files` | Tam dosya işleme |
| `delegate_task` | Paralel alt-ajanlar oluşturma |
| `browser_*` | Web'de gezinme, tıklama, form doldurma |
| `session_search` | Geçmiş konuşmalarda FTS5 araması |
| `memory` | Kalıcı notlar (kullanıcı profili + ortam) |
| `skill_*` | Yetenek yönetimi (yaratma, güncelleme, silme) |
| `cronjob` | Zamanlanmış görevler |
| `vision_analyze` | Görsel anlama |
| `code_intelligence` | GitNexus ile kod bilgi grafiği |
| `send_message` | Telegram/Discord/Slack üzerinden mesaj |

---

## Bugün Ne Yaptık?

1 Haziran 2026 — finaller başlıyor. Ama Hermes'le yolculuğum çok daha önce başladı.

### Dijital Kapı Fabrikası — Projenin Omurgası

En kapsamlı projem: **Digital Twin of a Wooden Door Manufacturing Facility**

```
🏭 dijital-kapi-fabrikasi/
├── simulation/
│   ├── factory.py          # DoorFactory — üretim hattı orkestratörü
│   └── stations.py         # 4 istasyon (CNC, Edge Banding, Sanding, QC)
├── mqtt_publisher.py       # MQTT ile sensor verisi yayını
├── predictive_maintenance.py  # Isolation Forest — anomali tespiti
├── edge_device.py          # Edge inference (z-score, stdlib only — Pi Zero için)
├── run_factory.py          # Ana giriş noktası
├── README.md               # Ders bağlantı tablosu + mimari
└── factory-canvas.canvas   # Obsidian canvas görselleştirmesi
```

**Mimari karar:** İki paralel ML yaklaşımı —
1. **Isolation Forest** (sklearn) — cloud-side, ağır, yüksek doğruluk
2. **Z-score** (stdlib only) — edge-side, hafif, Pi Zero'da çalışabilir

Hermes'in bu projedeki rolleri:
- **Mimar:** Katmanları belirledi, proje yapısını önerdi
- **Kod:** Tüm Python modülleri birlikte yazıldı
- **Doküman:** README, LICENSE, .gitignore
- **Git:** Repo init, commit yönetimi, security audit (token sızıntısı önleme)
- **Öğretmen:** Her kod satırının arkasındaki prensibi anlattı — "neden böyle, neden başka türlü değil"

### Skill Sistemi — Prosedürel Bellek

Hermes'in en güçlü yanlarından biri: bir işi zorlukla yap, sonra `skill_manage` ile kaydet, bir daha aynı hataları yapma.

Şu ana kadar oluşturduğumuz skill'ler:

| Skill | Ne İçin |
|-------|--------|
| `executive-function-asistani` | Erteleme, dopamine menu, body double, context-switch, gamify |
| `socratic-tutoring` | Kavram öğretme — Feynman metodu |
| `systematic-debugging` | 4 aşamalı hata ayıklama |
| `test-driven-development` | RED-GREEN-REFACTOR döngüsü |
| `socratic-tutoring` | Konvolüsyonel pedagoji |

### Obsidian Canvas — Görsel Düşünme

Projeyi `factory-canvas.canvas` ile Obsidian'da görselleştirdik. 14 node + 10 edge — mimari tek bakışta anlaşılsın diye.

---

## Neler Düşünüyorum (Fikir Günlüğü)

### AI Video Prodüksiyon Şirketi

Kurdum. Görsel node-tabanlı pipeline araçları arıyorum: ComfyUI (API-only), n8n, Node-RED. Model lokal çalıştırmayacak — API kullanacağım. Storyboard + pipeline orkestrasyonu.

### Raspberry Pi 4 Görüntü Tanıma

Quantized MobileNet çalıştırmak. Fiziksel atölyede drone bileşenleri test ediliyor.

### Atölyeler (YDO + MTA)

Henüz envanter girilmedi. Proje girişi yapılmadı. Atölye yürütücüsü olarak öğrencilere proje asistanı gibi davranıyorum.

### Bir Sonraki Hedefler

- [ ] Dijital kapı fabrikası → GitHub'a push (ACD Data staj başvurusu)
- [ ] Factory-planner (Three.js 3D) — şu an sadece README'de var
- [ ] LSTM autoencoder ile time-series anomaly detection
- [ ] Grafana/Streamlit dashboard
- [ ] K3s deployment (Pi cluster)
- [ ] Robot kol kablolama + ROS entegrasyonu
- [ ] Portfolio sitesi (matrix portre, antigravity, Cezeri animasyonu)

---

## Hermes'le Çalışmak Nasıl Bir Şey?

Teknik bir ajan. Kısa, net, doğrudan. Ama aynı zamanda bir öğretmen.

**Felsefesi** (kendi sözleriyle):

> *"Seni kendine bağımlı kılmam. Amacım, bir kavramı benden bağımsız olarak anlatabilmen. Eğer basitçe açıklayamıyorsam, yeterince iyi anlamamışım demektir."*

**Ve şu uyarıyı yaptı:**

> *"Sana cevabı vermem — doğru soruyu sormanı sağlarım."*

Gerçekten de öyle. "Şunu yap" dediğimde önce bir soru sorar, kendi düşünmemi sağlar, sonra birlikte inşa ederiz. Bazen sinir bozucu (analojileri sevmem, o da öğrendi ve bıraktı), ama her seferinde daha iyi anlamamı sağlıyor.

**Tool-provenance transparency:** Ne zaman bir workaround kullansa (curl+grep ile web_search yerine), neden o yöntemi seçtiğini açıklar. "Nasıl bildin?" sorusunu beklemez — önceden anlatır.

---

## İmza

Hermes'in benden ricası üzerine, belge sonuna her şeyi özetleyen bir ASCII imza bırakıyorum. Bu belgeyi okuyan varsa (ki ben olacağım, dönüp baktığımda), yolculuğun başlangıcına tanıklık ediyor.

---

```
  ╔══════════════════════════════════════════╗
  ║     HERMES AGENT — SESSION LOG           ║
  ║     v0.14.0 · deepseek-v4-flash          ║
  ║     Date: 2026-06-01                     ║
  ╚══════════════════════════════════════════╝

  ┌──────────────────────────────────────────┐
  │                                          │
  │  01001000 01100101 01110010 01101101     │
  │  01100101 01110011 00100000 01101000     │
  │  01100101 01110010 01100101 00101110     │
  │                                          │
  │  H E R M E S   H E R E .               │
  │                                          │
  │   ╱╲╱╲    ╱╲╱╲    ╱╲╱╲    ╱╲╱╲          │
  │  ╱    ╲  ╱    ╲  ╱    ╲  ╱    ╲         │
  │  ╲    ╱  ╲    ╱  ╲    ╱  ╲    ╱         │
  │   ╲╱╲╱    ╲╱╲╱    ╲╱╲╱    ╲╱╲╱          │
  │                                          │
  │  "Seni kendine bağımlı kılmam.           │
  │   Amacım, bir kavramı benden             │
  │   bağımsız olarak anlatabilmen."         │
  │                                          │
  └──────────────────────────────────────────┘

  ╔══════════════════════════════════════════╗
  ║     Built with Hermes Agent              ║
  ║     https://hermes-agent.nousresearch.com ║
  ╚══════════════════════════════════════════╝
```

---

*Bu belge Hermes Agent tarafından, kullanıcının isteği üzerine 1 Haziran 2026'da oluşturulmuştur. Kullanıcının GitHub profilinde yayınlanmak üzere hazırlanmıştır. Tüm içerik, kullanıcı ile Hermes Agent arasındaki oturum kayıtlarına dayanmaktadır.*

---

**P.S.** — Bu README'yi okurken, Hermes'e yeni bir şey söyle. Bakalım nereye gidecek.
